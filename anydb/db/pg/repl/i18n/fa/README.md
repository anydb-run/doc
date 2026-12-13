# anydb_pg_repl

تکثیر منطقی دوطرفه بین PostgreSQL 19 استاندارد و TiKV.

در مسیر خروجی، TiKV CDC به `pgoutput` نسخه‌های v1–v4 تبدیل می‌شود و پایگاه دادهٔ تابعی PostgreSQL 19 که دست‌کاری نشده است، می‌تواند مستقیماً روی `anydb` دستور `CREATE SUBSCRIPTION` را اجرا کند.

در مسیر ورودی، پایگاه دادهٔ اصلی استاندارد مصرف می‌شود، ستون‌های TOAST دست‌نخورده حفظ می‌شوند و به هر نوشتار برچسب زده می‌شود تا CDC خروجی نوشتار را دوباره به پایگاه دادهٔ اصلی بازنگرداند.

## مسیر خروجی

`LsnTsoCodec` یک مهر زمانی تأیید TiKV را به سه موقعیت PostgreSQL نگاشت می‌کند:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

این نگاشت در 59 بیت پایین TSO ترتیب کلی ایجاد می‌کند. هنگام راه‌اندازی، با `assert_commit_ts` مهرهای زمانی خارج از پنجره رد می‌شوند.

`PrimaryKeepalive.wal_end` از `(min_unflushed_commit_ts - 1) << 1` تجاوز نمی‌کند و پیام‌های هارت‌بییت تراکنش‌هایی را که هنوز به پایگاه دادهٔ تابعی نرسیده‌اند تأیید نمی‌کنند.

`ReplHandlerSpi` دستورات `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT`، `READ_REPLICATION_SLOT` و `START_REPLICATION ... LOGICAL` را پردازش می‌کند. `systemid` از `hash64(pd_cluster_id, keyspace_id)` گرفته می‌شود و شناسهٔ PD را در معرض دید قرار نمی‌دهد.

گزینه‌های `streaming`، `two_phase` و `messages` در `START_REPLICATION` بدون تغییر به `StreamSetup` و جریان انتشار وارد می‌شوند. `streaming` مستلزم آن است که `proto_version` دست‌کم 2 باشد؛ `two_phase` نیز مستلزم آن است که دست‌کم 3 باشد و هنگام ایجاد اسلات `two_phase` فعال بوده باشد، در غیر این صورت خطای پروتکل بازگردانده می‌شود.

وضعیت اسلات در `SYS_REPL_SLOT` نوشته می‌شود و دورهٔ اجاره به‌صورت یکنواخت افزایش می‌یابد. دریافت، تأیید و آزادسازی همگی به‌صورت نوشتن compare-and-put روی سطرهای خوانده‌شده انجام می‌شوند؛ دو worker نمی‌توانند هم‌زمان یک دورهٔ واحد را به دست آورند. worker قدیمی `LeaseFenced` دریافت می‌کند و موقعیت تأییدشده را بازنویسی نمی‌کند. هر `StandbyStatusUpdate` با `confirmed_commit_ts - 1`، `SetGCBarrier` را در PD فراخوانی می‌کند تا GC Barrier ایجاد شود؛ شناسه نیز به‌صورت `anydb_ks{id}_slot_{id}` با پیشوند keyspace تنظیم می‌شود.

`SYS_REPL_SNAPSHOT` رکورد `SNAPSHOT 'export' | 'use' | 'nothing'` را در سطح کلستر ذخیره می‌کند؛ هر worker `tablesync` روی هر هسته‌ای می‌تواند همان `snapshot_ts` را بخواند. هنگام صدور snapshot، نقطهٔ امن سرویس PD نیز ثبت می‌شود تا پیش از تکمیل `COPY` اولیه داده‌ها توسط GC پاک نشوند.

## فریم‌ها

`ResolvedHeap` جریان داده‌ها و رویدادهای `SYS_META_OBJ` / `SYS_DDL_JOB` را بر اساس `(commit_ts, start_ts)` در یک ترتیب واحد ادغام می‌کند.

- `TRUNCATE` در الگوی A در مهر زمانی تأیید خود `Truncate ('T')` را صادر می‌کند؛ گزینه‌های `CASCADE` و `RESTART IDENTITY` عبارت را همراه خود دارد، دامنه‌های قدیمی بازنشسته را ثبت می‌کند و کلیدهای حذف تأخیری مربوط به `old_scope_id` را مسدود می‌کند.
- انواع افزونه‌ای (`i8..u128`، `vector`) پیش از اولین `Relation ('R')` که به آن‌ها اشاره می‌کند، `Type ('Y')` را ارسال می‌کنند.
- `Relation` تنها نشانگر کلید اصلی `0x01` را تنظیم می‌کند؛ `NOT NULL` و مقادیر پیش‌فرض را دایرکتوری پایگاه دادهٔ تابعی فراهم می‌کند.
- `OldValue` که به‌صورت سرد در دسترس نیست در `commit_ts - 1` دوباره جست‌وجو می‌شود؛ اگر همچنان در دسترس نباشد خطا ایجاد می‌شود و به‌هیچ‌وجه به‌روزرسانی به‌عنوان درج در نظر گرفته نمی‌شود.
- رکوردهای لغو v4 شامل 24 بایت `abort_lsn` / `abort_time` هستند.
- تراکنش‌ها سطر به سطر تولید می‌شوند و بین هر سطر صف ارسال خالی می‌شود؛ هر جریان حداکثر 64 MiB (`ReplConfig::max_buffer_len`) بافر می‌کند.

## مسیر ورودی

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

`SslMode` مقادیر `disable`، `allow`، `prefer`، `require`، `verify-ca` و `verify-full` را می‌پذیرد.

`PgReplSubscriber` به‌ترتیب `IDENTIFY_SYSTEM`، `CREATE_REPLICATION_SLOT`، `COPY` اولیه و `START_REPLICATION ... (origin 'none', proto_version '4')` را اجرا می‌کند. `applied_lsn` آخرین موقعیت تأییدشدهٔ ذخیره‌شده روی دیسک را ارائه می‌دهد؛ فراخواننده می‌تواند آن را به‌صورت پایدار ذخیره کند و پس از اتصال مجدد به `resume_from` منتقل کند.

`InboundState` پیام‌های دریافتی را روی `InboundSink` اعمال می‌کند. `Origin` آخرین موقعیت منبع بالادستی را ثبت و مصرف می‌کند؛ `Message` مصرف می‌شود اما وضعیت را تغییر نمی‌دهد؛ `BeginPrepare` یک تراکنش دوفازی را آغاز می‌کند و `Prepare` سپس آن را به `InboundSink::prepare` واگذار می‌کند. هنگام برخورد با ستون `'u'`، ابتدا سطر فعلی TiKV خوانده و سپس مقدار اصلی بازنویسی می‌شود؛ هرگز مقدار `NULL` نوشته نمی‌شود.

وقتی هوک ذخیره‌سازی روی دیسک هم‌زمان `session_replication_role = replica` را دریافت می‌کند، موتور به هر تراکنش `REPL_INBOUND_SOURCE = 1` می‌زند تا همراه با `filter_loop` خروجی حلقهٔ بازگشتی صفر دوطرفه ایجاد شود.

## مرزهای بک‌اند

`ReplBackend` تنها قرارداد ذخیره‌سازی است. لایهٔ استقرار آن را با کلاینت keyspace، کش دایرکتوری و کلاینت PD پیاده‌سازی می‌کند؛ `pg/repl` در زیر `pg/server` قرار دارد و تنها به `pg/spi` وابسته است.

`PgReplService`، `ReplHandlerSpi` را پیاده‌سازی می‌کند؛ اتصال همچنان در اختیار سرور باقی می‌ماند و سرور طبق الزامات `tablesync` در PostgreSQL 19 دستورات SQL و تکثیر را به‌صورت ترکیبی مسیریابی می‌کند.

## محدودیت‌ها

- دستورهای کپی فیزیکی (`BASE_BACKUP`، `UPLOAD_MANIFEST`) رد می‌شوند.
- دستور `DELETE` روی جداولی که `REPLICA IDENTITY NOTHING` دارند رد خواهد شد: `pgoutput` قادر به ارائه تاپل کلید نیست.
- حالت `prefer` ابتدا از TLS استفاده می‌کند و تنها در صورت رد ارتقا توسط سرور به ارتباط متنی بازمی‌گردد؛ حالت `allow` ابتدا از ارتباط متنی استفاده می‌کند و اگر سرور آن را رد کند، با TLS تلاش مجدد می‌شود. شکست احراز هویت منجر به تلاش مجدد نمی‌شود.
- موتور از بک‌اند جدا شده است؛ تست انتهای به انتهای آداپتور TiKV با کانتینر PostgreSQL 19 در لایه استقرار و یکپارچه‌سازی قرار می‌گیرد.
