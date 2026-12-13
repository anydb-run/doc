# anydb_pg_repl

Стандарт PostgreSQL 19 белән TiKV арасындагы ике яклы логик репликация.

Чыгу юнәлешендә TiKV CDC `pgoutput` v1–v4 форматына әверелдерелә; үзгәрешсез PostgreSQL 19 слейвы `anydb` өчен турыдан-туры `CREATE SUBSCRIPTION` башкара ала.

Керү юнәлешендә стандарт төп слейвтан мәгълүмат алына, үзгәрмәгән TOAST баганалары саклана һәм һәр язуга билге куела, шулай итеп чыгу CDC язуны төп слейвка кире җибәрмәсен тәэмин ителә.

## Чыгу

`LsnTsoCodec` TiKV тапшыру вакыт тамгасын PostgreSQL-ның өч позициясенә туры китерә:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Бу туры китерү TSO-ның түбәнге 59 битендә тулы тәртип тәэмин итә. Эшләтеп җибәрү вакытында `assert_commit_ts` тәрәзәдән чыккан вакыт тамгаларын кире кага.

`PrimaryKeepalive.wal_end` `(min_unflushed_commit_ts - 1) << 1` дәрәҗәсеннән артмый; йөрәк тибеше слейвка әле җитмәгән транзакцияләрне расламый.

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` һәм `START_REPLICATION ... LOGICAL` хәбәрләрен эшкәрта. `systemid` өчен `hash64(pd_cluster_id, keyspace_id)` кулланыла, PD идентификаторы тышка чыгарылмый.

`START_REPLICATION`-ның `streaming`, `two_phase` һәм `messages` параметрлары үзгәрешсез рәвештә `StreamSetup`-ка һәм чыгару агымына тапшырыла. `streaming` өчен `proto_version` кимендә 2 булырга тиеш; `two_phase` өчен — кимендә 3 һәм слот булдырылганда `two_phase` кабызылган булырга тиеш, югыйсә протокол хатасы кайтарыла.

Слот халәте `SYS_REPL_SLOT`-ка языла, аренда epoch-ы монотон рәвештә арта. Алу, раслау һәм азат итү операцияләренең барысы да укылган юлга карата compare-and-put язуы булып тора; ике worker бер үк epoch-ны берьюлы яулап ала алмый. Иске worker `LeaseFenced` хатасын ала һәм расланган позицияне капламый. Һәр `StandbyStatusUpdate` вакытында `confirmed_commit_ts - 1` кулланылып, PD-га `SetGCBarrier` чакырыла һәм GC Barrier урнаштырыла; ул keyspace префиксы белән `anydb_ks{id}_slot_{id}` итеп билгеләнә.

`SYS_REPL_SNAPSHOT` кластер дәрәҗәсендә `SNAPSHOT 'export' | 'use' | 'nothing'` язмаларын саклый; теләсә кайсы үзәктәге `tablesync` worker-ы бер үк `snapshot_ts`-ны укый ала. Снапшотны экспортлаганда, башлангыч `COPY` тәмамланганчы аны GC юкка чыгармасын өчен, PD хезмәтенең иминлек ноктасы да теркәлә.

## Кадрлар

`ResolvedHeap` мәгълүмат агымын һәм `SYS_META_OBJ` / `SYS_DDL_JOB` вакыйгаларын `(commit_ts, start_ts)` буенча бер тәртипле агымга берләштерә.

- A режимындагы `TRUNCATE` үзенең тапшыру вакыт тамгасында `Truncate ('T')` хәбәрен җибәрә, анда сорамалның `CASCADE` һәм `RESTART IDENTITY` параметр битләре күрсәтелә; кулланыштан чыккан иске scope теркәлә һәм `old_scope_id`-ның соңыннан бетерелә торган ачкычлары блоклана.
- Киңәйтелгән типлар (`i8..u128`, `vector`) аларга сыланыш бирүче беренче `Relation ('R')`-дан алдынрак `Type ('Y')` хәбәрен җибәрә.
- `Relation` нибары `0x01` төп ачкыч билгесен куя; `NOT NULL` һәм килешелгән кыйммәтләр слейв каталогы тарафыннан бирелә.
- Салкын очракта юк булган `OldValue` өчен `commit_ts - 1` буенча кире эзләү ясала; табылмаса, хата кайтарыла — яңарту беркайчан да өстәү буларак кабул ителми.
- v4 туктатылу язмасы 24 байтлы `abort_lsn` / `abort_time` күрсәткечләрен үз эченә ала.
- Транзакцияләр юл саен чыгарыла, һәр юл арасында җибәрү чираты бушатыла; бер агымда иң күбе 64 MiB буферлана (`ReplConfig::max_buffer_len`).

## Керү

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

`PgReplSubscriber` чиратлап `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, башлангыч `COPY` һәм `START_REPLICATION ... (origin 'none', proto_version '4')` операцияләрен башкара. `applied_lsn` соңгы дискка язылган тапшыру позициясен күрсәтә; чакыручы аны саклап, яңадан тоташканнан соң `resume_from` аша тапшыра ала.

`InboundState` кабул ителгән хәбәрләрне `InboundSink`-ка куллана. `Origin` иң соңгы өске агым чыганагы позициясен теркәп аны куллана; `Message` кулланыла, әмма халәтне үзгәртми; `BeginPrepare` ике этаплы транзакцияне башлый, ә `Prepare` аннары `InboundSink::prepare`-га тапшырыла. `'u'` баганасы очраганда, башта TiKV-ның хәзерге юлы укыла, аннары элекке кыйммәт кире языла; `NULL` беркайчан да язылмый.

Дискка язу ыргагы шул ук вакытта `session_replication_role = replica` хәбәрен дә кабул итә; двигатель һәр транзакциягә `REPL_INBOUND_SOURCE = 1` билгесен куя, бу чыгу `filter_loop` белән бергә ике яклы нульле әйләнмә формалаштыра.

## Арткы чик

`ReplBackend` — саклау килешүенең бердәнбер интерфейсы. Урнаштыру катламы аны keyspace клиенты, каталог кэшы һәм PD клиенты ярдәмендә гамәлгә ашыра; `pg/repl` исә `pg/server` астында урнаша һәм `pg/spi`-га гына таяна.

`PgReplService` `ReplHandlerSpi`-ны гамәлгә ашыра; бәйләнешне һаман да сервер саклый һәм ул PostgreSQL 19 `tablesync` таләпләре нигезендә SQL белән репликация кушымталарын кушып юнәлтә.

## Чикләүләр

- Физик күчереп алу боерыкларын (`BASE_BACKUP`, `UPLOAD_MANIFEST`) кире кагу.
- `REPLICA IDENTITY NOTHING` билгеләнгән таблицаларда `DELETE` кире кагыла: `pgoutput` ачкыч кортежын бирә алмый.
- `prefer` башта TLS аша эшли, сервер яңартуны кире кага ягъында гына яшеренмәгән режимга күчә; `allow` башта яшеренмәгән режим аша эшли, сервер яшеренмәгән режимны кире кага ягъында TLS аша яңадан тырыша. Аутентификация уңышсыз булса, яңадан тырышмый.
- Двигатель белән арткы өлеш бер-берсеннән аерылган; TiKV адаптеры белән PostgreSQL 19 контейнеры арасындагы очтан-очка сынаулар урнаштыру һәм интеграция катламына карый.
