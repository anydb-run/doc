# anydb_pg_repl

Replîkasyona lojîk a du-aliyî di navbera PostgreSQL 19-a standard û TiKV de.

Alahelkê derve CDC-ya TiKV vediguherîne `pgoutput` v1–v4; replîka PostgreSQL 19-a neguherandî dikare rasterast li dijî `anydb` fermana `CREATE SUBSCRIPTION` bimeşîne.

Alahelkê hundirîn serekeyeke standard dixwe, stûnên TOAST ên neguherandî diparêze, û her nivîsandinekê nîşan dike da ku CDC-ya derve nivîsandinan neyê vegerandina ser serekeyê.

## Derve

`LsnTsoCodec` demjimêra komîtekirinê ya TiKV vediguherîne sê pozîsyonên PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Ev veguhertin rêzekî giştî li ser 59 bitên jêrîn ên TSO ava dike. Di destpêkê de, `assert_commit_ts` demjimêrên li derveyî pencereyê red dike.

`PrimaryKeepalive.wal_end` ji `(min_unflushed_commit_ts - 1) << 1` zêdetir nabe; dilsozî qet danûstandinên ku hîn negihîştine replîkê napejîre.

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` û `START_REPLICATION ... LOGICAL` diparêze. `systemid` wekî `hash64(pd_cluster_id, keyspace_id)` tê danîn, da ku nasnameya PD neyê eşkerekirin.

Vebijarkên `streaming`, `two_phase` û `messages` di `START_REPLICATION` de bêguherandin tên derbas kirin nav `StreamSetup` û herikîna weşanê. `streaming` hewce dike ku `proto_version` ≥ 2 be; `two_phase` hewce dike ku ≥ 3 be û `two_phase` di dema afirandina slotê de hatibe çalak kirin, wekî ne xeletiya protokolekê tê vegerandin.

Rewşa slotê tê nivîsandin nav `SYS_REPL_SLOT`; epoka kirê bi awayekî yekalî zêde dibe. Wergirtin, pejirandin û berdan hemû nivîsandina berawirdkirin û danînê ne li dijî rêza ku berê hatibixwendiyan, ji ber vê yekê du karvaner nikarin di heman demê de heman epokê bi ser bikevin; karvanerê kevn `LeaseFenced` werdigire û pozîsyoneke ku berê hatibe pejirandin naxapîne. Her `StandbyStatusUpdate` bi `confirmed_commit_ts - 1` gazî `SetGCBarrier` ya PD dike da ku astengeke GC-yê saz bike, ku bi `anydb_ks{id}_slot_{id}`-a bi pêşgirava keyspace ve tê naskirin.

`SYS_REPL_SNAPSHOT` tomarên asta klasterê yên `SNAPSHOT 'export' | 'use' | 'nothing'` diparêze, da ku karvanerê `tablesync` li ser her navendê bikaribe heman `snapshot_ts` bixwîne. Di dema derxistina snapshotê de, xaleke ewle ya xizmeta PD jî tê tomarkirin da ku `COPY`-ya destpêkê berî ku biqedîne ji aliyê GC-yê ve neyê rakirin.

## Çarçove

`ResolvedHeap` herikînên daneyan bi bûyerên `SYS_META_OBJ` / `SYS_DDL_JOB` re di yek rêzekê de yek dike, ku li gorî `(commit_ts, start_ts)` rêzkirî ye.

- `TRUNCATE` ya Moda A `Truncate ('T')` li ser dema wergirtina xwe belav dike, bitên vebûna `CASCADE` û `RESTART IDENTITY` ya gotinê digihîne, qadên kevn ên penaberî qeyd dike, û ji bo `old_scope_id` koda jêbirkirina paşdehê asteng dike.
- Cureyên firehkirinê (`i8..u128`, `vector`) `Type ('Y')` berî `Relation ('R')`-ya yekem a ku jê wan re gotinê tê bişîne.
- `Relation` tenê bandora `0x01`-a sereke dike; `NOT NULL` û nirxên berdest ji aliyê katalogê replîkayê ve têne peyda kirin.
- `OldValue`-ya xesar-jiyê li `commit_ts - 1` tê lêgerîn; heke hîn jî tune be, xeletiyek belav dibe—guhartin qet wekî veavakirin nayên hesibandin.
- Tomarên veburînê yên v4 24 baytên `abort_lsn` / `abort_time` dihewînin.
- Rêzimanî rêz bi rêzê têne belavkirin; rêzeya şandinê di navbera rêzan de tê valakirin, û her çavkaniyekê herî zû 64 MiB (`ReplConfig::max_buffer_len`) di buffer de diguherîne.

## Navxweyî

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

`SslMode` van qebûl dike: `disable`, `allow`, `prefer`, `require`, `verify-ca`, û `verify-full`.

`PgReplSubscriber` bi rêzê `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `COPY`-ya destpêkê, û `START_REPLICATION ... (origin 'none', proto_version '4')` dixe ber ekrana xwe. `applied_lsn` cihê dawî yê wergirtina hilberandî didimêje, ku bangker dikare hilbijêre û piştî veawerbûna nû ji `resume_from` ve bide.

`InboundState` pêgehan wergirtî li `InboundSink`-ê dixebitîne. `Origin` cihê dawî yê çavkaniya jor qeyd dike û tê xerckirin; `Message` bêyî guherîna rewşê tê xerckirin; `BeginPrepare` rêzimanîya du-fazê vedike, û `Prepare` ji bo `InboundSink::prepare`-ê tê danîn. Gava stûna `'u'` dîtî, destpêkê rêza niha ji TiKV-yê tê xwendin û nirxa orîjînal tê vegerandin—qet wekî `NULL` nayê nivîsandin.

Hûrgula hilberandinê jî `session_replication_role = replica` distîne; motor her rêzimanîyek bi `REPL_INBOUND_SOURCE = 1` nîşan dike, ku bi `filter_loop`-a derve re, sifir-lûpê du-alî ava dike.

## Sînorê paşîn

`ReplBackend` qonaxa yekane ya amûra hilgirtinê ye. Qatê belavkirinê bi karekta keyspace, keşa katalogê, û karekta PD ve têrî digire; `pg/repl` li bin `pg/server`-ê ye û tenê bi `pg/spi` ve girêdayî ye.

`PgReplService` `ReplHandlerSpi`-ê pêk tîne. Girêdan li aliyê server dimîne, ku emirên SQL û repelyasyonê li gorî daxwazên `tablesync`-a PostgreSQL 19 têkiliyekê dike û rêve dide.

## Sînordarî

- Emirên repelyasyonê fîzîkî (`BASE_BACKUP`, `UPLOAD_MANIFEST`) tên redkirin.
- `DELETE` li ser tabloyên ku `REPLICA IDENTITY NOTHING` tê de ye, tên redkirin: `pgoutput` nikare têlûpa sereke peyda bike.
- `prefer` pêşî hewl dide ku TLS bikar bîne û tenê dema server baştirkirinê red bike vedigere plain text; `allow` pêşî hewl dide ku plain text bikar bîne û dema server plain text-ê red bike bi TLS-yê carek din hewl dide. Şaşîyên autentîkasyonê nayên dubarekirin.
- Motor ji backend-ê veqetandî ye; ceribandina dawi-ber-dawi ya adaptera TiKV bi konteynera PostgreSQL 19 re beşek ji qatê danîn û entegrasyonê ye.
