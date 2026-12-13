# anydb_sysview

PostgreSQL 19-ৰ ভাৰ্চুৱেল ছিষ্টেম ডাইৰেক্টৰি: `pg_catalog` আৰু `information_schema` ৰিয়েল-টাইমত সংশ্লেষণ কৰে; ডিস্কত লিখা নহয়, প্ৰতিলিপি কৰা নহয়, আৰু ছিঙ্ক্ৰনাইজেচনৰ অপেক্ষা নকৰে।

ই বহু-টেনেণ্ট পৰিস্থিতিত ছিষ্টেম টেবুলৰ ফুলনিৰ সমস্যা সমাধান কৰে: দশ লাখ টেবুল থাকিলেও দশ লাখ শাৰীৰ ফিজিকেল ডাইৰেক্টৰি সৃষ্টি নহয়; ক্লায়েণ্টে দেখা অবজেক্টসমূহ সদায় বৰ্তমানৰ ডাইৰেক্টৰিৰ সৈতে সামঞ্জস্যপূৰ্ণ থাকে।

## স্কেন

`VirtualSysTableScan`-এ ব্লকভিত্তিক স্ট্ৰীমৰ জৰিয়তে শাৰীসমূহ আউটপুট কৰে। এনুমেৰেচনৰ সময়ত মেমৰি স্থিৰ থাকে; `oid = X`, `attrelid = X` বা `(relnamespace, relname)` প্ৰেডিকেটসমূহ `SYS_META_OID`-ৰ এটা পইণ্ট লুকআপ হিচাপে পাৰ্স কৰা হয়, সম্পূৰ্ণ নেমস্পেচ স্কেন কৰা নহয়।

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

`SessionAuth`-ৰ `RoleScope`-এ ফিজিকেলভাৱে দৃশ্যমান পৰিসৰ নিৰ্ধাৰণ কৰে: ডেটাবেছ-স্তৰৰ ৰোলে কেৱল বৰ্তমানৰ ডেটাবেছ পঢ়ে, টেনেণ্ট এডমিনে সমগ্ৰ টেনেণ্ট পঢ়ে, আৰু ক্লাষ্টাৰ ছুপাৰইউজাৰে টেনেণ্টৰ সীমা পাৰ হৈ প্ৰৱেশ কৰে। টেনেণ্ট-সীমাৰ বেইজলেইন নিৰ্ভৰ কৰা নাই SQL-ৰ `WHERE`-ৰ ওপৰত।

ষ্টেটিক ডিকচনাৰি কম্পাইল সময়তে সৃষ্টি হয়: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` আদি; কুৱেৰীয়ে হিপ মেমৰি বণ্টন নকৰে।

## ডাইৰেক্টৰি আৱৰণ

- মূল ডাইৰেক্টৰিয়ে PG 17/18/19-ৰ কলাম উন্নয়নসমূহ অন্তৰ্ভুক্ত কৰে: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity`-এ টেবুলৰ ৰ’-সিকিউৰিটি সুইচ প্ৰতিফলিত কৰে, `pg_attribute.attgenerated`, লগতে ইম্প্লিচিট `tableoid` আৰু `xmin`।
- ছিকুৱেন্স, কনস্ট্ৰেইন্ট, ডিফল্ট, পলিচি আৰু ট্ৰিগাৰৰ OID একেটা ছ্নেপশট-স্তৰৰ বণ্টন টেবুলৰ পৰা নিৰ্দিষ্ট ক্ৰমে সৃষ্টি হয়: FNV-1a ছিডৰ সৈতে লিনিয়াৰ প্ৰ’বিং; প্ৰথমে পূৰ্বে সঞ্চিত OIDসমূহ সংৰক্ষণ কৰা হয়, ফলত একাধিক অবজেক্টৰ OID কেতিয়াও পুনৰাবৃত্তি নহয়।
- `pg_roles`, `pg_user`, `pg_authid` আৰু `pg_db_role_setting` টেনেণ্ট ৰোল ডাইৰেক্টৰিৰ পৰা সংশ্লেষিত হয়: সংযোগৰ সীমা, বৈধতাৰ সময়সীমা আৰু অনুমতি ফ্লেগসমূহ ৰোল মেটাডেটাৰ পৰা লোৱা হয়; ডেটাবেছ আৰু ৰোলৰ টাইমআউট সীমা ক্ৰমে ছেটিং শাৰী হিচাপে প্ৰজেক্ট কৰা হয়। উৎসে ৰোল মেটাডেটা প্ৰদান নকৰিলে সেশনৰ নিজৰ ৰোললৈ ৰিছেট কৰা হয়।
- `pg_database.datconnlimit`-এ ডেটাবেছৰ সংযোগৰ সীমা প্ৰতিফলিত কৰে; `0` (ইনহেৰিট/অসীম) `-1`-লৈ মেপ কৰা হয়।
- মনিটৰিং ভিউসমূহে pgAdmin 4-ৰ ডেছব’ৰ্ড আৰু অবজেক্ট ট্ৰী আৱৰণ কৰে: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` আদি। `rolbypassrls`-এ ৰোলৰ প্ৰকৃত `BYPASSRLS` গুণধৰ্ম প্ৰতিফলিত কৰে; ছুপাৰইউজাৰৰ ক্ষেত্ৰত ই সত্য হিচাপে ৰিছেট হয়।
- `information_schema`-ৰ সম্পূৰ্ণ সেট: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` আদি।
- `pg_trigger`-এ ফ’ৰেইন কীৰ পৰা আভ্যন্তৰীণ ট্ৰিগাৰ শাৰী সৃষ্টি কৰে; `pg_policy`/`pg_policies`-এ পলিচি কমাণ্ড, লুন বা ৰিষ্ট্ৰিক্ট মোড আৰু ৰোলৰ তালিকা প্ৰজেক্ট কৰে; `pg_policies.schemaname` টেবুলৰ পেৰেণ্ট স্কীমাৰ পৰা পাৰ্স কৰা হয়। `information_schema.triggers` আৰু `information_schema.sequences` টেবুল আৰু ছিকুৱেন্স ডাইৰেক্টৰিৰ পৰা ৰিয়েল-টাইমত সংশ্লেষিত হয়।

## বিলিং ভিউ

`pg_stat_tenant_usage` (9001)ৰ পৰা `pg_billing_current` (9005)লৈকে কেৱল-পঢ়া ভাৰ্চুৱেল ভিউ; প্ৰতিটো টেনেণ্টৰ বাবে শূন্য ষ্ট’ৰেজ।

`storage_byte_sec`-এ `u128` আৰু বিলম্বিত কনভাৰ্ট ব্যৱহাৰ কৰে: নিষ্ক্ৰিয় ডেটাবেছে খালী বাকেট নলিখে; পঢ়াৰ সময়ত বৰ্তমানৰ লজিকেল আকাৰক অতিবাহিত সেকেণ্ডৰ সৈতে গুণ কৰা হয়। `pg_stat_tenant_usage`-এ একে টেনেণ্টৰ সকলো দৃশ্যমান ডেটাবেছক এটা শাৰীত একত্ৰিত কৰে; `pg_billing_current`-ৰ `storage_gb_month` আৰু `storage_gib_month`-ও কনভাৰ্ট কৰা বাইট-ছেকেণ্ডৰ ভিত্তিত গণনা কৰা হয়।

## ছিষ্টেম ফাংচন

`SysFuncEval`-এ `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()` আৰু অনুমতি তথা বিৱৰণী ফাংচনসমূহ ইভেলুৱেট কৰে। ট্ৰিগাৰ, ৰুল আৰু পাৰ্টিচন ডিছক্ৰিপ্টৰসমূহ `MetaSource`-ৰ অপচনেল মেথডৰ জৰিয়তে OID অনুসৰি কুৱেৰী কৰা হয়; ইণ্ডেক্স আৰু কনস্ট্ৰেইন্টৰ সন্ধানে সেশনৰ দৃশ্যমান পৰিসৰ আৱৰণ কৰে (টেনেণ্ট এডমিন আৰু ক্লাষ্টাৰ ছুপাৰইউজাৰে ডেটাবেছ-সীমা পাৰ হৈ সন্ধান কৰিব পাৰে); অনুপস্থিত হ’লে "নাপোৱা" ত্ৰুটি ঘূৰাই দিয়া হয়। `pg_get_viewdef`-এ একে সময়তে ভিউৰ OID-ও গ্ৰহণ কৰে; `pg_database_size`-এ বৰ্তমানৰ দৃশ্যমান ডেটাবেছত সন্ধান কৰে আৰু ইণ্ডেক্সৰ বাইটো অন্তৰ্ভুক্ত কৰে। `set_config`-ৰ পৰিৱৰ্তন একে সেশনৰ ভিতৰত দৃশ্যমান হয়।
