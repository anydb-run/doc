# anydb_pg_net

لایهٔ دسترسی شبکهٔ anydb: هر هستهٔ کاری hio به‌صورت مستقل سوکت‌های TCP و Unix Domain را گوش می‌دهد، مذاکرهٔ راه‌اندازی PostgreSQL و ارتقا به TLS را تکمیل می‌کند و جریان‌های قاب‌بندی‌شدهٔ قابل‌بازاستفاده، مسیریابی لغو بین‌هسته‌ای و خاموشی منظم را فراهم می‌کند.

زمان‌اجرای تک‌هسته‌ای مبتنی بر [hio](https://atomgit.com/net3/hio)؛ در مسیر داغ، وضعیت بین رشته‌ها به‌اشتراک نمی‌گذارد. خاموشی توسط watch سیگنال و پخش بسته‌شدن با بافر صفر هدایت می‌شود و هیچ polling زمانی وجود ندارد.

## ویژگی‌ها

- هر هسته با `bind_reused` روی یک آدرس TCP واحد گوش می‌دهد و کرنل اتصال‌ها را به صف‌های هسته‌های مختلف تخصیص می‌دهد؛ همین رابط همچنین سوکت‌های محلی به‌شکل `/tmp/.s.PGSQL.<port>` را پشتیبانی می‌کند.
- بستهٔ راه‌اندازی هر زیرنسخه‌ای از نسخهٔ اصلی 3 را می‌پذیرد؛ زیرنسخه‌های بالاتر از 3.2 به سمت سرور برگردانده می‌شوند و `NegotiateProtocolVersion` ارسال می‌شود و لایهٔ انتقال پیشاپیش رد نمی‌کند.
- `SSLRequest` درجا به [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) ارتقا می‌یابد و اتصال از pool بافر `NetCore::shared_pool()` همان هسته استفاده می‌کند.
- وقتی بایت اول `0x16` باشد، به‌صورت TLS مستقیم (`sslnegotiation=direct`) پردازش می‌شود: ابتدا peek برای کشف انجام می‌شود، بایت‌ها در صف دریافت کرنل باقی می‌مانند و لایهٔ TLS مستقیماً ClientHello را می‌خواند؛ نیازی به الحاق پیشوند یا انتظار برای `SSLRequest` نیست.
- پس از فعال‌کردن ویژگی `tls` در `hio`، مسیر kTLS طی می‌شود: پس از تکمیل handshake کلیدهای ترافیک به کرنل سپرده می‌شود و وضعیت TLS در فضای کاربر به صفر بازنشانی می‌شود؛ `-EIO` گزارش‌شده توسط کرنل در مرز رکوردها (متناظر با `close_notify` طرف مقابل) به EOF عادی تبدیل می‌شود.
- `NetCfg::tls_mode` مقادیر `Disabled`، `Allow` و `Require` را ارائه می‌دهد: در نبود گواهی‌پیکربندی‌شده، `Allow` به `Disabled` تنزل می‌کند و راه‌اندازی بدون گواهی امکان‌پذیر است؛ `Require` برای `StartupMessage` متنی SQLSTATE `28000` برمی‌گرداند.
- گواهی‌های TLS از طریق `TlsAcceptorSlot` به‌صورت داغ و در سطح تک‌هسته‌ای تعویض می‌شوند؛ SIGHUP خواندن مجدد فایل را آغاز می‌کند و handshakeهای درحال‌اجرا همچنان گواهی قدیمی را به‌کار می‌برند.
- `PgStream` فقط در اولین خواندن یک بلوک 4 KiB را از pool بافر اجاره می‌کند و قاب‌های عادی کپی نمی‌شوند؛ در حالت بیکار بافرهای خواندن/نوشتن در اختیار نگه داشته نمی‌شوند و انتظار بیکار تنها `AsyncReadable::readable()` را دربر می‌گیرد؛ timeout باعث لغو `io.read` درحال‌اجرا نمی‌شود.
- اتصال‌های متنی و kTLS با `into_idle` به `IdleState` خشک و در `hio::idle::IdleTcpSet` park می‌شوند؛ `from_idle` خواندن پسازمانده را ازسر می‌گیرد و اگر هنوز بایت بافرشده باشد `WouldBlock` برمی‌گرداند. اولین خواندن اتصال متنی از `recv_managed()` می‌گذرد.
- `CancelHub` بر اساس `pid % core_cnt`، `CancelReq` را به هستهٔ متعلق به session مسیریابی می‌کند؛ `CancelRegistry` تنها یک MAC کلیددار 16 بایتی نگه می‌دارد و `derive_cancel_secret` می‌تواند کلید را بدون حفظ وضعیت، بر اساس `pid`، نسل اتصال و نسخهٔ پروتکل تولید کند.
- `Shutdown` توسط `watch_shutdown_with` و پخش بسته‌شدن `hio::chan` بیدار می‌شود و `wait()` هیچ فاصلهٔ polling تعیین نمی‌کند.
- کلاینت‌ها به‌صورت یکپارچه با `connect_tcp` (Happy Eyeballs v2) و `connect_uds` شماره‌گیری می‌کنند؛ `PgReplClient` اتصال‌های replication منطقی خروجی را فراهم می‌کند.

## استفاده

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// هر قاب پروتکلی را پس از بستهٔ راه‌اندازی بازتاب کنید.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // اگر درخواستی برای خواندن وجود نداشته باشد، فوراً پاسخ را بازنویسی کنید تا تأخیر در ACK رخ ندهد.
    if conn.stream.buffered_in() == 0 {
      conn.flush().await?;
    }
  }
  conn.flush().await
}

#[hio::main]
async fn main() -> io::Result<()> {
  let listener = Listener::bind_tcp(
    current_net_core(),
    (Ipv4Addr::LOCALHOST, 5432),
    NetCfg::default(),
  )?;
  let stop = Shutdown::new();
  let _ = stop.arm();
  listener.serve(stop, async |conn| echo(conn).await).await?;
  Ok(())
}
```

در زمان‌اجرای چندهسته‌ای از `#[hio::main(core_cnt = 2, mode = "each")]` استفاده کنید؛ هر هسته همین منطق binding را اجرا کند تا آدرس قابل‌بازاستفاده باشد. نمونهٔ کامل را در `examples/echo.rs` ببینید.

## رابط‌ها

### گوش‌دادن

- `Listener::bind_tcp`: با `bind_reused` روی TCP binding می‌کند؛ چندین هسته می‌توانند روی یک آدرس واحد binding کنند.
- `Listener::bind_uds`: روی سوکت Unix Domain binding می‌کند؛ `uds_path(port)` مسیر پیش‌فرض PostgreSQL را برمی‌گرداند.
- `Listener::accept`: اتصال را می‌پذیرد و در صورت نیاز مذاکرهٔ `SSLRequest`/TLS را تکمیل می‌کند؛ سپس `Incoming::Conn` یا `Incoming::Cancel` برمی‌گرداند.
- `Listener::serve`: هر session را inline پردازش می‌کند؛ sessionهای هم‌زمان همگی برای scheduling به `anydb_net::CoreServer` سپرده می‌شوند.
- `NetCfg`: کانال قاب، TLS، `TlsMode`، مسیریابی لغو، timeout راه‌اندازی و `TCP_NODELAY` (به‌طور پیش‌فرض فعال) را پیکربندی می‌کند؛ `tcp_defer_accept`، `keep_alive` و `tcp_user_timeout` به‌ترتیب به `TCP_DEFER_ACCEPT`، `TCP_KEEP*` و `TCP_USER_TIMEOUT` نگاشت می‌شوند و به‌طور پیش‌فرض غیرفعال‌اند؛ اگر backend گزینه را پشتیبانی نکند، تنها log دیباگ ثبت می‌شود و پذیرش قطع نمی‌شود؛ `effective_tls_mode` سیاست اجرایی واقعی را نشان می‌دهد.
- گوش‌دادن `SO_RCVBUF`/`SO_SNDBUF` تنظیم نمی‌کند و تنظیم خودکار بافرهای دریافت و ارسال را به کرنل می‌سپارد.

### sessionها

- `Conn::read_startup`: بستهٔ راه‌اندازی را می‌خواند.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: خواندن و نوشتن قاب‌های نوع‌دار.
- `PgStream::buffered_in`: تعداد بایت‌های درخواستی بافرشده اما مصرف‌نشده.
- `PgStream::pending_out`: تعداد بایت‌های پاسخ در انتظار flush.
- `Conn::into_idle` / `Conn::from_idle`: خشک‌کردن و بازیابی اتصال بیکار؛ `PgStream::into_idle` در صورت وجود بافرهای ارسال یا دریافت، `Error::IdleWouldBlock` برمی‌گرداند.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: حالت‌های متنی، ترکیبی و اجباری TLS؛ `Require` راه‌اندازی متنی را رد می‌کند و به `28000` نگاشت می‌شود.
- `TlsSource::pem` / `der`：منبع گواهی؛ از فایل PEM یا DER تولیدشده در زمان اجرا پشتیبانی می‌شود.
- `TlsAcceptorSlot::new` / `with_pool`：acceptor این هسته را ایجاد می‌کند و از pool بافر مشترک استفاده می‌کند.
- `TlsAcceptorSlot::reload` / `install`：گواهی را دوباره می‌خواند یا جایگزین می‌کند.
- `TlsAcceptorSlot::arm_reload`：با SIGHUP به‌صورت خودکار جایگزینی گرم انجام می‌شود.

### لغو و خاموش‌سازی

- `CancelReq`：POD با طول ثابت، شامل pid، طول کلید و بافر کلید 256 بایتی؛ `new` بازه ۴ تا ۲۵۶ بایت را بررسی می‌کند و `secret_slice` پیشوند معتبر را برمی‌گرداند.
- `CancelHub::new`：برای هر هسته یک صندوق ورودی بدون قفل ایجاد می‌کند.
- `CancelHub::pid_for` / `owner_of` / `route`：بر اساس pid تخصیص، شناسایی و هدایت `CancelReq` کامل را انجام می‌دهد؛ `route_u32` با فراخوانی‌های قدیمیِ صفر-کلید سازگار است.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：ثبت نشست این هسته و بررسی در زمان ثابت؛ هر ورودی فقط ۱۶ بایت MAC ذخیره می‌کند؛ `register_u32` با فراخوانی‌های قدیمی سازگار است.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：بر اساس `pid`، `conn_epoch` و نسخه پروتکل، بدون حفظ حالت `CancelKey` را مشتق می‌کند؛ نشست‌های بیکار نیازی به ذخیره کلید ندارند.
- `is_ktls_close_notify`：`EIO` واقع در مرز رکورد kTLS را شناسایی می‌کند.
- `serve_cancel`：در هسته‌ای که نشست در آن قرار دارد، درخواست لغو را پردازش می‌کند؛ شکست در بررسی، `AbortToken` را فعال نمی‌کند.
- `Shutdown`：قفل‌های به‌اشتراک‌گذاشته‌ی SIGINT/SIGTERM و انتشار اعلامیه‌ی بسته‌شدن را کلون می‌کند؛ `wait` به‌صورت رویدادمحور منتظر می‌ماند و `trigger` به‌صورت دستی فعال می‌شود.

### کلاینت

- `connect_tcp`：Happy Eyeballs v2؛ ابتدا نام را به‌صورت دوپشته تحلیل می‌کند و سپس به‌صورت نوبتی برای رقابت سرعت اقدام می‌کند.
- `connect_uds`：اتصال به سوکت محلی.
- `dial`：بر اساس `Endpoint` به‌صورت یکپارچه انتخاب می‌کند.
- `ReplCfg` و `PgReplClient`：با `replication=database` راه‌اندازی، احراز هویت SCRAM-SHA-256، TLS اختیاری در سطح کاربر (بدون فعال‌سازی استخراج کلید)؛ `start_replication` دستور `START_REPLICATION` را ارسال و تا دریافت `CopyBothResponse` پردازش می‌کند، سپس `XLogData`، `PrimaryKeepalive` و `StandbyStatusUpdate` را ارسال/دریافت می‌کند؛ `stream_mut` برای استفادهٔ مجدد سایر دستورات replication از همان کانال فریم در دسترس است.

## نکات کلیدی طراحی

بافرهای خواندن از `BufPool` اجاره می‌شوند: بلوک اول ثابت 4 KiB است؛ اگر یک فریم در یک یا دو بار خواندن کامل دریافت شود، مستقیماً از آن بافر استفاده می‌شود و کپی فریم‌به‌فریم رخ نمی‌دهد. فریم‌هایی که از سقف 64 KiB pool فراتر روند، به بافر هیپ منتقل می‌شوند؛ ظرفیت به‌اندازهٔ دو برابر اندازهٔ فعلی افزایش می‌یابد و خواندن به‌صورت O(n) تقسیتی انجام می‌شود. پس از مصرف کامل، بافرهایی که بیش از ۴ بلوک خواندن داشته‌اند آزاد می‌شوند؛ بافرهای نوشتن بلافاصله پس از flush بازمی‌گردند و اتصالات بیکار هیچ بافری در سطح کاربر اشغال نمی‌کنند.

سمت نوشتن داده‌ها را به‌صورت دسته‌ای و فریم‌به‌فریم جمع می‌کند. وقتی حجم دسته از ظرفیت بخش اول فراتر رود، بخش دوم جداگانه باز می‌شود و دیگر کل بخش اول به بافر بزرگ‌تری کپی نمی‌شود؛ flush با `hio_buf::IoPair` هر دو بخش را در یک فراخوان `writev` تحویل می‌دهد؛ پاسخ خط لوله معمولاً فقط یک فراخوان سیستمی ایجاد می‌کند.

پیکربندی TLS توسط rustls با `Arc` نگهداری می‌شود؛ این تنها مرز اشتراک‌گذاری در این crate است. پس از برقراری اتصال، هر هسته فقط `Rc<TlsAcceptor>` و `Rc<BufPool>` را نگه می‌دارد.

درخواست‌های لغو ممکن است به هر هسته‌ای برسند؛ `CancelHub` فقط بر اساس pid صندوق ورودی را انتخاب می‌کند و قفلی ایجاد نمی‌کند. هستهٔ مقصد با مقایسهٔ در زمان ثابت، ۱۶ بایت MAC یا کلید مشتق‌شده را بررسی می‌کند؛ پس از تأیید، `AbortSource` همان هسته نشست را مطلع می‌سازد.

TLS مستقیم با `MSG_PEEK` فقط یک بایت را کاوش می‌کند و صف دریافت را مصرف نمی‌کند؛ دست‌زدن، احراز هویت و فریم‌های replication همگی از همان `PgStream` و pool بافرِ هسته‌ای استفاده می‌کنند.
