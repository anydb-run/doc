# anydb

`anydb` — это пакет для сборки встроенного движка AnyDB и входа в протокол: на базе `anydb_runtime`, `anydb_pg_engine` и `anydb_pg_server` он обеспечивает регистрацию модулей `PgModule` со статическим распределением и сборку сервисов протокола `PgProtocolServer`, совместно используемых демоном `anydb_srv` и вызывающими сторонами внутри процесса.

Независимое от протокола пространство ключей с пятью представлениями, каталог плоскости управления, отписки по CDC при сбоях, учёт и координация точек безопасности GC реализованы в `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`); контекст движка PostgreSQL 19, SQL-сессии и бэкенд логической репликации — в `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`), а доступ к хранилищу единообразно подключается через статический интерфейс `anydb_spi_kv::KvStore`.

## Сборка модулей и протоколов

```rust
use std::{net::SocketAddr, rc::Rc};

use anydb::{
  PgModule, PgProtocolServer, module_addr, module_desc, open_protocol_server, server_module_set,
};
use anydb_pg_engine::{AnyDbConfig, EngineCtx, cdc_feed::BackgroundCdcFeed};
use anydb_pg_net::NetCfg;
use anydb_pg_server::ServerCfg;
use anydb_spi_kv::KvStore;

fn build_pg_server<B: KvStore + Clone + 'static>(
  store: B,
  base_addr: SocketAddr,
) -> Result<(SocketAddr, PgProtocolServer<B, BackgroundCdcFeed>), Box<dyn core::error::Error>> {
  let desc = module_desc::<PgModule>();
  let listen_addr = module_addr(base_addr, desc);
  let _modules = server_module_set();

  let engine = Rc::new(EngineCtx::from_backend(store, &AnyDbConfig::default())?);
  let srv = open_protocol_server::<B, BackgroundCdcFeed>(
    engine,
    None,
    ServerCfg::default(),
    NetCfg::default(),
  )?;
  Ok((listen_addr, srv))
}
```

## Основные экспорты

- `PgModule`: описание модуля протокола PostgreSQL из `anydb_pg_engine`; порт по умолчанию — `5432`, суффикс пространства ключей — `"pg"`.
- `EngineModuleDesc`: содержит `engine: EngineId`, `default_port: u16` и `keyspace_suffix: &'static str`; проецируется через `module_desc::<M>()` и перечисляется в `module_li()` для модулей, включённых в текущую сборку.
- `module_addr`: формирует адрес прослушивания модуля на основе IP заданного адреса прослушивания `base` и `EngineModuleDesc::default_port`.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: тип статически распределяемого сервиса протокола на базе `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`, реализующий `anydb_spi_net::ProtocolServerSpi`.
- `open_protocol_server`: собирает `PgProtocolServer<B, C>` из `Rc<EngineCtx<B>>`, опционального арендатора по умолчанию `default_org`, `ServerCfg` и `NetCfg`.
- `server_module_set`: создаёт статический на этапе компиляции `ServerModuleSet`, содержащий `PgModule`.

## Переключатели возможностей

В настоящее время пакет предоставляет только встроенные расширения PostgreSQL и переключатели ABI (по умолчанию включены `default = ["builtin_all", "pg_abi"]`):

- `builtin_all`: одновременно включает `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, `pgext`.
- `pg_abi`: передаёт включение `anydb_pg_engine/pg_abi` дальше.

## Конфигурация и архитектура хранилища

Конфигурация для встроенного режима и среды выполнения `AnyDbConfig` определяется в `anydb_runtime` (и повторно экспортируется из `anydb_pg_engine`); она охватывает локальный каталог данных `data_dir`, списки одноранговых точек входа для нескольких узлов `peer_endpoint_li`, префикс пространства ключей `keyspace`, планирование ядер `worker_core_cnt` / `pin_cpu_li`, память для операторов `work_mem`, окна пагинации `paging_min` / `paging_max`, шаблон таймаута по умолчанию `default_org_timeout`, кэш AutoID `autoid`, `on_conflict_defer_autoid`, политику TLS-прослушивания (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`), а также параметры сброса метрик `usage_flush_interval_ms` / `usage_hourly_retention_day`.

Все представления пространств ключей и операции чтения/записи в транзакциях подключаются через обобщённый статический интерфейс `anydb_spi_kv::KvStore`:

- в производном демоне `anydb_srv` адаптация `KvStore` реализуется через аренду фрагментов и цепочку объектного хранилища (`ShardMgr` + `KvRpcClient` + `ObjStore`);
- при тестировании и проверке встроенной версии можно напрямую передавать экземпляры хранилища, реализующие `KvStore` (например, `anydb_mock_kv::spi::ScopedMemKvStore`), и с помощью `EngineCtx::from_backend`, `SessionHandle` или `AnyDbBuilder` строить одноядерную или многоядерную топологию.

Ключевые ограничения конфигурации:

- `default_org_timeout` служит лишь шаблоном по умолчанию при создании арендатора через `CREATE ORG`; значение `0` по умолчанию означает отсутствие ограничений. Действительный таймаут сессии определяется как минимальное ненулевое значение из четырёх уровней: арендатор, база данных, роль и сессия.
- `tls_mode` по умолчанию равен `TlsMode::Disabled`; указание только сертификатов `tls_cert` / `tls_key` не включает TLS автоматически. Для `TlsMode::Require` необходимо одновременно предоставить сертификат и приватный ключ.
- `worker_core_cnt` должно быть не меньше `1`, а `paging_min` не может превышать `paging_max`.
