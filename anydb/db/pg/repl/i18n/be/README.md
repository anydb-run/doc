# anydb_pg_repl

Стаянаўдвохбакова лагічная рэплікацыя паміж PostgreSQL 19 і TiKV.

У напрамку на выхад TiKV CDC ператвараецца ў `pgoutput` v1–v4; нязмененая рэпліка PostgreSQL 19 можа непасрэдна выканаць `CREATE SUBSCRIPTION` для `anydb`.

У напрамку на ўваход спажываецца стандартная галоўная база; захоўваюцца незмененыя слупкі TOAST, а кожнай запісе прысвойваецца адзнака, каб выхадны CDC не вяртаў запісы ў галоўную базу.

## Выхад

`LsnTsoCodec` адлюстроўвае адзін таймстэмп фіналізацыі TiKV у тры пазіцыі PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Гэтае адлюстраванне ўтварае поўны парадак на ніжніх 59 бітах TSO. Пры запуску `assert_commit_ts` адхіляе таймстэмпі, якія выходзяць за межы акна.

`PrimaryKeepalive.wal_end` не перавышае `(min_unflushed_commit_ts - 1) << 1`; сэрцабіцці не пацвярджаюць транзакцыі, якія яшчэ не дастаўленыя ў рэпліку.

`ReplHandlerSpi` апрацоўвае `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` і `START_REPLICATION ... LOGICAL`. `systemid` узраджаецца як `hash64(pd_cluster_id, keyspace_id)`; ідэнтыфікатар PD не раскрываецца.

Параметры `streaming`, `two_phase` і `messages` каманды `START_REPLICATION` без змяненняў перадаюцца ў `StreamSetup` і паток выпуску. `streaming` патрабуе `proto_version` не ніжэй за 2, `two_phase` — не ніжэй за 3 і ўключаны `two_phase` пры стварэнні слота; у іншым выпадку вяртаецца памылка пратакола.

Стан слота запісваецца ў `SYS_REPL_SLOT`; эпоха арэнды манатонна ўзрастае. Атрыманне, пацвярджэнне і вызваленне выконваюцца праз compare-and-put для ўжо прачытаных радкоў, таму два workery не могуць адначасова выйграць адну і тую ж эпоху; стары worker атрымае `LeaseFenced` і не перапіша ўжо пацверджаную пазіцыю. Пры кожным `StandbyStatusUpdate` выклікаецца `SetGCBarrier` PD з аргументам `confirmed_commit_ts - 1` для ўсталявання бар'ера збору смецця; ідэнтыфікатар мае выгляд `anydb_ks{id}_slot_{id}` з прэфіксам keyspace.

`SYS_REPL_SNAPSHOT` захоўвае на ўзроўні кластара запісы `SNAPSHOT 'export' | 'use' | 'nothing'`; любы `tablesync` worker на любым ядры можа прачытаць адзін і той жа `snapshot_ts`. Пры экспарце здымка таксама рэгіструецца бяспечная кропка службы PD, каб збор смецця не выдаліў яго да завяршэння пачатковага `COPY`.

## Кадры

`ResolvedHeap` аб'ядноўвае паток даных і падзеі `SYS_META_OBJ` / `SYS_DDL_JOB` у адзіную паслядоўнасць паводле `(commit_ts, start_ts)`.

- У рэжыме A каманда `TRUNCATE` адпраўляе `Truncate ('T')` на ўласным таймстэмпе фіналізацыі, уключаючы біты параметраў `CASCADE` і `RESTART IDENTITY` аператара, рэгіструе знятыя са службы старыя вобласці і блакуе ключы адтэрмінаванага выдалення для `old_scope_id`.
- Расшырэнныя тыпы (`i8..u128`, `vector`) адпраўляюць `Type ('Y')` раней, чым будзе згаданы першы `Relation ('R')`, які на іх спасылаецца.
- `Relation` усталяўвае толькі флаг галоўнага ключа `0x01`; абмежаванні `NOT NULL` і значэнні па змаўчанні задаюцца каталогам рэплікі.
- `OldValue` пры халодным адсутнасці перазапытваецца на `commit_ts - 1`; калі ўсё яшчэ адсутнічае — выдаецца памылка; абнаўленне ніколі не разглядаецца як устаўка.
- Запіс аб спыненні ў v4 змяшчае палі `abort_lsn` / `abort_time` памерам 24 байты.
- Транзакцыі выдаюцца па радках; паміж кожным радком ачышчаецца адпраўная чарга, а адзін паток можа буфераваць не больш за 64 MiB (`ReplConfig::max_buffer_len`).

## Уваход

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

`SslMode` прымае `disable`, `allow`, `prefer`, `require`, `verify-ca` і `verify-full`.

`PgReplSubscriber` паслядоўна выконвае `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, пачатковы `COPY` і `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` паказвае апошнюю зафіксаваную на дыску пазіцыю фіналізацыі; выклікальнік можа ўстойліва захаваль яе і пасля перападключэння перадаць у `resume_from`.

`InboundState` прымяняе атрыманыя паведамленні да `InboundSink`. `Origin` запісвае найноўшую пазіцыю вытворчага крыніцы і спажывае яе, `Message` спажываецца без змянення стану, `BeginPrepare` пачынае двухэтапную транзакцыю, а `Prepare` перадае яе ў `InboundSink::prepare`. Пры сутыкненні са слупком `'u'` спачатку чытаецца бягучы радок TiKV, потым у яго запісваецца першапачатковае значэнне; `NULL` ніколі не запісваецца.

Хук запісу на дыск адначасова атрымлівае `session_replication_role = replica`; рухавік пазначае кожную транзакцыю `REPL_INBOUND_SOURCE = 1`, што разам з выхадным `filter_loop` забяспечвае двухбаковасць без зваротных цыклаў.

## Межа бэкэнду

`ReplBackend` з'яўляецца адзіным кантрактам захоўвання. Узровень разгортвання рэалізуе яго з дапамогай кліента keyspace, кэша каталога і кліента PD; `pg/repl` знаходзіцца пад `pg/server` і залежыць толькі ад `pg/spi`.

`PgReplService` рэалізуе `ReplHandlerSpi`; злучэнне па-ранейшаму належыць серверу, які згодна з патрабаваннямі `tablesync` у PostgreSQL 19 змешвае маршрутызацыю SQL і рэплікацыйных каманд.

## Абмежаванні

- Адхіліць фізічныя каманды рэплікацыі (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` на табліцах з `REPLICA IDENTITY NOTHING` будзе адхілена: `pgoutput` не можа прадаставіць ключавы тупал.
- `prefer` спачатку выкарыстоўвае TLS і пераходзіць на адкрыты тэкст толькі тады, калі сервер адмаўляе абнаўленне; `allow` спачатку выкарыстоўвае адкрыты тэкст, а калі сервер яго адмаўляе, спрабуе зноў з TLS. Пры няўдачы аўтэнтыфікацыі паўторная спроба не выконваецца.
- Матор і бэкенд дэкапліраваны; канцавае тэставанне адаптара TiKV і кантэйнера PostgreSQL 19 належаць да ўзроўню разгортвання і інтэграцыі.
