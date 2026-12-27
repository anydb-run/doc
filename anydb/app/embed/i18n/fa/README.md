# anydb

`anydb` بستهٔ ورودی نصب موتور جاسازی‌شده و پروتکل AnyDB است: این بسته بر پایهٔ `anydb_runtime`، `anydb_pg_engine` و `anydb_pg_server` ثبت ماژول `PgModule` با تخصیص کاملاً ایستا و نصب سرویس پروتکل `PgProtocolServer` را فراهم می‌کند تا فرآیند نگهبان `anydb_srv` و فراخواننده‌های درون‌فرآیندی از آن به‌طور مشترک استفاده کنند.

فضای کلیدِ پنج‌دیدگاهیِ مستقل از پروتکل، دایرکتوریِ لایهٔ کنترل، لغو اشتراک‌های CDC، هماهنگیِ نقاط امنِ صورتحساب‌دهی و GC توسط `anydb_runtime` (شامل `CoreClusterRuntime`، `CoreKeyspaceSet` و `AnyDbConfig`) بر عهده گرفته می‌شود؛ زمینهٔ موتور PostgreSQL 19، نشست‌های SQL و بک‌اندِ تکثیر منطقی توسط `anydb_pg_engine` (شامل `EngineCtx`، `SessionHandle`، `EmbedSqlSession`، `EmbedReplBackend`، `PgOrgAuth`، `KvOpener`، `AnyDbBuilder` و `AnyDbInstance`) بر عهده گرفته می‌شود و دسترسی به ذخیره‌سازی به‌طور یکپارچه از طریق رابط ایستای `anydb_spi_kv::KvStore` انجام می‌گیرد.

## نصب ماژول و پروتکل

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

## خروجی‌های اصلی

- `PgModule`: توصیف ماژول پروتکل PostgreSQL از `anydb_pg_engine`؛ پورت پیش‌فرض `5432` و پسوند فضای کلید `"pg"` است.
- `EngineModuleDesc`: شامل `engine: EngineId`، `default_port: u16` و `keyspace_suffix: &'static str` است؛ از طریق `module_desc::<M>()` نگاشت می‌شود و در `module_li()` ماژول‌های فعال در زمان کامپایل جاری را برمی‌شمارد.
- `module_addr`: بر پایهٔ IP آدرس گوش‌دادنِ داده‌شده `base` و `EngineModuleDesc::default_port`، آدرس گوش‌دادن ماژول را تولید می‌کند.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: نوع سرویس پروتکل با تخصیص ایستا بر پایهٔ `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>` که `anydb_spi_net::ProtocolServerSpi` را پیاده‌سازی می‌کند.
- `open_protocol_server`: با استفاده از `Rc<EngineCtx<B>>`، تَنِنت پیش‌فرض اختیاری `default_org`، `ServerCfg` و `NetCfg`، `PgProtocolServer<B, C>` را نصب می‌کند.
- `server_module_set`: یک `ServerModuleSet` ایستای زمان کامپایل شامل `PgModule` می‌سازد.

## کلیدهای ویژگی

بستهٔ فعلی تنها کلیدهای افزونه‌های داخلی PostgreSQL و ABI را در دسترس قرار می‌دهد (به‌طور پیش‌فرض `default = ["builtin_all", "pg_abi"]` فعال است):

- `builtin_all`: هم‌زمان `pg_trgm`، `pgcrypto`، `uuid_ossp`، `citext`، `unaccent`، `fuzzystrmatch`، `pgvector`، `hstore` و `pgext` را فعال می‌کند.
- `pg_abi`: فعال‌سازی `anydb_pg_engine/pg_abi` را به‌صورت شفاف منتقل می‌کند.

## پیکربندی و معماری ذخیره‌سازی

پیکربندی جاسازی‌شده و زمان‌اجرا `AnyDbConfig` توسط `anydb_runtime` (و بازصادرکردن از `anydb_pg_engine`) تعریف می‌شود و شامل پوشهٔ دادهٔ محلی `data_dir`، نقاط انتهایی همتای چندگرهی `peer_endpoint_li`، پیشوند فضای کلید `keyspace`، برنامه‌ریزی هسته‌ها `worker_core_cnt` / `pin_cpu_li`، حافظهٔ عملگر `work_mem` و پنجره‌های صفحه‌بندی `paging_min` / `paging_max`، قالب پیش‌فرض زمان‌تایم‌اوت `default_org_timeout`، کش AutoID `autoid`، `on_conflict_defer_autoid`، سیاست گوش‌دادن TLS (شامل `tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`) و پارامترهای تخلیهٔ سنجش `usage_flush_interval_ms` / `usage_hourly_retention_day` است.

تمامی دیدگاه‌های فضای کلید و خواندن/نوشتن تراکنشی به‌طور یکپارچه از طریق تعمیم ایستای `anydb_spi_kv::KvStore` متصل می‌شوند:

- در فرآیند نگهبانِ تولیدی، `anydb_srv` از طریق زنجیرهٔ اجارهٔ شارد و ذخیره‌سازی شیئی (شامل `ShardMgr` + `KvRpcClient` + `ObjStore`) سازگارسازی `KvStore` را پیاده‌سازی می‌کند؛
- در تست‌ها و اعتبارسنجی‌های جاسازی‌شده می‌توان مستقیماً نمونهٔ ذخیره‌سازیِ پیاده‌ساز `KvStore` (مانند `anydb_mock_kv::spi::ScopedMemKvStore`) را وارد کرد و همراه با `EngineCtx::from_backend`، `SessionHandle` یا `AnyDbBuilder` یک توپولوژی تک‌هسته‌ای یا چند‌هسته‌ای ساخت.

محدودیت‌های کلیدی پیکربندی:

- `default_org_timeout` صرفاً به‌عنوان قالب پیش‌فرض هنگام ایجاد تَنِنت با `CREATE ORG` است و مقدار پیش‌فرض `0` به معنای بدون محدودیت است؛ زمان‌تایم‌اوت مؤثر نشست، کمترین مقدار غیرصفر از میان پیکربندی‌های چهار لایهٔ تَنِنت، پایگاه‌داده، نقش و نشست است.
- `tls_mode` به‌طور پیش‌فرض `TlsMode::Disabled` است؛ تنظیم صرفِ جفت گواهی `tls_cert` / `tls_key` به‌طور خودکار TLS را فعال نمی‌کند و `TlsMode::Require` باید هم‌زمان گواهی و کلید خصوصی ارائه دهد.
- `worker_core_cnt` باید بزرگ‌تر یا مساوی `1` باشد و `paging_min` نباید بیشتر از `paging_max` باشد.
