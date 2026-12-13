# anydb_pg_repl

Стандартна двупосочна логическа репликация между PostgreSQL 19 и TiKV.

В изходящата посока TiKV CDC се преобразува в `pgoutput` v1–v4, а непроменена реплика на PostgreSQL 19 може директно да изпълни `CREATE SUBSCRIPTION` върху `anydb`.

Входящата посока консумира стандартния основен клъстер, запазва непроменените TOAST колони и маркира всяка операция по запис, за да предотврати връщането на записите от изходящия CDC обратно към основния.

## Изходяща посока

`LsnTsoCodec` картографира един TiKV времеви печат на фиксиране към три позиции в PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Това картографиране осигурява пълен ред върху ниските 59 бита на TSO. При стартиране `assert_commit_ts` отхвърля времеви печати извън зададения диапазон.

`PrimaryKeepalive.wal_end` не надвишава `(min_unflushed_commit_ts - 1) << 1`, така че сърдечните удари не потвърждават транзакции, които все още не са доставени на репликата.

`ReplHandlerSpi` обработва `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` и `START_REPLICATION ... LOGICAL`. `systemid` се изчислява като `hash64(pd_cluster_id, keyspace_id)` и не разкрива идентификатора на PD.

Опциите `streaming`, `two_phase` и `messages` от `START_REPLICATION` се предават непроменени към `StreamSetup` и изходящия поток. `streaming` изисква `proto_version` да бъде поне 2, а `two_phase` — поне 3 и да е активирано при създаването на слота; в противен случай се връща грешка на протокола.

Състоянието на слота се записва в `SYS_REPL_SLOT`, а епохата на наема се увеличава монотонно. Получаването, потвърждаването и освобождаването се извършват чрез compare-and-put върху вече прочетения ред, така че два работни процеса не могат едновременно да спечелят една и съща епоха; старият работен процес получава `LeaseFenced` и не надписва потвърдената позиция. При всяко `StandbyStatusUpdate` се извиква `SetGCBarrier` на PD с `confirmed_commit_ts - 1`, за да се инсталира GC Barrier, идентифициран като `anydb_ks{id}_slot_{id}` с префикс на keyspace.

`SYS_REPL_SNAPSHOT` запазва на ниво клъстер записи от вида `SNAPSHOT 'export' | 'use' | 'nothing'`, така че всеки `tablesync` работен процес на който и да е възел може да прочете един и същ `snapshot_ts`. При експортирането на моментна снимка се регистрира и безопасна точка на PD, за да не бъде тя изчистена от GC преди завършването на началния `COPY`.

## Кадри

`ResolvedHeap` комбинира потока данни и събитията `SYS_META_OBJ` / `SYS_DDL_JOB` в един подреден поток според `(commit_ts, start_ts)`.

- При режим A `TRUNCATE` изпраща `Truncate ('T')` на собствения си времеви печат на фиксиране, като включва битовите флагове за опциите `CASCADE` и `RESTART IDENTITY` на инструкцията, регистрира излезлите от употреба стари обхвати и блокира ключовете за отложено изтриване на `old_scope_id`.
- Разширените типове (`i8..u128`, `vector`) изпращат `Type ('Y')` преди първата `Relation ('R')`, която ги използва.
- `Relation` задава само флага за първичен ключ `0x01`; ограниченията `NOT NULL` и стойностите по подразбиране се предоставят от каталога на репликата.
- При студено липсващо съдържание `OldValue` се търси обратно на `commit_ts - 1`; ако все още липсва, се генерира грешка и обновяването никога не се третира като вмъкване.
- Записите за прекратяване във v4 съдържат 24 байта за `abort_lsn` / `abort_time`.
- Транзакциите се генерират ред по ред и между редовете изходящата опашка се изпразва; един поток буферира най-много 64 MiB (`ReplConfig::max_buffer_len`).

## Входяща посока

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

`SslMode` приема стойностите `disable`, `allow`, `prefer`, `require`, `verify-ca` и `verify-full`.

`PgReplSubscriber` последователно изпълнява `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, началния `COPY` и `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` посочва последната фиксирана позиция, записана на диск; потребителят може да я запази и да я предаде чрез `resume_from` след повторно свързване.

`InboundState` прилага получените съобщения към `InboundSink`. `Origin` записва най-новата позиция на източника и я консумира, `Message` се консумира без да променя състоянието, `BeginPrepare` започва двуфазна транзакция, а `Prepare` я предава на `InboundSink::prepare`. При среща със столб `'u'` първо се чете текущият ред от TiKV и стойността се записва обратно, без никога да се задава `NULL`.

Когато хукът за записване на диск едновременно получи `session_replication_role = replica`, механизмът маркира всяка транзакция с `REPL_INBOUND_SOURCE = 1`, което заедно с изходящия `filter_loop` осигурява двупосочна връзка без цикъл.

## Граница на бекенда

`ReplBackend` е единственият договор за съхранение. Нивото на внедряване го реализира чрез клиент за keyspace, кеш на каталога и клиент за PD; `pg/repl` се намира под `pg/server` и зависи единствено от `pg/spi`.

`PgReplService` реализира `ReplHandlerSpi`, като връзката остава държана от сървърния край, който смесено маршрутизира SQL и репликационни команди според изискванията на `tablesync` в PostgreSQL 19.

## Ограничения

- Отказ от изпълнение на команди за физическо реплициране (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` върху таблица с `REPLICA IDENTITY NOTHING` се отхвърля: `pgoutput` не може да предостави ключовия кортеж.
- `prefer` първо използва TLS и преминава към незащитен канал само ако сървърът отхвърли надграждането; `allow` първо използва незащитен канал и ако сървърът го отхвърли, повтаря опита с TLS. Неуспешното удостоверяване не се повтаря.
- Двигателят е отделен от бекенда; тестът от край до край между адаптера на TiKV и контейнера с PostgreSQL 19 принадлежи на слоя за разполагане и интеграция.
