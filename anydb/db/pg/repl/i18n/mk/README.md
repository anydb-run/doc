# anydb_pg_repl

Двонасочна логиска репликација меѓу стандарден PostgreSQL 19 и TiKV.

Излезниот правец ги конвертира TiKV CDC насоките во `pgoutput` v1–v4; немодифицирана PostgreSQL 19 реплика може директно да изврши `CREATE SUBSCRIPTION` кон `anydb`.

Влезниот правец користи стандардна примарна, ги зачувува неизменетите TOAST колони и ги означува сите записувања за да се спречи излезниот CDC да ги врати записувањата назад на примарната.

## Излезен

`LsnTsoCodec` ги мапира TiKV временските печати на commit кон три PostgreSQL позиции:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Мапирањето формира целосен редок преку ниските 59 бита на TSO. При старт, `assert_commit_ts` ги одбива временските печати надвор од прозорецот.

`PrimaryKeepalive.wal_end` не надминува `(min_unflushed_commit_ts - 1) << 1`; heartbeat-ите никогаш не потврдуваат трансакции уште не испорачани на репликата.

`ReplHandlerSpi` ги обработува `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` и `START_REPLICATION ... LOGICAL`. `systemid` е поставен на `hash64(pd_cluster_id, keyspace_id)`, без да ја открива PD идентитетот.

Опциите `streaming`, `two_phase` и `messages` на `START_REPLICATION` поминуваат дословно во `StreamSetup` и стримот за објавување. `streaming` бара `proto_version` ≥ 2; `two_phase` бара ≥ 3 и дека `two_phase` е активиран при креирање на слотот, во спротивно се врата грешка во протоколот.

Ставот на слотот се запишува во `SYS_REPL_SLOT`; lease епохата се зголемува монотонo. Придобивањето, потврдувањето и пуштањето се сите compare-and-put записувања врз претходно прочитаната ред, па двај работници никогаш не можат истовремено да го освојат истиот епох; застарениот работник добива `LeaseFenced` и нема да ја преписува веќе потврдена позицијата. Секој `StandbyStatusUpdate` го повикува PD `SetGCBarrier` со `confirmed_commit_ts - 1` за да инсталира GC бариера, идентификувана со keyspace-префиксираната `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` чува записи на ниво кластер за `SNAPSHOT 'export' | 'use' | 'nothing'`, за да може `tablesync` работникот на било кое јадро да ја чита истата `snapshot_ts`. При извоз на снапшот, се регистрира и PD сервисна безбедна точка за да се спречи почетниот `COPY` да биде ослободен преку GC пред да заврши.

## Рамка

`ResolvedHeap` ги спојува податочните стримови со `SYS_META_OBJ` / `SYS_DDL_JOB` настаните во една низа распоредена по `(commit_ts, start_ts)`.

- `TRUNCATE` во Режим A испушта `Truncate ('T')` со својот временски жиг за потврда, носејќи ги опционалите битови `CASCADE` и `RESTART IDENTITY` на изјавата, го регистрира отповиканиот стар обем и го потиснува клучот за одложено бришење за `old_scope_id`.
- Проширени типови (`i8..u128`, `vector`) испраќаат `Type ('Y')` пред првиот `Relation ('R')` што се однесува на нив.
- `Relation` поставува само ознаката за клучен бр. `0x01`; `NOT NULL` и вредностите по насокa се обезбедуваат од каталогот на репликата.
- `OldValue` со ладно недостасување се бара на `commit_ts - 1`; ако сè уште недостасува, се повикава грешка — ажутирањата никогаш не се третираат како вметнувања.
- Записите за прекин во v4 носат 24 бајти од `abort_lsn` / `abort_time`.
- Транзакциите се испуштаат ред по ред; редот за испраќање се испразнува меѓу редовите, а еден тек бафрира најмногу 64 MiB (`ReplConfig::max_buffer_len`).

## Влезен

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

`SslMode` прифаќа `disable`, `allow`, `prefer`, `require`, `verify-ca` и `verify-full`.

`PgReplSubscriber` секвенцијално ги извршува `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, првичниот `COPY` и `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` ја дава последната перзистентна позиција на потврда, која повикувачот може да ја перзистира и да ја пренесе во `resume_from` по повторно поврзување.

`InboundState` ги применува претприќените пораки на `InboundSink`. `Origin` ја забележува најновата позиција на горниот извор и се потрошува; `Message` се потрошува без промена на состојбата; `BeginPrepare` ја отвора двофазната транзакција, а `Prepare` ја делегира на `InboundSink::prepare`. Кога ќе се сретне колона со `'u'`, тековниот ред прво се чита од TiKV и оригиналната вредност се запишува назад — никогаш не се запишува како `NULL`.

Перзистентниот хук исто така ја прима `session_replication_role = replica`; движот секоја транзакција ја означува со `REPL_INBOUND_SOURCE = 1`, што, заедно со исходниот `filter_loop`, формира двосмерна нула-петла.

## Граница на позадина

`ReplBackend` е единствениот договор за складирање. Слотот за распоредување го имплементира со клиент на keyspace, кеш за каталог и клиент на PD; `pg/repl` се наоѓа под `pg/server` и зависи само од `pg/spi`.

`PgReplService` implements `ReplHandlerSpi`. Конекцијата останува задржана на серверската страна, која ги меша и рутира SQL и репликациски наредби според барањата на PostgreSQL 19 `tablesync`.

## Ограничувања

- Одбива физички репликациски наредби (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` на табели со `REPLICA IDENTITY NOTHING` се одбива: `pgoutput` не може да достави клучовата корпа.
- `prefer` прво се обидува со TLS, а префрлувањето во обичен режим се врши само кога сърверот го одбие напредувањето; `allow` прво се обидува со обична врска и повторно се обидува со TLS кога сърверот ја одбие обичната врска. Неуспеси со аутентификацијата не се повторуваат.
- Движокот е одвоено од позадинскиот систем; екст-ту-енд тестирањето на TiKV адаптерот со PostgreSQL 19 контејнер припаѓа на слојот за спроведување и интеграција.
