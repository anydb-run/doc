# anydb_pg_err

PostgreSQL 19 کی تشخیصی معلومات، SQLSTATE کٹیلاگ، اور `db/pg/*` کے تحت مشترکہ اقسام اور اندرونی فنکشنز کی میٹاڈیٹا۔

## ماڈیول کی ساخت

- `pg_err`: `PgDiag` PostgreSQL کنکشن کا تشخیصی پے لوڈ ہے، جس کا علیس مشترکہ `anydb_base::SqlDiag` ہے۔
- `pg_err_gen`: جنریٹڈ SQLSTATE کانسٹنٹس، شرط کے نام اور میسج ٹیمپلیٹس؛ `SQLSTATE_*`، `lookup_sqlstate`، `lookup_condition` اور `lookup_errmsg_sqlstate` فراہم کرتا ہے۔
- `oid`: `OidMap` `pg_type` سے حاصل ہونے والے OID اور ایرے OID کی دیکھ بھال کرتا ہے، جو پورے ورک اسپیس میں PostgreSQL قسم نمبروں کا واحد ذریعہ ہے۔
- `pg_type`: `PgTypeMeta` ہر قسم کے لیے `oid`، `typname`، `typlen`، `typalign`، `typbyval`، `typarray` اور `typelem` یکجا فراہم کرتا ہے، ساتھ ہی توسیعی قسم ناموں کی نقشہ بندی اور قسم نام کے تجزیہ کی سہولت بھی۔
- `builtin`: اندرونی فنکشنز ناموں کی مکمل رجسٹری، جو بائنڈر، ڈیپارسر اور `pg_proc` ڈکشنری کے لیے مشترکہ ہے۔

## خصوصیات

بطورِ پیشہِ نظر کوئی بھی خصوصیت فعال نہیں۔ `errmsg-lookup` صرف اس صورت میں فعال ہوتا ہے جب ٹولز یا ٹیسٹس کو SQLSTATE کے ذریعے PostgreSQL میسج ٹیمپلیٹس کی ریورس لوک اپ درکار ہو؛ پروڈکشن امیج میں بطورِ پیشہِ نظر یہ ٹیبل شامل نہیں:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## قسم کا میٹا ڈیٹا

`OidMap` اور `PgTypeMeta` کو `db/pg/proto`، `db/pg/repl`، `db/pg/binder`، `db/pg/deparse`، `db/pg/plpgsql` اور `db/pg/sysview` میں مشترکہ استعمال کیا جاتا ہے۔ `pg_type` کٹیلاگ لائنز اور رائز ڈسکرپشن میں `typlen` کے اقدار، اور لوژکل ریپلیکیشن کی توسیعی قسم ڈیکلیریشنز، سب یہاں سے حاصل ہوتی ہیں تاکہ ہر لیول اپنی نمبری ٹیبلز نہ رکھے۔

توسیع کردہ اقسام میں `i8`، `u8`، `u16`، `u32`، `u64`، `i128`، `u128`، `vector`، `year`، `set64`، `binary_float`، `binary_double`، `raw`، `blob` اور `clob` شامل ہیں۔ اسکیلر اور یک بُعدی اَرایوں کے OID دونوں `OidMap::EXT_BASE` کے بعدِ محفوظ حدود میں واقع ہیں۔
