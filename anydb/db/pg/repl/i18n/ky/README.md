# anydb_pg_repl

Стандарт PostgreSQL 19 менен TiKV ортосундагы эки багыттуу логикалык репликация.

Чыгуу багыты TiKV CDCни `pgoutput` v1–v4 форматына айландырат; өзгөртүүсүз PostgreSQL 19 репликасы `anydb` үчүн түздөн-түз `CREATE SUBSCRIPTION` аткара алат.

Кириш багыты стандарттык негизги маалымат базасынан маалымат алат, өзгөрбөгөн TOAST баганаларын сактайт жана ар бир жазууга белги коёт, ошондуктан чыгуу CDC жазууну кайрадан негизги маалымат базасына кайтарбайт.

## Чыгуу

`LsnTsoCodec` TiKVдин бир commit timestamp маанисин PostgreSQLдин үч позициясына карттайт:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Бул карттоо TSOнун төмөнкү 59 битинде толук ирет түзөт. Иштетүү учурунда `assert_commit_ts` терезеден ашкан timestampтарды четтетет.

`PrimaryKeepalive.wal_end` `(min_unflushed_commit_ts - 1) << 1`ден ашпайт, ошондуктан heartbeat репликага али жеткирилбеген транзакцияларды ырастай албайт.

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` жана `START_REPLICATION ... LOGICAL` иштерин иштетет. `systemid` үчүн `hash64(pd_cluster_id, keyspace_id)` алынат; PD идентификатору ачык көрсөтүлбөйт.

`START_REPLICATION` буйругунун `streaming`, `two_phase` жана `messages` параметрлери өзгөртүүсүз `StreamSetup`ке жана чыгаруу агымына өтөт. `streaming` үчүн `proto_version` кеминде 2 болушу, ал эми `two_phase` үчүн кеминде 3 болушу жана слот түзүлгөндө `two_phase` активдештирилгени талап кылынат; болбосо протоколдук ката кайтарылат.

Слоттун абалы `SYS_REPL_SLOT`ке жазылат, ал эми ижара epochу монотондуу өсөт. Алуу, ырастоо жана бошотуу операцияларынын баары окулган саптарга compare-and-put жазуулары аркылуу аткарылат; эки worker бир эле epochту бир убакта жеңе албайт. Эски worker `LeaseFenced` катасын алып, ырасталган позицияны жаңыртпайт. Ар бир `StandbyStatusUpdate` `confirmed_commit_ts - 1` мааниси менен PDнин `SetGCBarrier` функциясын чакырып, GC Barrier орнотот; анын идентификатору keyspace префикси менен `anydb_ks{id}_slot_{id}` түрүндө белгиленет.

`SYS_REPL_SNAPSHOT` кластер деңгээлинде `SNAPSHOT 'export' | 'use' | 'nothing'` жазууларын сактайт; каалаган өзөктөгү `tablesync` workerу бирдей `snapshot_ts` маанисин окуп ала алат. Снимокту экспорттоодо баштапкы `COPY` аяктаганга чейин аны GC тарабынан тазаланып кетүүдөн сактоо үчүн PD кызматынын коопсуздук чекити да катталат.

## Кадрлар

`ResolvedHeap` маалымат агымын жана `SYS_META_OBJ` / `SYS_DDL_JOB` окуяларын `(commit_ts, start_ts)` боюнча бир иреттүү иретке бириктирет.

- A режиминдеги `TRUNCATE` өзүнүн commit timestamp маанисинде `Truncate ('T')` окуясын чыгарат; ага буйруктун `CASCADE` жана `RESTART IDENTITY` параметрлеринин биттери кошулат, эски колдонуу чөйрөлөрү эсептен чыгарылып, `old_scope_id` менен байланышкан кечиктирилген өчүрүү ачкычтары бөгөттөлөт.
- Кеңейтилген типтер (`i8..u128`, `vector`) аларды колдонгон биринчи `Relation ('R')` окуясына чейин `Type ('Y')` окуясын жөнөтөт.
- `Relation` `0x01` негизги ачкыч белгисин гана коёт; `NOT NULL` жана маанилердин демейки маанилери реплика каталогунан берилет.
- Суук жетишсиздик учурундагы `OldValue` `commit_ts - 1` мааниси менен кайра текшерилет; эгер дагы эле жетишсиз болсо, ката кайтарылат, ал эми жаңыртуу эч качан киргизүү катары каралбайт.
- v4түн токтотуу жазуусу 24 байттык `abort_lsn` / `abort_time` маанилерин камтыйт.
- Транзакциялар сап сайын чыгарылат, ар бир саптан кийин жөнөтүү кезеги бошотулат; бир агым эң көп дегенде 64 MiB (`ReplConfig::max_buffer_len`) буферлейт.

## Кириш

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

`SslMode` `disable`, `allow`, `prefer`, `require`, `verify-ca` жана `verify-full` маанилерин кабыл алат.

`PgReplSubscriber` кезеги менен `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, баштапкы `COPY` жана `START_REPLICATION ... (origin 'none', proto_version '4')` иштерин аткарат. `applied_lsn` акыркы дискке жазылган commit позициясын берет; чакыруучу аны туруктуу сактап, кайра туташкандан кийин `resume_from` аркылуу бере алат.

`InboundState` кабыл алынган билдирүүлөрдү `InboundSink`ке колдонот. `Origin` эң акыркы жогорку агымдагы булагдын позициясын жазып, аны колдонот; `Message` колдонулат, бирок абалды өзгөртпөйт; `BeginPrepare` эки баскычтуу транзакцияны баштайт, ал эми `Prepare` андан ары `InboundSink::prepare`ге өтөт. `'u'` баганасына туш болгондо, адегенде TiKVдеги учурдагы сап окулуп, андан соң баштапкы мааниси кайра жазылат; эч качан `NULL` жазылбайт.

Дискке жазуу хуку `session_replication_role = replica` экенин да кабыл алганда, кыймылдаткыч ар бир транзакцияга `REPL_INBOUND_SOURCE = 1` белгисин коёт; бул чыгуу `filter_loop` менен биргеликте эки тараптуу нөл айлампа түзөт.

## Арткы чек аралар

`ReplBackend` — сактоо келишимин ишке ашырган жалгыз компонент. Жайгаштыруу катмары аны keyspace кардары, каталог кэши жана PD кардары аркылуу ишке ашырат; `pg/repl` болсо `pg/server` астында жайгашып, `pg/spi`ге гана көз каранды.

`PgReplService` `ReplHandlerSpi`ди ишке ашырат; туташууну сервер өзү сактайт жана PostgreSQL 19 `tablesync` талаптарына ылайык SQL менен репликация буйруктарын аралаш жөнөтөт.

## Чектөөлөр

- Физикалык репликация буйруктарын (`BASE_BACKUP`, `UPLOAD_MANIFEST`) четке кагуу.
- `REPLICA IDENTITY NOTHING` коюлган таблицалардагы `DELETE` четке кагылат: `pgoutput` ачкыч кортежин бере албайт.
- `prefer` адегенде TLS аркылуу байланышат, сервер жаңыртууну четке какса гана ачык текстке өтөт; `allow` адегенде ачык текст аркылуу байланышат, сервер ачык текстти четке какса TLS менен кайра аракет кылат. Ырастоо ишке ашпаса кайра аракет кылынбайт.
- Двигатель менен аркалык бөлүк бири-биринен көз карандысыз; TiKV адаптеринин жана PostgreSQL 19 контейнеринин учтан-учка чейинки тесттери жайгаштыруу жана интеграциялоо катмарына кирет.
