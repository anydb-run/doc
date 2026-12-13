# anydb_sysview

PostgreSQL 19-এর ভার্চুয়াল সিস্টেম ডিরেক্টরি: `pg_catalog` ও `information_schema` রিয়েল-টাইমে সংশ্লেষণ করে; ডিস্কে লেখে না, অনুলিপি করে না, সিঙ্ক অপেক্ষা করে না।

এটি মাল্টি-টেন্যান্ট পরিবেশে সিস্টেম টেবিলের ফুলে যাওয়ার সমস্যা সমাধান করে: দশ লাখ টেবিল থাকলেও দশ লাখ ফিজিক্যাল ডিরেক্টরি লাইন তৈরি হয় না; ক্লায়েন্ট যা দেখে, সেগুলো সব সময় বর্তমান ডিরেক্টরির সঙ্গে সামঞ্জস্যপূর্ণ।

## স্ক্যান

`VirtualSysTableScan` ব্লকভিত্তিক স্ট্রিমে লাইন আউটপুট করে। এনুমারেট করার সময় মেমরি ধ্রুব থাকে; `oid = X`, `attrelid = X` বা `(relnamespace, relname)` প্রেডিকেটগুলো বিশ্লেষণ করে একবার `SYS_META_OID` পয়েন্ট-লুকআপে রূপান্তরিত হয়, পুরো নেমস্পেস স্ক্যান করা হয় না।

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`SessionAuth`-এর `RoleScope` ফিজিক্যালভাবে দৃশ্যমান পরিসর নির্ধারণ করে: ডেটাবেস-স্তরের রোল কেবল বর্তমান ডেটাবেস পড়তে পারে; টেন্যান্ট অ্যাডমিন পুরো টেন্যান্ট পড়তে পারে; ক্লাস্টার সুপারইউজার টেন্যান্টজুড়ে অ্যাক্সেস পায়। টেন্যান্ট-অন্তর্গত আইসোলেশন SQL-এর `WHERE`-এর ওপর নির্ভর করে না।

স্ট্যাটিক ডিকশনারি কম্পাইলেশন সময়ে তৈরি হয়: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` ইত্যাদি; কোয়েরির সময় হিপ মেমরি বরাদ্দ হয় না।

## ডিরেক্টরি কভারেজ

- কোর ডিরেক্টরিতে PG 17/18/19-এর কলাম-বিবর্তন অন্তর্ভুক্ত: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (টেবিলের রো-সিকিউরিটি সুইচ প্রতিফলিত করে), `pg_attribute.attgenerated`, সেই সঙ্গে অন্তর্নিহিত `tableoid` ও `xmin`।
- সিকুয়েন্স, কনস্ট্রেইন্ট, ডিফল্ট, পলিসি ও ট্রিগারের OID একই স্ন্যাপশট-স্তরের অ্যালোকেশন টেবিল থেকে নির্দিষ্ট ক্রমে তৈরি হয়: FNV-1a সিডের সঙ্গে লিনিয়ার প্রোবিং ব্যবহার করে; প্রথমে ইতিমধ্যে সংরক্ষিত OID-গুলো রাখা হয়, ফলে একাধিক অবজেক্টের OID কখনো পুনরাবৃত্তি হয় না।
- `pg_roles`, `pg_user`, `pg_authid` ও `pg_db_role_setting` টেন্যান্ট-রোল ডিরেক্টরি থেকে সংশ্লেষিত হয়: সংযোগের সীমা, মেয়াদ ও অনুমতি ফ্ল্যাগ রোল-মেটাডেটা থেকে নেওয়া হয়; ডেটাবেস ও রোলের টাইমআউট সীমা আলাদাভাবে সেটিং লাইনে প্রক্ষেপিত হয়। উৎস থেকে রোল-মেটাডেটা পাওয়া না গেলে সেশনের নিজস্ব রোলে ফিরে যাওয়া হয়।
- `pg_database.datconnlimit` ডেটাবেসের সংযোগ-সীমা প্রতিফলিত করে; `0` (ইনহেরিট/সীমাবদ্ধ নয়) `-1`-এ ম্যাপ করা হয়।
- মনিটরিং ভিউগুলো pgAdmin 4-এর ড্যাশবোর্ড ও অবজেক্ট ট্রি কভার করে: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` ইত্যাদি। `rolbypassrls` রোলের প্রকৃত `BYPASSRLS` অ্যাট্রিবিউট প্রতিফলিত করে; সুপারইউজারের ক্ষেত্রে এটি সত্য হিসেবে ফিরে আসে।
- সম্পূর্ণ `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` ইত্যাদি।
- `pg_trigger` ফরেন কি থেকে ইন্টারনাল ট্রিগার লাইন তৈরি করে; `pg_policy`/`pg_policies` পলিসি কমান্ড, লুজ বা রেস্ট্রিক্টেড মোড ও রোলের তালিকা প্রক্ষেপ করে; `pg_policies.schemaname` টেবিলের অন্তর্ভুক্ত স্কিমা থেকে বিশ্লেষণ করা হয়; `information_schema.triggers` ও `information_schema.sequences` টেবিল ও সিকুয়েন্স ডিরেক্টরি থেকে রিয়েল-টাইমে সংশ্লেষিত হয়।

## বিলিং ভিউ

`pg_stat_tenant_usage` (9001) থেকে `pg_billing_current` (9005) পর্যন্ত সবই শুধু-পড়া ভার্চুয়াল ভিউ; প্রতি টেন্যান্টে এগুলোর জন্য কোনো স্টোরেজ ব্যবহার হয় না।

`storage_byte_sec` `u128` ও বিলম্বিত ক্যারিওভার ব্যবহার করে: নিষ্ক্রিয় ডেটাবেস খালি বাকেট লেখে না; পড়ার সময় বর্তমান লজিক্যাল সাইজকে অতিবাহিত সেকেন্ডের সঙ্গে গুণ করা হয়। `pg_stat_tenant_usage` একই টেন্যান্টের সব দৃশ্যমান ডেটাবেসকে এক লাইনে একত্র করে; `pg_billing_current`-এর `storage_gb_month` ও `storage_gib_month`ও ক্যারিওভার-পরবর্তী বাইট-সেকেন্ডের ওপর ভিত্তি করে গণনা করা হয়।

## সিস্টেম ফাংশন

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` এবং অনুমতি ও বিবরণ-সংক্রান্ত ফাংশন ইত্যাদি মূল্যায়ন করে। ট্রিগার, রুল ও পার্টিশন ডেসক্রিপ্টরগুলো `MetaSource`-এর অপশনাল মেথডের মাধ্যমে OID অনুসারে কোয়েরি করা হয়; ইনডেক্স ও কনস্ট্রেইন্টের অনুসন্ধান সেশনের দৃশ্যমান পরিসর কভার করে (টেন্যান্ট অ্যাডমিন ও ক্লাস্টার সুপারইউজার ডেটাবেসজুড়ে অনুসন্ধান করতে পারে); উপলব্ধ না হলে 'পাওয়া যায়নি' ত্রুটি ফেরত আসে। `pg_get_viewdef` একই সঙ্গে ভিউ-ও ID গ্রহণ করে; `pg_database_size` বর্তমানে দৃশ্যমান ডেটাবেসে অনুসন্ধান করে এবং ইনডেক্সের বাইটও হিসাবে অন্তর্ভুক্ত করে। `set_config`-এর পরিবর্তন একই সেশনের ভেতর দৃশ্যমান থাকে।
