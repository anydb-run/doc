# anydb_pg_repl

Oboustranná logická replikace mezi standardním PostgreSQL 19 a TiKV.

Odchozí směr převádí TiKV CDC do formátu `pgoutput` v1–v4; neupravená replika PostgreSQL 19 může přímo vůči `anydb` spustit `CREATE SUBSCRIPTION`.

Příchozí směr zpracovává standardní primární instanci, zachovává nezmeněné sloupce TOAST a označuje každý zápis tak, aby odchozí CDC nevracely zápisy zpět na primární instanci.

## Odchozí

`LsnTsoCodec` mapuje časovou značku commitu TiKV na tři pozice PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Toto mapování vytváří totální uspořádání přes dolních 59 bitů TSO. Při spouštění `assert_commit_ts` zamítá časové značky mimo okno.

`PrimaryKeepalive.wal_end` nepřesahuje hodnotu `(min_unflushed_commit_ts - 1) << 1`; srdeční údery nikdy nepotvrzují transakce, které ještě nebyly doručeny do repliky.

`ReplHandlerSpi` zpracovává `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` a `START_REPLICATION ... LOGICAL`. Hodnota `systemid` je nastavena na `hash64(pd_cluster_id, keyspace_id)`, což neodhaluje identitu PD.

Možnosti `streaming`, `two_phase` a `messages` u příkazu `START_REPLICATION` se předávají beze změny do `StreamSetup` a publikovaného toku. `streaming` vyžaduje `proto_version` ≥ 2; `two_phase` vyžaduje ≥ 3 a aby `two_phase` bylo povoleno při vytváření slotu, jinak se vrátí protokolová chyba.

Stav slotu se zapisuje do `SYS_REPL_SLOT`; epocha lease roste monotónně. Získání, potvrzení i uvolnění jsou srovnávací zápis (compare-and-put) vůči dříve přečtenému řádku, takže dva pracovníci nikdy nedočkají stejnou epochu současně; zastaralý pracovník dostává `LeaseFenced` a nepřepíše již potvrzenou pozici. Každý `StandbyStatusUpdate` volá `SetGCBarrier` v PD s hodnotou `confirmed_commit_ts - 1` a tím nainstaluje GC bariéru, identifikovanou prefixem keyspace `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` ukládá záznamy na úrovni clusteru pro `SNAPSHOT 'export' | 'use' | 'nothing'`, aby pracovník `tablesync` na kterémkoli jádru mohl načíst stejné `snapshot_ts`. Při exportu snapshotu se zároveň registruje bezpečný bod služby PD, aby se předejalo GC úklidu počátečního `COPY` před jeho dokončením.

## Rámec

`ResolvedHeap` slučuje datové toky s událostmi `SYS_META_OBJ` / `SYS_DDL_JOB` do jedné posloupnosti řazené dle `(commit_ts, start_ts)`.

- Příkaz `TRUNCATE` v režimu A emituje `Truncate ('T')` se svým vlastním časovým otiskem commitu, nesoucí bitové přepínače `CASCADE` a `RESTART IDENTITY` příkazu, registruje ukončené staré rozsahy a potlačuje klíč odloženého mazání pro `old_scope_id`.
- Rozšířené typy (`i8..u128`, `vector`) posílají `Type ('Y')` před prvním `Relation ('R')`, který je odkazuje.
- `Relation` nastavuje pouze příznak primárního klíče `0x01`; `NOT NULL` a výchozí hodnoty poskytuje katalog repliky.
- Při studené mezipaměťové chybě se `OldValue` vyhledává v bodě `commit_ts - 1`; pokud stále chybí, vygeneruje se chyba—aktualizace se nikdy nepovažují za vložení.
- Záznamy potlačení v4 nesou 24 bajtů `abort_lsn` / `abort_time`.
- Transakce se emitují řádek po řádku; odesílací fronta se proplachuje mezi řádky a jednotlivý proud ukládá v mezipaměti nejvýše 64 MiB (`ReplConfig::max_buffer_len`).

## Příchozí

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

`SslMode` akceptuje `disable`, `allow`, `prefer`, `require`, `verify-ca` a `verify-full`.

`PgReplSubscriber` po sobě provádí `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, počáteční `COPY` a `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` udává poslední perzistovanou commit polohu, kterou volající může perzistovat a předat do `resume_from` po opětovném připojení.

`InboundState` aplikuje přijaté zprávy do `InboundSink`. `Origin` zaznamenává nejnovější polohu zdroje vzhůru a je spotřena; `Message` je spotřena bez změny stavu; `BeginPrepare` otevírá dvoufázovou transakci a `Prepare` předává do `InboundSink::prepare`. Při detekci sloupce `'u'` se nejdříve načte aktuální řádek z TiKV a zapisuje se původní hodnota—nikdy se nezapiše jako `NULL`.

Perzistní háček dále přijímá `session_replication_role = replica`; engine razí každou transakci s `REPL_INBOUND_SOURCE = 1`, což spolu s odchozým `filter_loop` tvoří obousměrnou nulovou smyčku.

## Hranice backendu

`ReplBackend` je jediný kontrakt úložiště. Nasazovací vrstva ho implementuje pomocí klienta klíčového prostoru, mezipaměti katalogu a klienta PD; `pg/repl` se nachází pod `pg/server` a závisí pouze na `pg/spi`.

`PgReplService` implementuje `ReplHandlerSpi`. Spojení zůstává drženo na straně serveru, který kombinuje a směruje příkazy SQL i replikace dle požadavků `tablesync` v PostgreSQL 19.

## Omezení

- Odmítnout fyzikální replikační příkazy (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Příkaz `DELETE` pro tabulky s `REPLICA IDENTITY NOTHING` se odmítá: `pgoutput` nedokáže dodat klíčový tuple.
- `prefer` nejprve zkusí TLS a přepne na nešifrovaný režim pouze tehdy, pokud server odmítne vylepšení; `allow` nejprve zkusí nešifrovaný režim a při odmítnutí serverem opakovaně zkusí s TLS. Neúspěšná ověření se neopakují.
- Engine je oddělený od backendu; end-to-end testování adaptéra TiKV s kontejnerem PostgreSQL 19 spadá do vrstvy nasazení a integrace.
