# anydb_pg_err

PostgreSQL 19 ৰোগনিৰ্ণয়, SQLSTATE নিৰ্দেশিকা, আৰু `db/pg/*`-ত থকা শ্বেয়াৰ কৰা টাইপ আৰু অন্তৰ্নিহিত ফাংচনৰ মেটাডেটা।

## মডিউলৰ গঠন

- `pg_err`：`PgDiag` হৈছে PostgreSQL লাইন-ৰোগনিৰ্ণয় পেলোড, যি শ্বেয়াৰ কৰা `anydb_base::SqlDiag`-লৈ আলিয়াছ কৰে।
- `pg_err_gen`：উৎপন্ন কৰা SQLSTATE ধ্ৰুৱক, চৰ্তৰ নাম আৰু বাৰ্তাৰ টেমপ্লেটসমূহ; বাহিৰলৈ `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` আৰু `lookup_errmsg_sqlstate` প্ৰকাশ কৰে।
- `oid`：`OidMap`-এ `pg_type`-ৰ OID আৰু অৰে-আইডআইওসমূহ বজাই ৰাখে; সমগ্ৰ কাৰ্যক্ষেত্ৰৰ বাবে PostgreSQL টাইপ নম্বৰৰ একমাত্ৰ উৎস।
- `pg_type`：`PgTypeMeta`-এ প্ৰতিটো টাইপৰ `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` আৰু `typelem` একে ঠাইত প্ৰদান কৰে; লগতে এক্সটেণ্ডেড টাইপৰ নাম মেপিং আৰু টাইপ নাম বিশ্লেষণো কৰে।
- `builtin`：অন্তৰ্নিহিত ফাংচনৰ নামৰ সম্পূৰ্ণ তালিকা, যিয়ে বাইণ্ডাৰ, ডিপাৰ্ছাৰ আৰু `pg_proc` ডিকচনাৰী একেলগে কুৱাৰী কৰিব পাৰে।

## বৈশিষ্ট্য

ডিফল্ট বৈশিষ্ট্যসমূহ খালী। `errmsg-lookup` কেৱল সঁজুলি বা পৰীক্ষাত SQLSTATE অনুসৰি PostgreSQL বাৰ্তাৰ টেমপ্লেট উল্টা বিচাৰিব লগীয়া হ’লেহে সক্ৰিয় কৰা হয়; প্ৰডাকচন ইমেজত ডিফল্টভাৱে এই তালিকা অন্তৰ্ভুক্ত নহয়:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## টাইপ মেটাডেটা

`OidMap` আৰু `PgTypeMeta`-ক `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` আৰু `db/pg/sysview`-এ একেলগে ব্যৱহাৰ কৰে। `pg_type` নিৰ্দেশিকাৰ ৰ’-সমূহ, ৰ’-বিৱৰণীৰ `typlen`, আৰু লজিকেল ৰেপ্লিকেচনৰ এক্সটেণ্ডেড টাইপ ঘোষণা—সকলো ইয়াৰ পৰাই মূল্য লয়; ফলত প্ৰতিটো স্তৰে নিজা নিজা সংখ্যা-তালিকা বজাই ৰাখিব নালাগে।

এক্সটেণ্ডেড টাইপসমূহে `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` আৰু `clob` অন্তৰ্ভুক্ত কৰে; স্কেলাৰ আৰু একমাত্ৰিক অৰেৰ OID-সমূহ `OidMap::EXT_BASE`-ৰ পিছৰ সংৰক্ষিত পৰিসৰত পৰে।
