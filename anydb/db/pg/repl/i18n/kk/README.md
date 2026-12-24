# anydb_pg_repl

Стандартты PostgreSQL 19 мен TiKV арасындағы екіжақты логикалық репликация.

Шығыс бағытта TiKV CDC `pgoutput` v1–v4 форматына түрлендіріледі; өзгертілмеген PostgreSQL 19 қосалқы нұсқасы `anydb` дерекқорына тікелей `CREATE SUBSCRIPTION` орындай алады.

Кіріс бағытта стандартты басты дерекқордан деректер қабылданады, өзгермеген TOAST бағандары сақталады, әрі әр жазу белгіленеді, бұл шығыс CDC-тің жазуды қайтадан басты дерекқорға жіберуіне жол бермейді.

## Шығыс бағыт

`LsnTsoCodec` TiKV-тің коммит уақыт белгісін PostgreSQL-дің үш позициясына сәйкестендіреді:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Бұл сәйкестендіру TSO-ның төменгі 59 битінде толық реттілік құрайды. Іске қосылу кезінде `assert_commit_ts` терезеден тыс уақыт белгілерін қабылдамайды.

`PrimaryKeepalive.wal_end` мәні `(min_unflushed_commit_ts - 1) << 1` шамасынан аспайды, сондықтан жүрек соғу хабарламалары қосалқы нұсқаға әлі жетпеген транзакцияларды растамайды.

`ReplHandlerSpi` `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` және `START_REPLICATION ... LOGICAL` сұрауларын өңдейді. `systemid` мәні `hash64(pd_cluster_id, keyspace_id)` ретінде алынады, ал PD идентификаторы сыртқа шығарылмайды.

`START_REPLICATION` сұрауының `streaming`, `two_phase` және `messages` опциялары өзгеріссіз түрде `StreamSetup` объектісіне және шығарылым ағынына беріледі. `streaming` үшін `proto_version` кемінде 2, ал `two_phase` үшін кемінде 3 болуы және слот жасалған кезде `two_phase` опциясының қосылған болуы қажет; әйтпесе протокол қатесі қайтарылады.

Слоттың күйі `SYS_REPL_SLOT` жазбасына жазылады, ал жалға алу epoch мәні үздіксіз өседі. Оны алу, растау және босату операцияларының бәрі оқылған жазбаға қатысты compare-and-put жазуы болып табылады; екі worker бір epoch-ты бір уақытта ұтып ала алмайды. Ескі worker `LeaseFenced` қатесін алады және расталған позицияны жазылмайды. Әрбір `StandbyStatusUpdate` кезінде `confirmed_commit_ts - 1` мәнімен PD-дің `SetGCBarrier` әдісі шақырылып, GC Barrier орнатылады; ол keyspace префиксі бар `anydb_ks{id}_slot_{id}` атауымен белгіленеді.

`SYS_REPL_SNAPSHOT` кластер деңгейінде `SNAPSHOT 'export' | 'use' | 'nothing'` жазбаларын сақтайды; кез келген ядродағы `tablesync` worker-і бірдей `snapshot_ts` мәнін оқи алады. Снапшотты экспорттау кезінде PD қызметінің қауіпсіздік нүктесі де тіркеледі, бұл бастапқы `COPY` аяқталғанға дейін деректердің GC арқылы жойылып кетуіне жол бермейді.

## Фреймдер

`ResolvedHeap` деректер ағынын `SYS_META_OBJ` / `SYS_DDL_JOB` оқиғаларымен `(commit_ts, start_ts)` бойынша біріктіріп, бірыңғай ретті ағын құрайды.

- Кеңейтілген типтер (`i8..u128`, `vector`) оларды сілтейтін алғашқы `Relation ('R')` оқиғасына дейін `Type ('Y')` оқиғасын жібереді.
- `Relation` тек `0x01` негізгі кілт белгісін орнатады; `NOT NULL` және дефолт мәндері қосалқы нұсқаның каталогынан беріледі.
- Суық кезеңде жоқ `OldValue` мәні `commit_ts - 1` уақытына қарай қайта тексеріледі; егер ол әлі де жоқ болса, қате қайтарылады, ал жаңарту ешқашан енгізу ретінде қарастырылмайды.
- v4 тоқтату жазбасы 24 байттық `abort_lsn` / `abort_time` мәндерін қамтиды.
- Транзакция жолма-жол өндіріледі әрі әр жолдан кейін жіберу кезегі босатылады; бір ағын ең көбі 64 MiB деректі буферлей алады (`ReplConfig::max_buffer_len`).

## Кіріс бағыт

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

`SslMode` `disable`, `allow`, `prefer`, `require`, `verify-ca` және `verify-full` мәндерін қабылдайды.

`PgReplSubscriber` кезекпен `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, бастапқы `COPY` және `START_REPLICATION ... (origin 'none', proto_version '4')` операцияларын орындайды. `applied_lsn` соңғы дискіге жазылған коммит позициясын береді; шақырушы оны тұрақты сақтап, қайта қосылғаннан кейін `resume_from` арқылы бере алады.

`InboundState` қабылданған хабарламаларды `InboundSink` объектісіне қолданады. `Origin` ең соңғы жоғарғы ағын көзінің позициясын тіркеп, оны тұтынады; `Message` тұтынылады, бірақ күйді өзгертпейді; `BeginPrepare` екі кезеңді транзакцияны бастайды, ал `Prepare` оны `InboundSink::prepare` әдісіне тапсырады. `'u'` бағаны кездессе, алдымен TiKV-тің ағымдағы жазбасы оқылып, бастапқы мәні қайта жазылады; ешқашан `NULL` жазылмайды.

Дискіге жазу хукиі `session_replication_role = replica` мәнін де қабылдайды; содан кейін қозғалтқыш әр транзакцияға `REPL_INBOUND_SOURCE = 1` белгісін қояды. Бұл шығыс бағыттағы `filter_loop`-пен бірге екіжақты нөлдік қайталану циклін қамтамасыз етеді.

## Бэкэнд шекарасы

`ReplBackend` — сақтау келісімін іске асыратын жалғыз интерфейс. Орналастыру қабаты оны keyspace клиенті, каталог кэші және PD клиенті арқылы жүзеге асырады; `pg/repl` бөлімі `pg/server` аясында орналасып, тек `pg/spi`-ге тәуелді.

`PgReplService` `ReplHandlerSpi` интерфейсін іске асырады; қосылысты әлі де сервер ұстап тұрады және ол PostgreSQL 19 `tablesync` талаптарына сәйкес SQL сұраулары мен репликация командаларын араластырып бағыттайды.

## Шектеулер

- Физикалық репликация нұсқауларын (`BASE_BACKUP`, `UPLOAD_MANIFEST`) қабылдамау.
- `REPLICA IDENTITY NOTHING` белгіленген кестелердегі `DELETE` әрекеті қабылданбайды: `pgoutput` кілт кортежін бере алмайды.
- `prefer` алдымен TLS арқылы қосылады, тек сервер жаңартуды қабылдамаса ғана ашық мәтінге ауысады; `allow` алдымен ашық мәтін арқылы қосылады, сервер ашық мәтінді қабылдамаса TLS арқылы қайта қосылуға тырысады. Аутентификация сәтсіз болса қайта қосылу жүргізілмейді.
- Қозғалтқыш пен бэкенд бір-бірінен ажыратылған; TiKV адаптері мен PostgreSQL 19 контейнері арасындағы ұштан-ұшқа тестілеу орналастыру және интеграциялау деңгейіне жатады.
