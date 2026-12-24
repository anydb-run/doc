# anydb_sysview

PostgreSQL 19-এর ভার্চুয়াল সিস্টেম ডিরেক্টরি: `pg_catalog` ও `information_schema` রিয়েল-টাইমে সংশ্লেষণ করে; ডিস্কে লেখে না, অনুলিপি করে না, সিঙ্ক অপেক্ষা করে না।

এটি একাধিক সংস্থার পরিস্থিতিতে সিস্টেম টেবিলের প্রসারণের সমস্যাটি সমাধান করে: দশ লাখ টেবিল থাকলেও দশ লাখ সারির ভৌত ডিরেক্টরি তৈরি হয় না, এবং ক্লায়েন্ট যে বস্তুগুলো দেখে সেগুলো সর্বদা বর্তমান ডিরেক্টরির সঙ্গে সামঞ্জস্যপূর্ণ থাকে।

## স্ক্যান

`VirtualSysTableScan` ব্লকভিত্তিক স্ট্রিমে লাইন আউটপুট করে। এনুমারেট করার সময় মেমরি ধ্রুব থাকে; `oid = X`, `attrelid = X` বা `(relnamespace, relname)` প্রেডিকেটগুলো বিশ্লেষণ করে একবার `SYS_META_OID` পয়েন্ট-লুকআপে রূপান্তরিত হয়, পুরো নেমস্পেস স্ক্যান করা হয় না।

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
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

`SessionAuth`-এর `RoleScope` ভৌতভাবে দৃশ্যমান পরিসর নির্ধারণ করে: ডেটাবেস-স্তরের ভূমিকা কেবল নিজের ডেটাবেস পড়ে, সংস্থা-অ্যাডমিন পুরো সংস্থা পড়ে, আর ক্লাস্টার সুপারইউজার বিভিন্ন সংস্থায় অ্যাক্সেস করে। সংস্থার মধ্যে বিচ্ছিন্নতা SQL-এর `WHERE`-এর ওপর নির্ভর করে না।

স্ট্যাটিক ডিকশনারি কম্পাইলেশন সময়ে তৈরি হয়: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` ইত্যাদি; কোয়েরির সময় হিপ মেমরি বরাদ্দ হয় না।

## ডিরেক্টরি কভারেজ

- কোর ডিরেক্টরিতে PG 17/18/19-এর কলাম-বিবর্তন অন্তর্ভুক্ত: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` (টেবিলের রো-সিকিউরিটি সুইচ প্রতিফলিত করে), `pg_attribute.attgenerated`, সেই সঙ্গে অন্তর্নিহিত `tableoid` ও `xmin`।
- সিকুয়েন্স, কনস্ট্রেইন্ট, ডিফল্ট, পলিসি ও ট্রিগারের OID একই স্ন্যাপশট-স্তরের অ্যালোকেশন টেবিল থেকে নির্দিষ্ট ক্রমে তৈরি হয়: FNV-1a সিডের সঙ্গে লিনিয়ার প্রোবিং ব্যবহার করে; প্রথমে ইতিমধ্যে সংরক্ষিত OID-গুলো রাখা হয়, ফলে একাধিক অবজেক্টের OID কখনো পুনরাবৃত্তি হয় না।
- `pg_roles`, `pg_user`, `pg_authid` এবং `pg_db_role_setting` সংস্থা-ভূমিকা ডিরেক্টরি থেকে সংশ্লেষিত: সংযোগের সীমা, বৈধতার মেয়াদ এবং অনুমতির ফ্ল্যাগগুলো ভূমিকার মেটাডেটা থেকে নেওয়া হয়; ডেটাবেস ও ভূমিকার টাইমআউটের সীমা পৃথকভাবে সেটিংসের সারিতে প্রক্ষেপিত হয়। উৎস থেকে ভূমিকার মেটাডেটা পাওয়া না গেলে সেশনের নিজস্ব ভূমিকায় ফেরত যাওয়া হয়।
- `pg_database.datconnlimit` ডেটাবেসের সংযোগ-সীমা প্রতিফলিত করে; `0` (ইনহেরিট/সীমাবদ্ধ নয়) `-1`-এ ম্যাপ করা হয়।
- মনিটরিং ভিউগুলো pgAdmin 4-এর ড্যাশবোর্ড ও অবজেক্ট ট্রি কভার করে: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` ইত্যাদি। `rolbypassrls` রোলের প্রকৃত `BYPASSRLS` অ্যাট্রিবিউট প্রতিফলিত করে; সুপারইউজারের ক্ষেত্রে এটি সত্য হিসেবে ফিরে আসে।
- সম্পূর্ণ `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` ইত্যাদি।
- `pg_trigger` ফরেন কি থেকে ইন্টারনাল ট্রিগার লাইন তৈরি করে; `pg_policy`/`pg_policies` পলিসি কমান্ড, লুজ বা রেস্ট্রিক্টেড মোড ও রোলের তালিকা প্রক্ষেপ করে; `pg_policies.schemaname` টেবিলের অন্তর্ভুক্ত স্কিমা থেকে বিশ্লেষণ করা হয়; `information_schema.triggers` ও `information_schema.sequences` টেবিল ও সিকুয়েন্স ডিরেক্টরি থেকে রিয়েল-টাইমে সংশ্লেষিত হয়।

## বিলিং ভিউ

`pg_stat_org_usage` (9001) থেকে `pg_billing_current` (9005) পর্যন্তগুলো কেবল-পড়া ভার্চুয়াল ভিউ; প্রতিটি সংস্থার জন্য এগুলো শূন্য স্টোরেজ ব্যবহার করে।

`storage_byte_sec` `u128` এবং বিলম্বিত বহন ব্যবহার করে: নিষ্ক্রিয় ডেটাবেস খালি বালতি লেখে না; পড়ার সময় বর্তমান লজিক্যাল আকারকে অতিক্রান্ত সেকেন্ডের সংখ্যা দিয়ে গুণ করা হয়। `pg_stat_org_usage` একই সংস্থার সব দৃশ্যমান ডেটাবেসকে এক সারিতে সমন্বয় করে; `pg_billing_current`-এর `storage_gb_month` এবং `storage_gib_month`ও বহনের পরের বাইট-সেকেন্ডের ওপর ভিত্তি করে গণনা করা হয়।

## সিস্টেম ফাংশন

`SysFuncEval` `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` এবং অনুমতি ও বিবরণ-সংক্রান্ত ফাংশনগুলো মূল্যায়ন করে। ট্রিগার, রুল এবং পার্টিশন ডেসক্রিপ্টর `MetaSource`-এর বিকল্প পদ্ধতির মাধ্যমে OID অনুসারে অনুসন্ধান করা হয়; ইনডেক্স ও বাধা অনুসন্ধান সেশনের দৃশ্যমান পরিসরকেও অন্তর্ভুক্ত করে (সংস্থা-অ্যাডমিন ও ক্লাস্টার সুপারইউজার বিভিন্ন ডেটাবেসে অ্যাক্সেস পারে), আর তথ্য না থাকলে "পাওয়া যায়নি" ত্রুটি ফেরত দেওয়া হয়। `pg_get_viewdef` একই সঙ্গে ভিউ-এর OID-ও গ্রহণ করে; `pg_database_size` বর্তমানে দৃশ্যমান ডেটাবেসে অনুসন্ধান করে এবং ইনডেক্সের বাইটও হিসাবে অন্তর্ভুক্ত করে। `set_config`-এর পরিবর্তন একই সেশনের ভেতরে দৃশ্যমান থাকে।
