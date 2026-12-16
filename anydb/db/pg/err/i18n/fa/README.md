# anydb_pg_err

رسانه‌های تشخیصی PostgreSQL 19، دایرکتوری SQLSTATE و متادیتای اشتراکیِ نوع‌ها و توابع داخلی در `db/pg/*`.

## ساختار ماژول

- `pg_err`: `PgDiag` دادهٔ تشخیصیِ اتصالات PostgreSQL است که به `anydb_base::SqlDiag` اشتراکی معادل‌سازی شده است.
- `pg_err_gen`: ثابت‌های SQLSTATE تولیدشده، نام‌های شرایط و قالب‌های پیام؛ `SQLSTATE_*`، `lookup_sqlstate`، `lookup_condition` و `lookup_errmsg_sqlstate` را در دسترس قرار می‌دهد.
- `oid`: `OidMap` شناسه‌های OID و آرایه‌ای OID از `pg_type` را نگهداری می‌کند و به‌عنوان منبع واحد اعداد نوع‌های PostgreSQL در سراسر فضای کاری عمل می‌کند.
- `pg_type`: `PgTypeMeta` به‌صورت یکپارچه `oid`، `typname`، `typlen`، `typalign`، `typbyval`، `typarray` و `typelem` هر نوع را فراهم می‌کند و همچنین نگاشت نام‌های نوع‌های افزونه و تعیین نام نوع را ارائه می‌دهد.
- `builtin`: فهرست کاملی از نام‌های توابع داخلی که بین بایندر، دپارسر و دیکشنری `pg_proc` اشتراکی است.

## قابلیت‌ها

هیچ قابلیتی به‌طور پیش‌فرض فعال نیست. `errmsg-lookup` تنها زمانی فعال می‌شود که ابزاری یا آزمونی به جست‌وجوی معکوس قالب‌های پیام PostgreSQL بر اساس SQLSTATE نیاز داشته باشد؛ تصاویر تولیدی به‌طور پیش‌فرض این جدول را همراه ندارند:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## متادیتای نوع

`OidMap` و `PgTypeMeta` بین `db/pg/proto`، `db/pg/repl`، `db/pg/binder`، `db/pg/deparse`، `db/pg/plpgsql` و `db/pg/sysview` اشتراکی هستند. مقادیر `typlen` در ردیف‌های دایرکتوری `pg_type` و توضیحات ردیف‌ها، به‌همراه اعلام‌های نوع افزونه برای تکثیر منطقی، همگی از همین منبع تأمین می‌شوند تا هر لایه مجبور به نگهداری جدول عددی مستقل خود نباشد.

نوع‌های افزونه شامل `i8`، `u8`، `u16`، `u32`، `u64`، `i128`، `u128`، `vector`، `year`، `set64`، `binary_float`، `binary_double`، `raw`، `blob` و `clob` می‌شوند. شناسه‌های OID هم مقادیر اسکالر و هم آرایه‌های یک‌بعدی در محدودهٔ اختصاص‌یافته پس از `OidMap::EXT_BASE` قرار دارند.
