# anydb_pg_repl

Standarda duflanka logika replikado inter PostgreSQL 19 kaj TiKV.

La eliranta direkto konvertas TiKV CDC al `pgoutput` v1–v4; nemodifita PostgreSQL 19-repliko povas rekte plenumi `CREATE SUBSCRIPTION` kontraŭ `anydb`.

La eniranta direkto konsumas standardan ĉefdatumbazon, konservas nemodifitajn TOAST-kolonojn kaj markas ĉiun skribon, por eviti, ke la eliranta CDC resendu la skribon al la ĉefdatumbazo.

## Eliranta direkto

`LsnTsoCodec` mapas TiKV-komitan tempstampon al tri PostgreSQL-lokoj:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Ĉi tiu mapado formas totalan ordon sur la malsupraj 59 bitoj de TSO. Ĉe starto `assert_commit_ts` rifuzas tempstampojn, kiuj superas la fenestron.

`PrimaryKeepalive.wal_end` ne superas `(min_unflushed_commit_ts - 1) << 1`; la koro ne konfirmas transakciojn, kiuj ankoraŭ ne atingis la replikon.

`ReplHandlerSpi` traktas `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` kaj `START_REPLICATION ... LOGICAL`. `systemid` prenas `hash64(pd_cluster_id, keyspace_id)` kaj ne malkaŝas la PD-identigilon.

La opcioj `streaming`, `two_phase` kaj `messages` de `START_REPLICATION` estas senŝanĝe transdonitaj al `StreamSetup` kaj la publikigofluo. `streaming` postulas, ke `proto_version` estu almenaŭ 2; `two_phase` postulas almenaŭ 3 kaj ke `two_phase` estu aktivigita dum la kreado de la fendo, alie estas resendita protokola eraro.

La stato de la fendo estas skribita en `SYS_REPL_SLOT`; la epoch de la lizo monotonas kreske. Akiro, konfirmo kaj liberigo estas ĉiuj `compare-and-put`-skriboj al jam legitaj registroj; du laboristoj ne povas samtempe gajni la saman epoch. La malnova laboristo ricevas `LeaseFenced` kaj ne superverkas jam konfirmitajn lokojn. Ĉiu `StandbyStatusUpdate` invokas PD `SetGCBarrier` kun `confirmed_commit_ts - 1` por instali GC-barilon, identigita per `anydb_ks{id}_slot_{id}` kun keyspace-prefikso.

`SYS_REPL_SNAPSHOT` konservas ĉe klastuvo registrojn de `SNAPSHOT 'export' | 'use' | 'nothing'`; `tablesync`-laboristo sur ajna kerno povas legi la saman `snapshot_ts`. Dum la eksportado de la momentoĉeso ankaŭ estas registrita sekureca punkto de la PD-servo, por eviti, ke GC forigu ĝin antaŭ ol la komenca `COPY` finiĝas.

## Kadroj

`ResolvedHeap` kunigas datumfluojn kaj eventojn de `SYS_META_OBJ` / `SYS_DDL_JOB` en unu ordigitan sekvencon laŭ `(commit_ts, start_ts)`.

- En reĝimo A, `TRUNCATE` elsendas `Truncate ('T')` je sia propra komita tempstampo, kun la opcibitoj `CASCADE` kaj `RESTART IDENTITY` de la instrukcio; ĝi registaras la retiriĝantan malnovan amplekson kaj blokas prokrastitajn forig-ŝlosilojn de `old_scope_id`.
- Etenditaj tipoj (`i8..u128`, `vector`) estas sendataj per `Type ('Y')` antaŭ la unua `Relation ('R')`, kiu referencas ilin.
- `Relation` agordas nur la ĉefŝlosilan flagon `0x01`; `NOT NULL` kaj defaŭltaj valoroj estas provizataj de la katalogo de la repliko.
- Malvarme mankantaj `OldValue` estas serĉataj je `commit_ts - 1`; se ili ankoraŭ mankas, estas raportita eraro, kaj ĝisdatigo neniam estas traktata kiel enigo.
- La v4-abortaj registroj enhavas 24-bajtan `abort_lsn` / `abort_time`.
- Transakcioj estas produktataj linio post linio; inter ĉiu linio la sendovico estas malplenigata, kaj unu fluo povas buferi maksimume 64 MiB (`ReplConfig::max_buffer_len`).

## Eniranta direkto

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

`SslMode` akceptas `disable`, `allow`, `prefer`, `require`, `verify-ca` kaj `verify-full`.

`PgReplSubscriber` sinsekve plenumas `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, la komenca `COPY` kaj `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` donas la lastan komitan lokon konservitan surdiskon; la alvokanto povas ĝin konservi kaj post remetiĝo transdoni al `resume_from`.

`InboundState` aplikas ricevitajn mesaĝojn al `InboundSink`. `Origin` registaras la plej novan lokon de la supra fonto kaj konsumas ĝin; `Message` estas konsumata sed ne ŝanĝas la staton; `BeginPrepare` komencas du-fazan transakcion, kaj `Prepare` poste transdonas ĝin al `InboundSink::prepare`. Kiam renkontiĝas kolumno `'u'`, unue estas legita la nuna vico de TiKV kaj poste la originala valoro estas reskribita; `NULL` neniam estas skribita.

La diskflusa lanco ricevas samtempe `session_replication_role = replica`; la motoro markas ĉiun transakcion per `REPL_INBOUND_SOURCE = 1`, kio kune kun la eliranta `filter_loop` formas duflankan nulan cirkuliĝon.

## Rando de la malantaŭo

`ReplBackend` estas la sola konservada kontrakto. La deploja tavolo efektivigas ĝin per keyspace-kliento, kataloga bufermemoro kaj PD-kliento; `pg/repl` situas sub `pg/server` kaj dependas nur de `pg/spi`.

`PgReplService` efektivigas `ReplHandlerSpi`; la konekto restas posedata de la servilo, kiu laŭ la postuloj de PostgreSQL 19 `tablesync` mikse direktas SQL kaj replications-instrukciojn.

## Limigoj

- Rifuzu komandojn por fizika replikado (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` sur tabeloj kun `REPLICA IDENTITY NOTHING` estos rifuzita: `pgoutput` ne povas liveri la ŝlosilan tuplon.
- `prefer` unue provas TLS kaj nur revenas al neĉifrita konekto, kiam la servilo rifuzas la altniveligon; `allow` unue provas neĉifritan konekton kaj, kiam la servilo ĝin rifuzas, riprovas per TLS. Malsukceso de aŭtentigo ne estas riprovata.
- La motoro estas malkuplita de la malantaŭa sistemo; la fino-fina testado de la TiKV-adaptanto kun la PostgreSQL 19-kontejno apartenas al la tavolo de deplojo kaj integrado.
