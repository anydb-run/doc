# anydb_pg_err

PostgreSQL 19 کی تشخیصات، SQLSTATE ڈائریکٹری، اور `db/pg/*` میں مشترک اقسام اور اندرونی فنکشنز کے میٹا ڈیٹا۔

## ماڈیول کی ساخت

- `pg_err`：`PgDiag`، PostgreSQL لائن تشخیص کا پیلوڈ ہے، جو مشترک `anydb_base::SqlDiag` کا متبادل نام ہے۔
- `pg_err_gen`：تیار کردہ SQLSTATE مستقلات، شرائط کے ناموں اور پیغامات کے ٹیمپلیٹس کو بیرونی طور پر دستیاب بناتا ہے، بشمول `SQLSTATE_*`، `lookup_sqlstate`، `lookup_condition` اور `lookup_errmsg_sqlstate`۔
- `oid`：`OidMap`، `pg_type` کے OID اور اَریز کے OID کو برقرار رکھتا ہے، اور پورے ورک اسپیس میں PostgreSQL قسمی نمبروں کا واحد ماخذ ہے۔
- `pg_type`：`PgTypeMeta` ہر قسم کے لیے `oid`، `typname`، `typlen`، `typalign`، `typbyval`، `typarray` اور `typelem` کو یکجا طور پر فراہم کرتا ہے، نیز توسیعی قسموں کے ناموں کا نقشہ اور قسمی ناموں کی تشریح بھی فراہم کرتا ہے۔
- `builtin`：اندرونی فنکشنز کے ناموں کی مکمل فہرست، جسے بائنڈر، ڈیپارسر اور `pg_proc` ڈکشنری مشترکہ طور پر تلاش کرتے ہیں۔

## خصوصیات

بطورِ ڈیفالٹ کوئی خصوصیات شامل نہیں ہیں۔ `errmsg-lookup` صرف اس صورت میں فعال ہوتا ہے جب ٹول یا ٹیسٹ کو SQLSTATE کے مطابق PostgreSQL پیغام ٹیمپلیٹس کو الٹا تلاش کرنے کی ضرورت ہو؛ پروڈکشن امیج میں یہ جدول بطورِ ڈیفالٹ شامل نہیں ہوتا:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## قسمی میٹا ڈیٹا

`OidMap` اور `PgTypeMeta` کو `db/pg/proto`، `db/pg/repl`، `db/pg/binder`، `db/pg/deparse`، `db/pg/plpgsql` اور `db/pg/sysview` مشترکہ طور پر استعمال کرتے ہیں۔ `pg_type` ڈائریکٹری کی قطاریں، قطار کی وضاحت میں `typlen`، اور منطقی نقل کے توسیعی قسموں کے اعلانات سبھی یہیں سے قدریں حاصل کرتے ہیں، تاکہ ہر تہہ الگ الگ عددی جدول برقرار نہ رکھے۔

توسیعی اقسام `i8`، `u8`، `u16`، `u32`، `u64`، `i128`، `u128`، `vector`، `year`، `set64`، `binary_float`، `binary_double`، `raw`، `blob` اور `clob` کو کور کرتی ہیں؛ اسکیلر اور یک بُعدی اَریز کے OID سبھی `OidMap::EXT_BASE` کے بعد کے محفوظ شدہ وقفے میں آتے ہیں۔
