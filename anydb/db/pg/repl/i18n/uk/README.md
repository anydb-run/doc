# anydb_pg_repl

Двонаправлене логічне реплікування між стандартним PostgreSQL 19 і TiKV.

У вихідному напрямку TiKV CDC перетворюється на `pgoutput` v1–v4, а незмінний підлеглий сервер PostgreSQL 19 може безпосередньо виконати `CREATE SUBSCRIPTION` для `anydb`.

У вхідному напрямку споживаються дані зі стандартного головного сервера, зберігаються незмінені стовпці TOAST, а кожен запис позначається міткою, щоб вихідний CDC не повертав його назад на головний сервер.

## Вихідний напрямок

`LsnTsoCodec` відображає один таймстамп фіксації TiKV у три позиції PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Це відображення забезпечує повний порядок за нижніми 59 бітами TSO. Під час запуску `assert_commit_ts` відхиляє таймстампи, що виходять за межі вікна.

`PrimaryKeepalive.wal_end` не перевищує `(min_unflushed_commit_ts - 1) << 1`, тому серцебиття не підтверджує транзакції, які ще не доставлено підлеглому серверу.

`ReplHandlerSpi` обробляє `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` і `START_REPLICATION ... LOGICAL`. Значення `systemid` береться як `hash64(pd_cluster_id, keyspace_id)`, щоб не розкривати ідентифікатор PD.

Параметри `streaming`, `two_phase` і `messages` у `START_REPLICATION` без змін передаються до `StreamSetup` і публікуються в потоці. Для `streaming` потрібна `proto_version` щонайменше 2, а для `two_phase` — щонайменше 3 і ввімкнення `two_phase` під час створення слота; інакше повертається помилка протоколу.

Стан слота записується в `SYS_REPL_SLOT`, епоха оренди монотонно зростає. Отримання, підтвердження й звільнення оренди виконуються як операції compare-and-put для вже прочитаного рядка, тому два worker-и не можуть одночасно виграти одну й ту саму епоху; старий worker отримає `LeaseFenced` і не перезапише вже підтверджену позицію. Кожен `StandbyStatusUpdate` викликає `SetGCBarrier` у PD із значенням `confirmed_commit_ts - 1`, встановлюючи бар'єр GC з ідентифікатором `anydb_ks{id}_slot_{id}` з префіксом keyspace.

`SYS_REPL_SNAPSHOT` зберігає на рівні кластера записи `SNAPSHOT 'export' | 'use' | 'nothing'`, і будь-який `tablesync` worker на будь-якому ядрі може прочитати той самий `snapshot_ts`. Під час експорту знімка також реєструється безпечна точка сервісу PD, щоб початковий `COPY` не був видалений GC до завершення.

## Кадри

`ResolvedHeap` об'єднує потік даних та події `SYS_META_OBJ` / `SYS_DDL_JOB` в один упорядкований потік за ключем `(commit_ts, start_ts)`.

- У режимі A команда `TRUNCATE` надсилає `Truncate ('T')` із власним таймстампом фіксації, включаючи прапорці опцій `CASCADE` і `RESTART IDENTITY`, реєструє виведені з експлуатації старі області дії та блокує ключі затриманого видалення для `old_scope_id`.
- Розширені типи (`i8..u128`, `vector`) надсилають `Type ('Y')` перед першою `Relation ('R')`, яка на них посилається.
- `Relation` встановлює лише прапорець первинного ключа `0x01`; обмеження `NOT NULL` і значення за замовчуванням надаються каталогом підлеглого сервера.
- Для `OldValue`, якого бракує після холодного запуску, виконується пошук за `commit_ts - 1`; якщо його все ще немає, повідомляється помилка, а оновлення ніколи не обробляється як вставка.
- Записи про скасування у версії v4 містять 24-байтові поля `abort_lsn` / `abort_time`.
- Транзакції формуються по рядках; між рядками відправний буфер очищається, а один потік може буферизувати щонайбільше 64 MiB (`ReplConfig::max_buffer_len`).

## Вхідний напрямок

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

`SslMode` приймає значення `disable`, `allow`, `prefer`, `require`, `verify-ca` та `verify-full`.

`PgReplSubscriber` послідовно виконує `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, початковий `COPY` і `START_REPLICATION ... (origin 'none', proto_version '4')`. Значення `applied_lsn` вказує останню записану на диск позицію фіксації; одержувач може зберегти її постійно й передати в `resume_from` після перепідключення.

`InboundState` застосовує отримані повідомлення до `InboundSink`. `Origin` записує останню позицію джерела вгору по потоку та споживає повідомлення; `Message` споживається, але не змінює стан; `BeginPrepare` ініціює двофазову транзакцію, а `Prepare` передає її до `InboundSink::prepare`. Під час обробки стовпця `'u'` спочатку читається поточний рядок із TiKV, після чого записується його початкове значення; `NULL` ніколи не записується.

Якщо хук запису на диск одночасно отримує `session_replication_role = replica`, рушій позначає кожну транзакцію міткою `REPL_INBOUND_SOURCE = 1`, що разом із вихідним `filter_loop` утворює двонаправлений нульовий цикл.

## Межі бекенду

`ReplBackend` є єдиним контрактом зберігання. Рівень розгортання реалізує його за допомогою клієнтів keyspace, кешу каталогів і клієнта PD; `pg/repl` розташований нижче `pg/server` і залежить лише від `pg/spi`.

`PgReplService` реалізує `ReplHandlerSpi`, а з'єднання залишається у володінні сервера, який змішано маршрутизує SQL і реплікаційні команди відповідно до вимог `tablesync` у PostgreSQL 19.

## Обмеження

- Відхиляти команди фізичного копіювання (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Запити `DELETE` до таблиць із `REPLICA IDENTITY NOTHING` відхилятимуться: `pgoutput` не може надати кортеж ключа.
- `prefer` спочатку використовує TLS і переходить на незашифрований зв'язок лише тоді, коли сервер відхиляє підвищення рівня; `allow` спочатку використовує незашифрований зв'язок і, якщо сервер відхиляє його, повторює спробу з TLS. У разі невдалої автентифікації повторна спроба не виконується.
- Рушій відокремлено від бекенду; енд-ту-енд-тестування адаптера TiKV із контейнером PostgreSQL 19 належить до рівня розгортання та інтеграції.
