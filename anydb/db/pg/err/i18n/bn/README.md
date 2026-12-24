# anydb_pg_err

PostgreSQL 19-এর ডায়াগনস্টিক তথ্য, SQLSTATE ক্যাটালগ এবং `db/pg/*`-এর নিচের শেয়ার্ড টাইপ ও বিল্ট-ইন ফাংশন মেটাডাটা।

## মডিউলের কাঠামো

- `pg_err`:`PgDiag` PostgreSQL সংযোগের ডায়াগনস্টিক পেইলোড, যা শেয়ার্ড `anydb_base::SqlDiag`-এর অ্যালিয়াস।
- `pg_err_gen`: জেনারেটেড SQLSTATE ধ্রুব, শর্তের নাম ও বার্তা টেমপ্লেট; প্রদান করে `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` এবং `lookup_errmsg_sqlstate`।
- `oid`: `OidMap` `pg_type`-এ থেকে OID এবং অ্যারে OID রক্ষণাবেক্ষণ করে, যা পুরো কর্মক্ষেত্রে PostgreSQL টাইপ নম্বরের একমাত্র উৎস হিসেবে কাজ করে।
- `pg_type`: `PgTypeMeta` প্রতিটি টাইপের `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` এবং `typelem` সমন্বিতভাবে প্রদান করে, সঙ্গে বর্ধিত টাইপ নাম ম্যাপিং ও টাইপ নাম বিশ্লেষণ।
- `builtin`: বিল্ট-ইন ফাংশন নামের পূর্ণ রেজিস্ট্রি, যা বাইন্ডার, ডিপার্সার এবং `pg_proc` শব্দভাণ্ডারের মধ্যে শেয়ার করা হয়।

## বৈশিষ্ট্য

নির্ধারিতভাবে কোনো সুবিধা চালু থাকে না। `errmsg-lookup` শুধুমাত্র যখন টুল বা পরীক্ষা SQLSTATE-এর মাধ্যমে PostgreSQL বার্তা টেমপ্লেট উল্টো খুঁজতে হয় তখন চালু করা হয়; প্রোডাকশন ইমেজ নির্ধারিতভাবে এই টেবিলটি অন্তর্ভুক্ত করে না:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## টাইপ মেটাডেটা

`OidMap` এবং `PgTypeMeta`-কে `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` এবং `db/pg/sysview` শেয়ার করে। `pg_type` ক্যাটালগ সারি এবং সারি বর্ণনায় থাকা `typlen` মান, তদুপরি লজিক্যাল রিপ্লিকেশনের জন্য বর্ধিত টাইপ ঘোষণা — সবকিছু এখান থেকে উদ্গত, যাতে প্রতিটি স্তর নিজে নিজে সংখ্যামূলক টেবিল রক্ষণাবেক্ষণ না করে।

বর্ধিত টাইপগুলোর মধ্যে রয়েছে `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` এবং `clob`। স্কেলার ও এক-মাত্রিক অ্যারে উভয়ের OID-ই `OidMap::EXT_BASE`-এর পরের সংরক্ষিত রেঞ্জের মধ্যে অবস্থিত।
