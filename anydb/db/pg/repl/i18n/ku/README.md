# anydb_pg_repl

Kopîkirina lojîkî ya du-alî di navbera PostgreSQL 19-a standard û TiKV de.

Di aliyê derketinê de, TiKV CDC tê veguherandin `pgoutput` v1–v4; jiyanekirina PostgreSQL 19-a neguherandî dikare rasterast li ser `anydb` fermana `CREATE SUBSCRIPTION` pêk bîne.

Di aliyê hatinê de, jiyanekirina sereke ya standard tê xwarin; stûnên TOAST ên neguherandî tên parastin û ji bo her nivîsandinekê nîşan tê danîn da ku CDC-ya derketinê nivîsandina vegerîne jiyanekirina sereke.

## Derketin

`LsnTsoCodec` mührê dema radestkirina TiKV vediguherîne sê cihên PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Ev veguhertin li ser 59 bitên jêrîn ên TSO rêzek tam ava dike. Di dema destpêkê de, bi `assert_commit_ts` mührên demê yên derveyî pencereyê tên redkirin.

`PrimaryKeepalive.wal_end` ji `(min_unflushed_commit_ts - 1) << 1` zêdetir nabe; dilsozî danûstandinên ku hîn negihîştine jiyanekirina alîkariyê piştrast nake.

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` û `START_REPLICATION ... LOGICAL` pêk tîne. `systemid` ji `hash64(pd_cluster_id, keyspace_id)` tê standin û nîşana PD nayê eşkerekirin.

Vebijarkên `streaming`, `two_phase` û `messages` yên `START_REPLICATION` bi awayekî rast dikevin nav `StreamSetup` û herikîna belavkirinê. `streaming` dixwaze `proto_version` herî kêm 2 be; `two_phase` jî herî kêm 3 be û di dema afirandina slotê de `two_phase` çalak be, wekî din xeletiya protokolê tê vegerandin.

Rewşa slotê di `SYS_REPL_SLOT` de tê nivîsandin û epoch-a kirêyê bi awayekî yekalî zêde dibe. Wergirtin, piştrastkirin û berdan hemû bi nivîsandina compare-and-put li ser rêzên xwendî pêk tên; du worker nikarin di heman demê de heman epoch bi dest bixin. Worker-a kevn `LeaseFenced` wergire û cihê piştrastkirî naxapîne. Her `StandbyStatusUpdate` bi `confirmed_commit_ts - 1` fermana `SetGCBarrier` ya PD pêk tîne da ku GC Barrier saz bike; nîşan bi pêşêka keyspace wekî `anydb_ks{id}_slot_{id}` tê dayîn.

`SYS_REPL_SNAPSHOT` di asta komekê de tomarên `SNAPSHOT 'export' | 'use' | 'nothing'` diparêze; her worker-a `tablesync` ya li ser her core dikare heman `snapshot_ts` bixwîne. Di dema derxistina snapshotê de, xaleke ewle ya xizmeta PD jî tê qeydkirin da ku berî qedandina `COPY` ya destpêkê ji aliyê GC ve neyê rakirin.

## Çarçove

`ResolvedHeap` herikîna daneyan û bûyerên `SYS_META_OBJ` / `SYS_DDL_JOB` li gorî `(commit_ts, start_ts)` di yek rêzê de yek dike.

- Ji bo cureyên berfirehkirî (`i8..u128`, `vector`), berî ku `Relation ('R')` ya yekem ku wan referans dike were şandin, `Type ('Y')` tê şandin.
- `Relation` tenê nîşana sereke ya `0x01` datîne; `NOT NULL` û nirxên standard ji berhema jiyanekirina alîkariyê tên peyda kirin.
- Ji bo `OldValue`-a ku di dema sar de winda bûye, li `commit_ts - 1` tê vegerandin; heke hîn jî winda be, xeletî tê dayîn û nûvekirin qet wekî zêdekirin nayê hesibandin.
- Tomara betalbûna v4 `abort_lsn` / `abort_time`-a 24-byteî bi xwe re tîne.
- Danûstandin bi rêza rêzan tê hilberandin; di navbera her rêzê de kuyê şandinê tê valakirin û herikîna yekane herî zêde 64 MiB dikare bide ber xwe (`ReplConfig::max_buffer_len`).

## Hatin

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

`SslMode` `disable`, `allow`, `prefer`, `require`, `verify-ca` û `verify-full` qebûl dike.

`PgReplSubscriber` bi rêzê `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `COPY` ya destpêkê û `START_REPLICATION ... (origin 'none', proto_version '4')` pêk tîne. `applied_lsn` cihê radestkirina dawî ya li ser dîskê dide; aliyê gazîkar dikare wê biparêze û piştî vegirtina girêdanê bi `resume_from` re bişîne.

`InboundState` peyamên hatine wergirtin li `InboundSink` pêk tîne. `Origin` cihê herî nû yê çavkaniya jorîn qeyd dike û wê dixwe; `Message` tê xwarin lê rewşê naguherîne; `BeginPrepare` danûstandineke du-qonaxî dest pê dike, û `Prepare` paşê radestî `InboundSink::prepare` dike. Dema stûna `'u'` tê dîtin, pêşî rêza heyî ya TiKV tê xwendin û paşê nirxê orîjînal tê nivîsandin; qet `NULL` nayê nivîsandin.

Hook-a li ser dîskê di heman demê de `session_replication_role = replica` distîne; motor ji bo her danûstandinê `REPL_INBOUND_SOURCE = 1` datîne, ku bi `filter_loop` ya derketinê re dorpêçeke dualî ya bêgerdan ava dike.

## Sînorê paşîn

`ReplBackend` tenê peymana depokirinê ye. Qata bicihkirinê wê bi karanîna karanîvanên keyspace, pêncereya berheman û karanîvanên PD pêk tîne; `pg/repl` di bin `pg/server` de ye û tenê bi `pg/spi` ve girêdayî ye.

`PgReplService` `ReplHandlerSpi` pêk tîne; girêdan hîn jî di destê serverê de dimîne û ew li gorî daxwazên `tablesync` ya PostgreSQL 19, SQL û fermanên kopiyê bi hev re rê dike.

## Sînor

- Fermanên kopîkirina fizîkî (`BASE_BACKUP`, `UPLOAD_MANIFEST`) têne redkirin.
- Li ser tabloyên bi `REPLICA IDENTITY NOTHING`, `DELETE` tê redkirin: `pgoutput` nikare tupleya mifteyê bide.
- `prefer` pêşî bi TLS ve diçe û tenê dema server nûvekirinê red dike vegere nivîsa sade; `allow` pêşî bi nivîsa sade ve diçe û dema server nivîsa sade red dike, bi TLS careke din hewl dide. Dema nasandin têk diçe, careke din hewl nade.
- Motor û backend ji hev veqetiye ne; testên ji adaptera TiKV heta konteynira PostgreSQL 19 ji beşê bicihkirin û yekbûnê ne.
