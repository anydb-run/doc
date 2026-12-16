# anydb_pg_repl

تکرار منطقی دوجهته میان PostgreSQL 19 استاندارد و TiKV.

جهت خروجی، رویدادهای CDC TiKV را به `pgoutput` نسخه ۱ تا ۴ تبدیل می‌کند؛ کپیِ بدون‌تغییر PostgreSQL 19 می‌تواند مستقیماً دستور `CREATE SUBSCRIPTION` را در مقابل `anydb` اجرا کند.

جهت ورودی، از یک سرور اولیهٔ استاندارد مصرف می‌کند، ستون‌های TOASTِ بدون‌تغییر را حفظ می‌سازد و بر هر نوشتن برچسب می‌زند تا از بازگشت نوشتن‌ها به سرور اولیه از سوی CDC خروجی جلوگیری شود.

## خروجی

`LsnTsoCodec` یک نشان‌زمان تعهد TiKV را به سه موقعیت PostgreSQL نگاشت می‌کند:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

این نگاشت بر روی ۵۹ بیت پایین TSO یک ترتیب کامل تشکیل می‌دهد. در زمان راه‌اندازی، `assert_commit_ts` نشان‌زمان‌های خارج از بازه را رد می‌کند.

`PrimaryKeepalive.wal_end` از `(min_unflushed_commit_ts - 1) << 1` فراتر نمی‌رود؛ ضربان‌های قلب هرگز تراکنش‌هایی را تأیید نمی‌کنند که هنوز به کپی منتقل نشده‌اند.

`ReplHandlerSpi` دستورات `IDENTIFY_SYSTEM`، `TIMELINE_HISTORY`، `CREATE_REPLICATION_SLOT`، `DROP_REPLICATION_SLOT`، `READ_REPLICATION_SLOT` و `START_REPLICATION ... LOGICAL` را مدیریت می‌کند. `systemid` به `hash64(pd_cluster_id, keyspace_id)` تنظیم شده و هویت PD را افشا نمی‌کند.

گزینه‌های `streaming`، `two_phase` و `messages` روی `START_REPLICATION` بدون هیچ تغییری به `StreamSetup` و جریان انتشار منتقل می‌شوند. `streaming` نیازمند `proto_version` ≥ ۲ است؛ `two_phase` نیازمند ≥ ۳ و فعال بودن `two_phase` هنگام ایجاد اسلات می‌باشد، در غیر این صورت خطای پروتکل بازگردانده می‌شود.

وضعیت اسلات در `SYS_REPL_SLOT` نوشته می‌شود؛ دورهٔ اجاره به‌صورت یکنواخت افزایشی است. کسب، تأیید و آزادسازی همگی نوشتن‌های مقایسه-و-ذخیره بر روی ردیفِ پیشینِ خوانده‌شده هستند، بنابراین دو کارگر هرگز نمی‌توانند هم‌زمان بر همان دورهٔ اجاره برنده شوند؛ کارگرِ منسوخ `LeaseFenced` دریافت می‌کند و جایگاهِ پیشینِ تأییدشده را بازنویسی نمی‌کند. هر `StandbyStatusUpdate` با مقدار `confirmed_commit_ts - 1` فراخوان `SetGCBarrier` روی PD را اجرا می‌کند تا مانع GC را نصب کند؛ شناسایی‌شده با پیشوند کیس‌اسپیس `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` رکوردهای سطح خوشه‌ای `SNAPSHOT 'export' | 'use' | 'nothing'` را ذخیره می‌کند تا کارگر `tablesync` در هر هسته بتواند همان `snapshot_ts` را بخواند. هنگام صادرات اسنپ‌شات، یک نقطهٔ امنِ سرویس PD نیز ثبت می‌شود تا از بازیابی GC پیش از تکمیل `COPY` اولیه جلوگیری شود.

## فریم

`ResolvedHeap` جریان‌های داده را با رویدادهای `SYS_META_OBJ` / `SYS_DDL_JOB` ادغام می‌کند و به یک توالی واحد مرتب‌شده بر اساس `(commit_ts, start_ts)` تبدیل می‌سازد.

- در حالت A، `TRUNCATE` رویداد `Truncate ('T')` را در زمان تعویض (commit) خود منتشر می‌کند؛ این رویداد بیت‌های گزینه‌های `CASCADE` و `RESTART IDENTITY` دستور را با خود می‌راند، محدوده‌های کهنه‌ی منسوخ‌شده را ثبت می‌کند و کلید حذف مؤجّل مربوط به `old_scope_id` را سرکوب می‌کند.
- نوع‌های گسترده‌شده (`i8..u128`، `vector`) پیش از اولین `Relation ('R')` که به آن‌ها ارجاع دارد، پیام `Type ('Y')` ارسال می‌کنند.
- `Relation` تنها پرچم کلید اصلی `0x01` را تنظیم می‌کند؛ `NOT NULL` و مقادیر پیش‌فرض توسط کاتالوگ رونوشت تأمین می‌شوند.
- دریافت یک `OldValue` در حالت cache-miss سرد، در `commit_ts - 1` جستجو می‌شود؛ اگر همچنان یافت نشود، خطایی برانگیخته می‌شود — به‌روزرسانی‌ها هرگز به‌عنوان درج (insert) در نظر گرفته نمی‌شوند.
- رکوردهای لغو (abort) در نسخهٔ v4 شامل 24 بایت `abort_lsn` / `abort_time` هستند.
- معامله‌ها به‌صورت ردیف‌به‌ردیف منتشر می‌شوند؛ صف ارسال بین ردیف‌ها تخلیه (flush) می‌شود و هر جریان، حداکثر 64 MiB را بافر می‌کند (`ReplConfig::max_buffer_len`).

## ورودی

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

`PgReplSubscriber` به‌صورت ترتیبی `IDENTIFY_SYSTEM`، `CREATE_REPLICATION_SLOT`، `COPY` اولیه و `START_REPLICATION ... (origin 'none', proto_version '4')` را اجرا می‌کند. `applied_lsn` آخرین موقعیت تعویضِ پایداری‌شده را ارائه می‌دهد که فراخوان می‌تواند آن را پایداری کند و پس از اتصال مجدد، به `resume_from` عبور دهد.

`InboundState` پیام‌های دریافتی را به `InboundSink` اعمال می‌کند. `Origin` آخرین موقعیت منبعِ بالادستی را ثبت و مصرف می‌کند؛ `Message` بدون تغییر وضعیت مصرف می‌شود؛ `BeginPrepare` معامله‌ای دو‌مرحله‌ای (two-phase) را باز می‌کند و `Prepare` را به `InboundSink::prepare` واگذار می‌کند. هنگام برخورد با ستون `'u'`، ردیف فعلی ابتدا از TiKV خوانده و مقدار اصلی به داده‌های مقصد برمی‌گردد — هرگز به‌صورت `NULL` نوشته نمی‌شود.

هوک پایداری‌سازی همچنین `session_replication_role = replica` را دریافت می‌کند؛ موتور هر معامله را با `REPL_INBOUND_SOURCE = 1` مهر می‌کند که در ترکیب با `filter_loop` خروجی، حلقه‌ی صفری دوطرفه را شکل می‌دهد.

## مرز بک‌اند

`ReplBackend` تنها قراردادِ ذخیره‌سازی است. لایه‌ی استقرار آن را با یک کلاینت keyspace، یک کش کاتالوگ و یک کلاینت PD پیاده‌سازی می‌کند؛ `pg/repl` زیر `pg/server` قرار دارد و تنها به `pg/spi` وابسته است.

`PgReplService`، `ReplHandlerSpi` را پیاده‌سازی می‌کند. اتصال از سوی سرور حفظ می‌شود و دستورات SQL و تکثیر را مطابق الزامات `tablesync` پست‌گر SQL ۱۹ ترکیب و مسیریابی می‌کند.

## محدودیت‌ها

- دستورات تکثیر فیزیکی (`BASE_BACKUP`، `UPLOAD_MANIFEST`) رد می‌شوند.
- `DELETE` بر جداول با `REPLICA IDENTITY NOTHING` رد می‌شود: `pgoutput` نمی‌تواند توپل کلیدی را تأمین کند.
- `prefer` ابتدا TLS را امتحان می‌کند و تنها در صورتی که سرور ارتقاء را رد کند، به حالت plaintext برمی‌گردد؛ `allow` ابتدا حالت plaintext را امتحان می‌کند و اگر سرور آن را رد کند، با TLS دوباره تلاش می‌کند. شکست‌های احراز هویت تکرار نمی‌شوند.
- موتور از بک‌اند جدا شده است؛ آزمون end-to-end آداپتور TiKV با یک کانتینر پست‌گر SQL ۱۹ در لایه استقرار و یکپارچگی قرار می‌گیرد.
