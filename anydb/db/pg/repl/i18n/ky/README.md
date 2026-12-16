# Стандарттуу PostgreSQL 19 менен TiKV ортосундагы эки багыттуу логикалык репликация.

Стандарттуу PostgreSQL 19 менен TiKV ортосундагы эки багыттуу логикалык репликация.

Чыгуу багыты TiKV CDC'ны `pgoutput` v1–v4 форматка айландырат; өзгөртүүсүз PostgreSQL 19 репликасы `anydb`'га түз `CREATE SUBSCRIPTION` буйруктарын аткара алат.

Келиш багыты стандарттуу негизги таблицадан маалымат алат, өзгөрбөгөн TOAST мамычаларын сактайт жана ар бир жазууга белги коюп, чыгуу CDC'сы жазууларды негизги таблицага кайра кайтпагын алдын ала тосот.

## Чыгуу

`LsnTsoCodec` TiKV коммит убактысын үч PostgreSQL позициясына айландырат:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Бул салыштыруу TSO'нун төмөнкү 59 бити боюнча толук иреттештирүүнү түзөт. Баштоодо `assert_commit_ts` терезе четинен чыккан убакыт белгилерин кабыл албайт.

`PrimaryKeepalive.wal_end` `(min_unflushed_commit_ts - 1) << 1` маанисинен ашпайт; heartbeat'тар репликага дагы жеткен эмес транзакцияларды эч качан тастыктай бербейт.

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` жана `START_REPLICATION ... LOGICAL` буйруктарын иштетет. `systemid` `hash64(pd_cluster_id, keyspace_id)` маанисине коюлат, PD атын ачык көрсөтпөйт.

`START_REPLICATION` буйругундагы `streaming`, `two_phase` жана `messages` опциялары ошол эле көрүнүштө `StreamSetup` жана жарыялоо агымына өткөрүлөт. `streaming` үчүн `proto_version` ≥ 2 талап кылынат; `two_phase` үчүн ≥ 3 жана слот түзүүдө `two_phase` ыраат кабыл алынган болушу керек, айтпаса протокол катасы кайтарат.

Слот абалы `SYS_REPL_SLOT`'ко жазылат; лизинг эпохасы монотондуу өсөт. Алуу, тастыктоо жана бошотуу — мурун окулган сапка карата compare-and-put жазуулары болгондуктан, эки жумушчу бир эле эпоханы бир учурда жеңе албайт; мурунку жумушчу `LeaseFenced` алат жана мурун тастыкталган позицияны жаап жазбайт. Ар бир `StandbyStatusUpdate` PD `SetGCBarrier`'ди `confirmed_commit_ts - 1` менен чакырып, GC тоскунун орнотот; ал keyspace алдынан коюлган `anydb_ks{id}_slot_{id}` менен аныкталат.

`SYS_REPL_SNAPSHOT` кластер деңгээлиндеги `SNAPSHOT 'export' | 'use' | 'nothing'` жазууларын сактайт, ошондуктан каалабаган ядродогу `tablesync` жумушчусу бир эле `snapshot_ts`'ти окуп ала алат. Снимок экспорттоодо, биринчи `COPY` аяктаганга чейин GC тарабынан жок кылып коюлбашы үчүн PD service safe point дагы регистрдейт.

## Кадр

`ResolvedHeap` маалымат агымын `SYS_META_OBJ` / `SYS_DDL_JOB` окуялары менен `(commit_ts, start_ts)` боюнча иреттелген бир агымга бириктирет.

- Mode A'нын `TRUNCATE` операциясы өзүнүн коммит убакыт белгисинде `Truncate ('T')` сигналын чыгарып, буйруктун `CASCADE` жана `RESTART IDENTITY` опцияларынын биттерин алып жүрөт, эскирип калган эски масштабдарды каттайт жана `old_scope_id` үчүн кечиктирилген өчүрүү ачкычын басаңдатат.
- Кеңейтүү түрлөрү (`i8..u128`, `vector`) аларга шилтеме берген биринчи `Relation ('R')` сигналынан мурун `Type ('Y')` сигналын жөнөтөт.
- `Relation` болгону `0x01` негизги ачкыч белгисин коёт; `NOT NULL` жана демейки маанилер репликалык каталог тарабынан берилет.
- Салкын тайуу учурундагы `OldValue` мааниси `commit_ts - 1` боюнча изделет; эгер ал дагы эле табылбаса, ката жарыяланат — жаңыртуулар эч качан киргизүү катары каралбайт.
- v4 токтотуу жазуулары 24 байттык `abort_lsn` / `abort_time` маалыматын алып жүрөт.
- Транзакциялар сап сайын чыгарылат; саптардын ортосунда жөнөтүү кезегиндеги маалыматтар тазаланат, ал эми бир агым эң көп дегенде 64 MiB (`ReplConfig::max_buffer_len`) маалыматты буферлейт.

## Кирүү агымы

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

`PgReplSubscriber` `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, баштапкы `COPY` жана `START_REPLICATION ... (origin 'none', proto_version '4')` буйруктарын ырааттуу аткарат. `applied_lsn` акыркы сакталган commit абалын көрсөтөт; чакыруучу аны кайра туташканда сактап, `resume_from` ге бере алат.

`InboundState` кабыл алынган билдирүүлөрдү `InboundSink` ге колдонот. `Origin` акыркы жогорку агым булагынын абалын каттоого алып, колдонулат; `Message` абалды өзгөртпөстөн колдонулат; `BeginPrepare` эки фазалуу транзакцияны ачат, ал эми `Prepare` `InboundSink::prepare` ге өткөрөт. `'u'` мамычасы кездешкенде, учурдагы сап алгач TiKV дөн окулуп, баштапкы мааниси кайра жазылат—ансыз `NULL` катары жазылбайт.

Сактоо хуксу ошондой эле `session_replication_role = replica` кабыл алат; кыймылдаткыч ар бир транзакцияга `REPL_INBOUND_SOURCE = 1` деген белги коёт, бул чыгуучу `filter_loop` менен биригип, эки тараптуу нольдук цикл түзөт.

## Бекенд чек арасы

`ReplBackend` — жалгыз сактоо келиشمеси. Орноштуруу катмары аны keyspace клиенттери, каталог кэшеси жана PD клиенттери аркылуу ишке ашырат; `pg/repl` `pg/server` астында жайгашып, бир гана `pg/spi` ге таянат.

`PgReplService` `ReplHandlerSpi` иретин аткарат. Байланыш сервер тараптан сакталып турат, ал PostgreSQL 19 `tablesync` талаптары боюнча SQL жана репликация буйруктарын аралаштырып жана багыттайт.

## Чектөөлөр

- Физикалык репликация буйруктарын (`BASE_BACKUP`, `UPLOAD_MANIFEST`) четке какат.
- `REPLICA IDENTITY NOTHING` белгиленген жадбалардагы `DELETE` четке кактылат: `pgoutput` ачкыч кортежди берүүгө жөндөмсүз.
- `prefer` алгач TLS колдонуп көрөт жана сервер TLS-ке өтүүнү четке какканда гана жөнөкөй текстке кайтат; `allow` алгач жөнөкөй текстти колдонуп көрөт жана сервер жөнөкөй текстти четке какканда TLS менен кайра аракеттенет. Аутентификация ийгиликсиз болсо, кайра аракет кылынбайт.
- Машыны арткы катмардан бөлүнүп турат; TiKV адаптерин PostgreSQL 19 контейнери менен аяк-аяк тестирлөө орнотуу жана интеграция катмарына таандык.
