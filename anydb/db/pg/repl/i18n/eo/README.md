# anydb_pg_repl

Bidirekta logika replikado inter standarda PostgreSQL 19 kaj TiKV.

La elira direkto konvertas TiKV CDC en `pgoutput` v1–v4; neŝanĝita repliko de PostgreSQL 19 povas egzekuti `CREATE SUBSCRIPTION` rekte kontraŭ `anydb`.

La enira direkto konsumas standardan ĉefservilon, konservas neŝanĝitajn TOAST-kolonojn, kaj etikedas ĉiun skribon por preventi, ke elira CDC remondu skribojn al la ĉefservilo.

## Elira

`LsnTsoCodec` mapas TiKV-anghokan tempomarkon al tri poziciojn de PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

La maĝado formas totalan ordon super la malsupraj 59 bitoj de la TSO. Je la starto, `assert_commit_ts` refuzas horavalojn ekster la fenestro.

`PrimaryKeepalive.wal_end` ne superas `(min_unflushed_commit_ts - 1) << 1`; kordobatoj neniam konfirmas transaktojn, kiujn oni ankoraŭ ne liveris al la repliko.

`ReplHandlerSpi` traktas `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT`, kaj `START_REPLICATION ... LOGICAL`. `systemid` estas agordita al `hash64(pd_cluster_id, keyspace_id)`, sen malkovri la PD-identecon.

La `streaming`, `two_phase`, kaj `messages` opcioj sur `START_REPLICATION` trapasas senŝanĝe en `StreamSetup` kaj la eldonfluo. `streaming` postulas `proto_version` ≥ 2; `two_phase` postulas ≥ 3 kaj ke `two_phase` estis ebligita ĉe la kreo de la foso, alie protokola eraro estas returigita.

La fosa stato estas skribita al `SYS_REPL_SLOT`; la liz-epoko kreskas monotone. Akirado, konfirmo, kaj eldonado estas ĉiuj komparu-kaj-enmetu skriboj rilate al la antaŭe legita vico, do du laboristoj neniam povas samtempe venki la saman epokon; malaktuala laboristo ricevas `LeaseFenced` kaj ne superŝribos jam konfirmitan pozicion. Ĉiu `StandbyStatusUpdate` alvokas PD `SetGCBarrier` kun `confirmed_commit_ts - 1` por instali GC-barieron, identigita per la klavospaca prefikso `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` stokas registrojn je klustro-nivo de `SNAPSHOT 'export' | 'use' | 'nothing'`, por ke la `tablesync`-laboristo sur iu kerno povu legi la saman `snapshot_ts`. Dum eksporto de fotobildo, PD-servsekura punkto estas ankaŭ registrita por eviti, ke la komenca `COPY` estu GC-forigita antaŭ ol ĝi finiĝas.

## Kadro

`ResolvedHeap` fuzias datumfluojn kun `SYS_META_OBJ` / `SYS_DDL_JOB` eventoj en unu sekvon ordigita laŭ `(commit_ts, start_ts)`.

- La `TRUNCATE` de Reĝimo A emitas `Truncate ('T')` je sia propra konfirma tempmarko, portante la opcion-bitojn `CASCADE` kaj `RESTART IDENTITY` de la stato, registras retiriĝintajn malnovajn gamojn, kaj subpremas la ŝlosilon de prokrastita forigo por `old_scope_id`.
- Etendaj tipoj (`i8..u128`, `vector`) sendas `Type ('Y')` antaŭ la unua `Relation ('R')`, kiu ilin referencas.
- `Relation` metas nur la flagon `0x01` de la ĉefŝlosilo; `NOT NULL` kaj valoroj per defakto estas provizataj de la katalogo de la repliko.
- Kolda manko de `OldValue` estas serĉita je `commit_ts - 1`; se ĝi mankas daŭre, levigias eraro—ĝisdatigoj neniam estas trakutataj kiel enmetoj.
- Interigaj rekordoj de v4 portas 24 bajtojn de `abort_lsn` / `abort_time`.
- Transakcioj estas emitataj laŭvice; la sendovo estas purigita inter vicoj, kaj unuopa fluo bufras maksimume 64 MiB (`ReplConfig::max_buffer_len`).

## Envenanta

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

`SslMode` akceptas `disable`, `allow`, `prefer`, `require`, `verify-ca`, kaj `verify-full`.

`PgReplSubscriber` sekve faras `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, la komenca `COPY`, kaj `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` donas la lastan daŭrigitan konfirman pozicion, kiun la vokanto povas daŭrigi kaj transdoni al `resume_from` post rekonektado.

`InboundState` aplikas ricevita mesaĝojn al `InboundSink`. `Origin` registras la plej novan supran fontan pozicion kaj estas konsumata; `Message` estas konsumata sen ŝanĝi la ŝtaton; `BeginPrepare` malfermas duŝutan transakcion, kaj `Prepare` transdonas al `InboundSink::prepare`. Kiam oni renkontas kolonon `'u'`, la nuna vico unue estas legita el TiKV kaj la origina valoro estas re-skribita—ĝi neniam estas skribita kiel `NULL`.

La daŭrigo-falko ankaŭ ricevas `session_replication_role = replica`; la motoro stampas ĉiun transakcion per `REPL_INBOUND_SOURCE = 1`, kiu, kunligita kun la elira `filter_loop`, formas dudirktan nul-cirkvito.

## Limo de la dorserviko

`ReplBackend` estas la sola stokkontrakto. La deploja ŝuto implementas ĝin per klavalspaca kliento, kataloga kaŝmemo, kaj PD kliento; `pg/repl` situas sub `pg/server` kaj dependas nur de `pg/spi`.

`PgReplService` implementas `ReplHandlerSpi`. La konekto restas retenita de la serva flanko, kiu mikas kaj direktas SQL kaj replikajn komandojn laŭ la `tablesync`-postuloj de PostgreSQL 19.

## Restriktoj

- Fizikaj replikaj komandoj (`BASE_BACKUP`, `UPLOAD_MANIFEST`) estas rifitaj.
- `DELETE` sur tabloj kun `REPLICA IDENTITY NOTHING` estas rifita: `pgoutput` ne povas provizi la ŝlosan tuplon.
- `prefer` unue provas TLS-n kaj reiras al nesifrita teksto nur kiam la servilo rifuzas la ĝisdatigon; `allow` unue provas nesifritan tekston kaj riprovu per TLS kiam la servilo rifuzas nesifritan tekston. Aŭtentikaj fiaskoj ne estas reprovitaj.
- La motoro estas malkupita de la fona sistemo; fina-al-fina testado de la TiKV-adaptero kun PostgreSQL-19-ujeto apartenas al la instalada kaj integra etoso.
