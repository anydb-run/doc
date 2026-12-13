# anydb_pg_repl

Двосмерна логичка репликација између стандардног PostgreSQL 19 и TiKV-а.

У излазном смеру TiKV CDC се претвара у `pgoutput` v1–v4, а непромењена PostgreSQL 19 реплика може директно да изврши `CREATE SUBSCRIPTION` на `anydb`.

У улазном смеру конзумира се стандардна примарна база, задржавају се непромењене TOAST колоне, а сваком упису се додаје ознака како би се спречило да излазни CDC врати уписе у примарну базу.

## Излазни смер

`LsnTsoCodec` мапира TiKV временску ознаку потврде на три PostgreSQL положаја:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Ова мапа обезбеђује потпун редослед на нижих 59 битова TSO-а. При покретању `assert_commit_ts` одбацује временске ознаке које излазе из прозора.

`PrimaryKeepalive.wal_end` не прелази `(min_unflushed_commit_ts - 1) << 1`, па срцеви не потврђују трансакције које још нису достављене репликама.

`ReplHandlerSpi` обрађује `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` и `START_REPLICATION ... LOGICAL`. `systemid` се узима као `hash64(pd_cluster_id, keyspace_id)` и не излаже PD идентификатор.

Опције `streaming`, `two_phase` и `messages` из `START_REPLICATION` непромењене се прослеђују у `StreamSetup` и објављују током тока. `streaming` захтева да `proto_version` буде најмање 2, а `two_phase` да буде најмање 3 и да је `two_phase` омогућен приликом креирања слота; у супротном враћа се грешка протокола.

Стање слота записује се у `SYS_REPL_SLOT`, а епоха закупa монотоно расте. Преузимање, потврђивање и ослобађање обављају се као compare-and-put уписи на већ прочитане редове, па два worker-а не могу истовремено освојити исту епоху; стари worker добија `LeaseFenced` и не преписује већ потврђене положаје. Сваки `StandbyStatusUpdate` позива PD `SetGCBarrier` са `confirmed_commit_ts - 1` како би поставио GC Barrier, а ознака је `anydb_ks{id}_slot_{id}` са префиксом keyspace-а.

`SYS_REPL_SNAPSHOT` на нивоу кластера чува записе `SNAPSHOT 'export' | 'use' | 'nothing'`, а сваки `tablesync` worker на било ком језгру може да прочита исти `snapshot_ts`. При извозу снапшота региструје се и безбедносна тачка PD сервиса како би се спречило да GC обрише податке пре завршетка почетног `COPY`.

## Фрејмови

`ResolvedHeap` спаја ток података и догађаје из `SYS_META_OBJ` / `SYS_DDL_JOB` у један уређен ток на основу `(commit_ts, start_ts)`.

- У моделу A, `TRUNCATE` шаље `Truncate ('T')` са сопственом временском ознаком потврде, укључујући ознаке опција `CASCADE` и `RESTART IDENTITY` из упита, региструје повучене старе домене и блокира кључеве одложеног брисања са `old_scope_id`.
- Проширени типови (`i8..u128`, `vector`) шаљу `Type ('Y')` пре него што се појави прва `Relation ('R')` која их користи.
- `Relation` поставља само ознаку примарног кључа `0x01`; `NOT NULL` и подразумеване вредности обезбеђује каталог реплике.
- За недостајући `OldValue` из хладног стања врши се потрага на `commit_ts - 1`; ако и даље недостаје, пријављује се грешка, а ажурирање се никада не третира као уметнуће.
- Записи о прекиду у верзији v4 носе 24 бајта за `abort_lsn` / `abort_time`.
- Трансакције се генеришу по редовима, а између сваког реда испоручивачки ред се празни; један ток може да буферише највише 64 MiB (`ReplConfig::max_buffer_len`).

## Улазни смер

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

`SslMode` прихвата `disable`, `allow`, `prefer`, `require`, `verify-ca` и `verify-full`.

`PgReplSubscriber` редом извршава `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, почетни `COPY` и `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` даје последњи записани положај потврде, који позивалац може да сачува и након поновног повезивања проследи у `resume_from`.

`InboundState` примењује примљене поруке на `InboundSink`. `Origin` бележи најновији положај извора и конзумира га, `Message` се конзумира без промене стања, `BeginPrepare` покреће трансакцију у две фазе, а `Prepare` прослеђује `InboundSink::prepare`. Када се наиђе на колону `'u'`, најпре се чита тренутни ред из TiKV-а, а затим се враћа првобитна вредност; никада се не уписује `NULL`.

Кад хук за записивање на диск истовремено прими `session_replication_role = replica`, енџин свакој трансакцији додаје ознаку `REPL_INBOUND_SOURCE = 1`, што заједно са излазним `filter_loop` успоставља двосмерну петљу без повратног преноса.

## Границе позадинског система

`ReplBackend` представља једини уговор о складиштењу. Ниво деплоа имплементира га помоћу keyspace клијента, кеширања каталога и PD клијента; `pg/repl` се налази испод `pg/server` и зависи само од `pg/spi`.

`PgReplService` имплементира `ReplHandlerSpi`, док сервер и даље држи везу и, у складу са захтевима PostgreSQL 19 `tablesync`-а, мешовито усмерава SQL и наредбе за репликацију.

## Ограничења

- Одбијање наредби за физичко реплицирање (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` на табелама са `REPLICA IDENTITY NOTHING` биће одбијен: `pgoutput` не може обезбедити кортегу кључа.
- `prefer` прво покушава TLS, а прекида на нешифровану везу само ако сервер одбаци надградњу; `allow` прво покушава нешифовану везу, а ако сервер одбије нешифовану везу, поново покушава са TLS. Неуспех аутентификације се не понавља.
- Мотор је одвојен од бекенда; крајње-до-крај тестирање TiKV адаптера са PostgreSQL 19 контејнером припада слоју за распоређивање и интеграцију.
