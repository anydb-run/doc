# anydb_pg_repl

Dvostruko logičko replikovanje između standardnog PostgreSQL 19 i TiKV-ja.

Izlazni smjer pretvara TiKV CDC u `pgoutput` v1–v4; nepromijenjena PostgreSQL 19 replica može izravno izvesti `CREATE SUBSCRIPTION` prema `anydb`.

Ulazni smjer konzumira standardnu primarnu bazu, zadržava nepromijenjene TOAST stupce i označava svaku upisu kako bi se spriječilo da izlazni CDC vrati upis na primarnu bazu.

## Izlaz

`LsnTsoCodec` mapira TiKV commit timestamp na tri položaja PostgreSQL-a:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Ova mapa čini potpuni redoslijed na donjih 59 bitova TSO. Pri pokretanju `assert_commit_ts` odbija timestamp-ove izvan prozora.

`PrimaryKeepalive.wal_end` ne prelazi `(min_unflushed_commit_ts - 1) << 1`; heartbeat ne potvrđuje transakcije koje još nisu stigle do replike.

`ReplHandlerSpi` obrađuje `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` i `START_REPLICATION ... LOGICAL`. `systemid` iznosi `hash64(pd_cluster_id, keyspace_id)` i ne izlaže PD identifikator.

Opcije `streaming`, `two_phase` i `messages` za `START_REPLICATION` ulaze nepromijenjene u `StreamSetup` i stream objava. `streaming` zahtijeva `proto_version` barem 2, `two_phase` barem 3 i da je `two_phase` bio omogućen pri kreiranju slot-a; inače se vraća protokolna greška.

Stanje slot-a upisuje se u `SYS_REPL_SLOT`; epoch najma monotonim raste. Dobivanje, potvrda i oslobađanje su sve compare-and-put upisi na pročitani red; dva worker-a ne mogu istovremeno osvojiti isti epoch. Stariji worker dobije `LeaseFenced` i ne prepiše potvrđeni položaj. Svaki `StandbyStatusUpdate` poziva PD `SetGCBarrier` s `confirmed_commit_ts - 1` i instalira GC Barrier, identificiran kao `anydb_ks{id}_slot_{id}` s keyspace prefiksom.

`SYS_REPL_SNAPSHOT` na razini klastera sprema zapise `SNAPSHOT 'export' | 'use' | 'nothing'`; bilo koji `tablesync` worker na bilo kojem coreu može pročitati isti `snapshot_ts`. Pri izvozu snapshota registrira se i PD servisni sigurnosni punkt kako bi se spriječilo da GC sakupi podatke prije dovršetka početnog `COPY`-a.

## Okvir

`ResolvedHeap` spaja stream podataka i `SYS_META_OBJ` / `SYS_DDL_JOB` događaje u jedan slijed po `(commit_ts, start_ts)`.

- `TRUNCATE` u rezimu A emitira `Truncate ('T')` na vlastiti commit timestamp, s bitovima opcija `CASCADE` i `RESTART IDENTITY` naredbe, registrira povučen stari opseg i blokira odgođene ključeve brisanja za `old_scope_id`.
- Prošireni tipovi (`i8..u128`, `vector`) šalju `Type ('Y')` prije prve `Relation ('R')` koja ih referira.
- `Relation` postavlja samo `0x01` bit primarnog ključa; `NOT NULL` i zadane vrijednosti osigurava katalog replike.
- Hladni nedostatak `OldValue` provjerava se na `commit_ts - 1`; ako i dalje nedostaje, javlja se greška — update se nikad ne tretira kao insert.
- v4 zapis prekida sadrži 24 bajta za `abort_lsn` / `abort_time`.
- Transakcije se proizvode red po red; između svakog reda prazni se send queue, a jedan stream maksimalno buferira 64 MiB (`ReplConfig::max_buffer_len`).

## Ulaz

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` prihvaća `disable`, `allow`, `prefer`, `require`, `verify-ca` i `verify-full`.

`PgReplSubscriber` redom izvršava `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, početni `COPY` i `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` daje zadnje commit položaj na disku; pozivač ga može perzistirati i poslati kao `resume_from` nakon ponovne povezive.

`InboundState` primjenjuje primljene poruke na `InboundSink`. `Origin` bilježi zadnji upstream položaj izvora i konzumira se; `Message` se konzumira ali ne mijenja stanje; `BeginPrepare` otvara dvofaznu transakciju; `Prepare` se proslijeđuje u `InboundSink::prepare`. Pri susretu s `'u'` stupcem najprije se pročitava trenutni red u TiKV-u i piše nazad izvornu vrijednost — nikad se ne piše `NULL`.

Hook za upis na disk prima i `session_replication_role = replica`; engine svaku transakciju označi s `REPL_INBOUND_SOURCE = 1`, što u kombinaciji s izlaznim `filter_loop` daje dvostruko nultu petlju.

## Granica pozadinskog sloja

`ReplBackend` je jedini ugovor za pohranu. Sloj raspoređivanja implementira ga pomoću keyspace klijenta, keša kataloga i PD klijenta; `pg/repl` se nalazi ispod `pg/server` i ovisi samo o `pg/spi`.

`PgReplService` implementira `ReplHandlerSpi`; konekciju i dalje drži serverska strana, a ona prema zahtjevima PostgreSQL 19 `tablesync` mešano usmjerava SQL upite i replikacijske naredbe.

## Ograničenja

- Odbijanje naredbi za fizičku replikaciju (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` na tablicama s `REPLICA IDENTITY NOTHING` bit će odbijen: `pgoutput` ne može isporučiti ključevni tuple.
- `prefer` prvo pokušava TLS, a povlači se na nesifrirani način tek kada poslužitelj odbije nadogradnju; `allow` prvo pokušava nesifrirani način, a kad poslužitelj odbije nesifrirani način, prebaca se na TLS za ponovni pokušaj. Neuspjeh autentifikacije neće se ponovno pokušavati.
- Engine je odspojen od pozadinskog sustava; TiKV adapter i end-to-end testovi kontejnera PostgreSQL 19 pripadaju sloju raspoređenja i integracije.
