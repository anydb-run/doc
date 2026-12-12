# anydb_pg_err

PostgreSQL 19-এর ডায়াগনস্টিক্স, SQLSTATE ডিরেক্টরি এবং `db/pg/*`-এ শেয়ার করা টাইপ ও বিল্ট-ইন ফাংশনের মেটাডেটা।

## মডিউলের কাঠামো

- `pg_err`:`PgDiag` হলো PostgreSQL লাইন-ডায়াগনস্টিক্স পেলোড, যা শেয়ার করা `anydb_base::SqlDiag`-এর অ্যালিয়াস।
- `pg_err_gen`:জেনারেট করা SQLSTATE কনস্ট্যান্ট, কন্ডিশনের নাম এবং মেসেজ টেমপ্লেট; বাহ্যিকভাবে `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` এবং `lookup_errmsg_sqlstate` প্রদান করে।
- `oid`:`OidMap` `pg_type`-এর OID এবং অ্যারে OID রক্ষণাবেক্ষণ করে; এটি সমগ্র ওয়ার্কস্পেসে PostgreSQL টাইপ নম্বরের একমাত্র উৎস।
- `pg_type`:`PgTypeMeta` প্রতিটি টাইপের `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` এবং `typelem` একীভূতভাবে প্রদান করে; সঙ্গে এক্সটেনশন টাইপের নাম-ম্যাপিং ও টাইপ-নাম রেজোলিউশনও দেয়।
- `builtin`:বিল্ট-ইন ফাংশনের সম্পূর্ণ নাম-তালিকা, যা বাইন্ডার, ডিপার্সার এবং `pg_proc` ডিকশনারি—সবাই মিলে কোয়েরি করে।

## বৈশিষ্ট্য

ডিফল্ট বৈশিষ্ট্যগুলো খালি। `errmsg-lookup` শুধু তখনই সক্রিয় হয়, যখন কোনো টুল বা টেস্টকে SQLSTATE অনুযায়ী PostgreSQL মেসেজ টেমপ্লেট উল্টোভাবে খুঁজতে হয়; প্রোডাকশন ইমেজে ডিফল্টভাবে এই টেবিলটি থাকে না:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## টাইপ মেটাডেটা

`OidMap` এবং `PgTypeMeta`-কে `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` এবং `db/pg/sysview` সবাই শেয়ার করে। `pg_type` ডিরেক্টরির লাইন, লাইন-বিবরণের `typlen` এবং লজিক্যাল রেপ্লিকেশনের এক্সটেনশন টাইপ অ্যানাউন্সমেন্ট—সবই এখান থেকে মান নেয়, যাতে প্রতিটি স্তর আলাদাভাবে নিজস্ব সংখ্যা-তালিকা রক্ষণাবেক্ষণ না করে।

এক্সটেনশন টাইপগুলো `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` এবং `clob`-কে কভার করে; স্কেলার ও একমাত্রিক অ্যারের OID-গুলো `OidMap::EXT_BASE`-এর পরবর্তী সংরক্ষিত পরিসরে থাকে।
