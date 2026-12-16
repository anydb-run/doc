# anydb_pg_repl

Стандарт PostgreSQL 19 белән TiKV арасында ике яклы логик репликация.

Чыгу юнәлеше TiKV CDC-ны `pgoutput` v1–v4 форматына әйләндерә; үзгәрешсез PostgreSQL 19 репликасы `anydb`-га турыдан-туры `CREATE SUBSCRIPTION` башкара ала.

Керү юнәлеше стандарт примаридан мәгълүмат ала, үзгәрешсез калган TOAST баганаларын саклый һәм һәр язуны тамгалый, шуның аркасында чыгу CDC-сы язуларны примарига кире җибәрми.

## Чыгу

`LsnTsoCodec` TiKV коммит таймстампын PostgreSQL-ның өч позициясенә карталый:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Бу карталау TSO-ның түбәнге 59 биты өчен тулы тәртип булдыра. Эшләтеп җибәрү вакытында `assert_commit_ts` тәрәзәдән читтәге таймстампларны кире кага.

`PrimaryKeepalive.wal_end` `(min_unflushed_commit_ts - 1) << 1` күләменнән артмый; хартбитлар репликага әле җиткерелмәгән транзакцияләрне беркайчан да расламый.

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` һәм `START_REPLICATION ... LOGICAL` гамәлләрен эшкәрта. `systemid` PD-ның шәхесен ачып бирмичә, `hash64(pd_cluster_id, keyspace_id)` итеп билгеләнә.

`START_REPLICATION`-тагы `streaming`, `two_phase` һәм `messages` параметрлары `StreamSetup`-ка һәм чыгару агымына үзгәрешсез тапшырыла. `streaming` өчен `proto_version` ≥ 2 булырга тиеш; `two_phase` өчен ≥ 3 булуы һәм слот булдырылганда `two_phase`-ның активлаштырылган булуы кирәк, югыйсә протокол хатасы кайтарыла.

Слот халәте `SYS_REPL_SLOT`-ка языла; аренда эпохасы монотон рәвештә арта. Алу, раслау һәм иреккә чыгару эшләренең барысы да алдан укылган юлга каршы чагыштырып-кую язулары булып тора, шуңа күрә ике эшче бер үк эпоханы берьюлы яулап ала алмый; иске эшче `LeaseFenced` хатасын ала һәм инде расланган позицияне капларга тырышмый. Һәр `StandbyStatusUpdate` PD-га `confirmed_commit_ts - 1` белән `SetGCBarrier` чалып, GC-барьерын урнаштыра; ул keyspace префикслы `anydb_ks{id}_slot_{id}` белән билгеләнә.

`SYS_REPL_SNAPSHOT` кластер дәрәҗәсендәге `SNAPSHOT 'export' | 'use' | 'nothing'` язмаларын саклый, шуңа күрә теләсә кайсы төптәге `tablesync` эшчесе бер үк `snapshot_ts`-ны укый ала. Снимок экспортланганда, башлангыч `COPY` тәмамланганчы GC тарафыннан юк ителмәсен өчен, PD хезмәтенең имин ноктасы да теркәлә.

## Кадр

`ResolvedHeap` мәгълүмат агымнарын `SYS_META_OBJ` / `SYS_DDL_JOB` вакыйгалары белән берләштереп, `(commit_ts, start_ts)` буенча тәртипкә салынган бердәм эзлеклелек ясый.

- A режимындагы `TRUNCATE` үзенең коммит вакытында `Truncate ('T')` җибәрә, ул операторның `CASCADE` һәм `RESTART IDENTITY` опция битларын йөртә, кулланудан чыгарылган иске өлкәләрне терки һәм `old_scope_id` өчен кичектерелгән бетерү ачкычын баса.
- Киңәйтелгән типлар (`i8..u128`, `vector`) аларга сылтама ясаган беренче `Relation ('R')` алдыннан `Type ('Y')` җибәрә.
- `Relation` бары тик `0x01` төп ачкыч флагын гына куя; `NOT NULL` һәм килешү буенча кыйммәтләрне реплика каталогы бирә.
- Салкын тайпылышта `OldValue` `commit_ts - 1` вакытында эзләнә; ул һаман юк булса, хата күтәрелә — яңартулар беркайчан да кертүләр итеп каралмый.
- v4 версиясендәге транзакцияне өзү язмалары 24 байтлы `abort_lsn` / `abort_time` мәгълүматын йөртә.
- Транзакцияләр юл саен җибәрелә; җибәрү чираты юллар арасында бушатыла, ә бер агым иң күбе 64 MiB (`ReplConfig::max_buffer_len`) буферлый.

## Керүче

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

`SslMode` `disable`, `allow`, `prefer`, `require`, `verify-ca` һәм `verify-full` кыйммәтләрен кабул итә.

`PgReplSubscriber` `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, башлангыч `COPY` һәм `START_REPLICATION ... (origin 'none', proto_version '4')` буйрыкларын тәртип белән үткәрә. `applied_lsn` соңгы сакланган commit позициясен бирә; аны чакыручы саклап, кабат тоташканнан соң `resume_from` аша тапшырырга мөмкин.

`InboundState` алынган хәбәрләрне `InboundSink` китерә. `Origin` иң соңгы өске агым чыганак позициясен теркәләнә һәм сарыфлана; `Message` халәтне үзгәртергә сарыфлана; `BeginPrepare` ике этаплы транзакция ача, ә `Prepare` `InboundSink::prepare` үзәнгә тапшыра. `'u'` колонка очраганда, заманча юл башта TiKV дан укыла һәм башлангыч кыйммәт кире языла — ул беркайчан да `NULL` итеп язылмый.

Персистентлык хукагы шунда ук `session_replication_role = replica` ала; җитек һәр транзакциягә `REPL_INBOUND_SOURCE = 1` тамгасын баса, бу чыгыш ягы `filter_loop` белән бергә икелек тәртипте буш цикл барлыкка китерә.

## Арка өлеш чиге

`ReplBackend` — бу бары тик бердәнбер туплаучы шарты. Учыру катламы аны keyspace клиент, каталог кэш һәм PD клиент аша гамәлгә асый; `pg/repl` `pg/server` астында урнашкан һәм бары тик `pg/spi` гә генә тәэсәре чына.

`PgReplService` `ReplHandlerSpi` гамәли итә. Бәйлем сервер ягында тотылып кала, ул PostgreSQL 19 `tablesync` таләпләре буенча SQL һәм репликация командаларын катнаштырып юнәлтә.

## Чикләүләр

- Физик репликация командалары (`BASE_BACKUP`, `UPLOAD_MANIFEST`) кире кагыла.
- `REPLICA IDENTITY NOTHING` белән таблицаларда `DELETE` кире кагыла: `pgoutput` ачкыч түпләсен бирә алмый.
- `prefer` иң башлыгы TLS белән башлый һәм генә сервер upgrade-ны кире катканда ачык текстка кайта; `allow` иң башлыгы ачык текст белән башлый һәм сервер ачык текстны кире катканда TLS белән кабатлый. Аутентификация үтәлмәүләре кабатланмый.
- Движок backend-тан аерылган; TiKV адаптерын PostgreSQL 19 контейнер белән тулы цикллы тестлау урнаштыру һәм интеграция катына керә.
