# anydb_pg_repl

Двусторонняя логическая репликация между стандартным PostgreSQL 19 и TiKV.

В исходящем направлении TiKV CDC преобразуется в `pgoutput` v1–v4; не модифицированный репликант PostgreSQL 19 может напрямую выполнить `CREATE SUBSCRIPTION` для `anydb`.

Во входящем направлении потребляется стандартный первичный узел; неизменённые столбцы TOAST сохраняются, а каждая запись помечается меткой, чтобы исходящий CDC не возвращал записи обратно в первичный узел.

## Исходящий поток

`LsnTsoCodec` сопоставляет временную метку фиксации TiKV с тремя позициями PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Это сопоставление задаёт полный порядок по младшим 59 битам TSO. При запуске `assert_commit_ts` отклоняет временные метки, выходящие за пределы окна.

`PrimaryKeepalive.wal_end` не превышает `(min_unflushed_commit_ts - 1) << 1`; heartbeat не подтверждает транзакции, ещё не доставленные на репликант.

`ReplHandlerSpi` обрабатывает `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` и `START_REPLICATION ... LOGICAL`. В качестве `systemid` используется `hash64(pd_cluster_id, keyspace_id)`, при этом идентификатор PD не раскрывается.

Параметры `streaming`, `two_phase` и `messages` из `START_REPLICATION` без изменений передаются в `StreamSetup` и публикуемый поток. Для `streaming` требуется `proto_version` не менее 2, для `two_phase` — не менее 3 и включённая при создании слота опция `two_phase`; иначе возвращается ошибка протокола.

Состояние слота записывается в `SYS_REPL_SLOT`, а эпоха аренды монотонно увеличивается. Получение, подтверждение и освобождение выполняются как операции compare-and-put для уже прочитанных строк; два воркера не могут одновременно выиграть одну и ту же эпоху. Старый воркер получит `LeaseFenced` и не перезапишет уже подтверждённую позицию. При каждом `StandbyStatusUpdate` в PD вызывается `SetGCBarrier` с аргументом `confirmed_commit_ts - 1` для установки барьера сборки мусора; идентификатор имеет префикс keyspace: `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` хранит на уровне кластера записи `SNAPSHOT 'export' | 'use' | 'nothing'`; любой воркер `tablesync` на любом ядре может прочитать один и тот же `snapshot_ts`. При экспорте снимка также регистрируется безопасная точка сервиса PD, чтобы данные не были удалены сборщиком мусора до завершения начального `COPY`.

## Фреймы

`ResolvedHeap` объединяет поток данных и события `SYS_META_OBJ` / `SYS_DDL_JOB` в единую упорядоченную последовательность по `(commit_ts, start_ts)`.

- Расширенные типы (`i8..u128`, `vector`) отправляют `Type ('Y')` до первой ссылки на них в `Relation ('R')`.
- `Relation` устанавливает только флаг первичного ключа `0x01`; ограничения `NOT NULL` и значения по умолчанию предоставляются каталогом репликанта.
- При холодном пропуске `OldValue` запрашивается повторно по `commit_ts - 1`; если данные по-прежнему отсутствуют, выдаётся ошибка — обновление ни в коем случае не рассматривается как вставка.
- Записи об отмене в v4 содержат 24 байта `abort_lsn` / `abort_time`.
- Транзакции генерируются построчно; между строками очередь отправки очищается, а один поток может буферизовать не более 64 MiB (`ReplConfig::max_buffer_len`).

## Входящий поток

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

`SslMode` принимает значения `disable`, `allow`, `prefer`, `require`, `verify-ca` и `verify-full`.

`PgReplSubscriber` последовательно выполняет `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, начальный `COPY` и `START_REPLICATION ... (origin 'none', proto_version '4')`. Параметр `applied_lsn` указывает последнюю зафиксированную позицию; вызывающая сторона может сохранить её и передать в `resume_from` после переподключения.

`InboundState` применяет полученные сообщения к `InboundSink`. `Origin` записывает последнюю позицию верхнего уровня и потребляет данные; `Message` потребляется, но не изменяет состояние; `BeginPrepare` начинает двухфазную транзакцию, а `Prepare` передаёт её в `InboundSink::prepare`. При обнаружении столбца `'u'` сначала считывается текущая строка из TiKV, после чего записывается её исходное значение; `NULL` никогда не записывается.

При вызове хука записи на диск одновременно поступает `session_replication_role = replica`; движок помечает каждую транзакцию флагом `REPL_INBOUND_SOURCE = 1`, что вместе с исходящим `filter_loop` обеспечивает двустороннюю репликацию без циклов.

## Границы бэкенда

`ReplBackend` является единственным контрактом хранения. Уровень развертывания реализует его через клиент keyspace, кэш каталогов и клиент PD; `pg/repl` находится ниже `pg/server` и зависит только от `pg/spi`.

`PgReplService` реализует `ReplHandlerSpi`; соединение по-прежнему принадлежит серверу, который смешивает маршрутизацию SQL и репликационных команд в соответствии с требованиями `tablesync` в PostgreSQL 19.

## Ограничения

- Команды физического копирования (`BASE_BACKUP`, `UPLOAD_MANIFEST`) отклоняются.
- Операция `DELETE` на таблицах с `REPLICA IDENTITY NOTHING` будет отклонена: `pgoutput` не может предоставить кортеж ключа.
- `prefer` сначала использует TLS и откатывается на незашифрованное соединение только при отказе сервера в обновлении; `allow` сначала использует незашифрованное соединение, а при его отклонении сервером повторяет попытку с TLS. При сбое аутентификации повторные попытки не выполняются.
- Движок и бэкенд разделены; адаптер TiKV и сквозное тестирование с контейнером PostgreSQL 19 относятся к уровню развёртывания и интеграции.
