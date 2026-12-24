# anydb_sysview

PostgreSQL 19-ৰ ভাৰ্চুৱেল ছিষ্টেম ডাইৰেক্টৰি: `pg_catalog` আৰু `information_schema` ৰিয়েল-টাইমত সংশ্লেষণ কৰে; ডিস্কত লিখা নহয়, প্ৰতিলিপি কৰা নহয়, আৰু ছিঙ্ক্ৰনাইজেচনৰ অপেক্ষা নকৰে।

এইয়ে বহু-সংস্থাৰ পৰিপ্ৰেক্ষাপটত ছিষ্টেম টেবুলৰ প্ৰসাৰৰ সমস্যা সমাধান কৰে: দশ লাখ টেবুল থাকিলেও দশ লাখ শাৰীৰ ভৌতিক কেটেলগ সৃষ্টি নহয়, ক্লায়েণ্টে দেখা অবজেক্টসমূহ সদায় বৰ্তমান কেটেলগৰ সৈতে সামঞ্জস্যপূৰ্ণ থাকে।

## স্কেন

`VirtualSysTableScan`-এ ব্লকভিত্তিক স্ট্ৰীমৰ জৰিয়তে শাৰীসমূহ আউটপুট কৰে। এনুমেৰেচনৰ সময়ত মেমৰি স্থিৰ থাকে; `oid = X`, `attrelid = X` বা `(relnamespace, relname)` প্ৰেডিকেটসমূহ `SYS_META_OID`-ৰ এটা পইণ্ট লুকআপ হিচাপে পাৰ্স কৰা হয়, সম্পূৰ্ণ নেমস্পেচ স্কেন কৰা নহয়।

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

`SessionAuth`-ৰ `RoleScope`-এ ভৌতিক দৃশ্যমান পৰিসৰ নিৰ্ধাৰণ কৰে: ডেটাবেছ-স্তৰৰ ৰোলে কেৱল বৰ্তমান ডেটাবেছ পঢ়ে, সংস্থা-প্ৰশাসকে সমগ্ৰ সংস্থা পঢ়ে, ক্লাষ্টাৰৰ ছুপাৰইউজাৰে সংস্থাৰ বাহিৰলৈও পঢ়ে। সংস্থা-সীমাৰ বিচ্ছেদ SQL-ৰ `WHERE`-ৰ ওপৰত নিৰ্ভৰ নকৰে।

ষ্টেটিক ডিকচনাৰি কম্পাইল সময়তে সৃষ্টি হয়: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` আদি; কুৱেৰীয়ে হিপ মেমৰি বণ্টন নকৰে।

## ডাইৰেক্টৰি আৱৰণ

- মূল ডাইৰেক্টৰিয়ে PG 17/18/19-ৰ কলাম উন্নয়নসমূহ অন্তৰ্ভুক্ত কৰে: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity`-এ টেবুলৰ ৰ’-সিকিউৰিটি সুইচ প্ৰতিফলিত কৰে, `pg_attribute.attgenerated`, লগতে ইম্প্লিচিট `tableoid` আৰু `xmin`।
- ছিকুৱেন্স, কনস্ট্ৰেইন্ট, ডিফল্ট, পলিচি আৰু ট্ৰিগাৰৰ OID একেটা ছ্নেপশট-স্তৰৰ বণ্টন টেবুলৰ পৰা নিৰ্দিষ্ট ক্ৰমে সৃষ্টি হয়: FNV-1a ছিডৰ সৈতে লিনিয়াৰ প্ৰ’বিং; প্ৰথমে পূৰ্বে সঞ্চিত OIDসমূহ সংৰক্ষণ কৰা হয়, ফলত একাধিক অবজেক্টৰ OID কেতিয়াও পুনৰাবৃত্তি নহয়।
- `pg_roles`, `pg_user`, `pg_authid` আৰু `pg_db_role_setting` সংস্থা-ৰোলৰ কেটেলগৰ পৰা সংশ্লেষিত হয়: সংযোগৰ সৰ্বোচ্চ সীমা, বৈধতাৰ সময় আৰু অনুমতি-ফ্লেগসমূহ ৰোলৰ মেটাডেটাৰ পৰা লোৱা হয়; ডেটাবেছ আৰু ৰোলৰ টাইমআউটৰ সৰ্বোচ্চ সীমা ক্ৰমে ছেটিংছৰ শাৰী হিচাপে প্ৰক্ষেপিত হয়; উৎসে ৰোলৰ মেটাডেটা প্ৰদান নকৰিলে সেশনৰ নিজৰ ৰোললৈ ফিৰিয়াই যোৱা হয়।
- `pg_database.datconnlimit`-এ ডেটাবেছৰ সংযোগৰ সীমা প্ৰতিফলিত কৰে; `0` (ইনহেৰিট/অসীম) `-1`-লৈ মেপ কৰা হয়।
- মনিটৰিং ভিউসমূহে pgAdmin 4-ৰ ডেছব’ৰ্ড আৰু অবজেক্ট ট্ৰী আৱৰণ কৰে: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` আদি। `rolbypassrls`-এ ৰোলৰ প্ৰকৃত `BYPASSRLS` গুণধৰ্ম প্ৰতিফলিত কৰে; ছুপাৰইউজাৰৰ ক্ষেত্ৰত ই সত্য হিচাপে ৰিছেট হয়।
- `information_schema`-ৰ সম্পূৰ্ণ সেট: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` আদি।
- `pg_trigger`-এ ফ’ৰেইন কীৰ পৰা আভ্যন্তৰীণ ট্ৰিগাৰ শাৰী সৃষ্টি কৰে; `pg_policy`/`pg_policies`-এ পলিচি কমাণ্ড, লুন বা ৰিষ্ট্ৰিক্ট মোড আৰু ৰোলৰ তালিকা প্ৰজেক্ট কৰে; `pg_policies.schemaname` টেবুলৰ পেৰেণ্ট স্কীমাৰ পৰা পাৰ্স কৰা হয়। `information_schema.triggers` আৰু `information_schema.sequences` টেবুল আৰু ছিকুৱেন্স ডাইৰেক্টৰিৰ পৰা ৰিয়েল-টাইমত সংশ্লেষিত হয়।

## বিলিং ভিউ

`pg_stat_org_usage` (9001)ৰ পৰা `pg_billing_current` (9005)লৈকে কেৱল-পঢ়া ভাৰ্টুৱেল ভিউ, প্ৰতিটো সংস্থাৰ বাবে শূন্য ষ্ট'ৰেজ।

`storage_byte_sec`-এ `u128` আৰু বিলম্বিত ক্যৰিফৰৱাৰ্ড ব্যৱহাৰ কৰে: নিষ্ক্ৰিয় ডেটাবেছে খালী বকেট লিখা নাই; পঢ়াৰ সময়ত বৰ্তমান লজিকেল আকাৰক অতিবাহিত সেকেণ্ডৰ সংখ্যাৰে গুণ কৰা হয়। `pg_stat_org_usage`-এ একে সংস্থাৰ সকলো দৃশ্যমান ডেটাবেছক একেটা শাৰীত একত্ৰিত কৰে; `pg_billing_current`-ৰ `storage_gb_month` আৰু `storage_gib_month`-ও ক্যৰিফৰৱাৰ্ডৰ পিছৰ বাইট-ছেকেণ্ডৰ ভিত্তিত গণনা কৰা হয়।

## ছিষ্টেম ফাংচন

`SysFuncEval`-এ `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, অনুমতি আৰু বিৱৰণ ফাংচন আদি মূল্যায়ন কৰে। ট্ৰিগাৰ, ৰুল আৰু পাৰ্টিচন ডিচক্ৰিপ্টৰ `MetaSource`-ৰ বৈকল্পিক পদ্ধতিৰ জৰিয়তে OID অনুসৰি অনুসন্ধান কৰা হয়; ইণ্ডেক্স আৰু কনষ্ট্ৰেইণ্টৰ অনুসন্ধানে সেশনৰ দৃশ্যমান পৰিসৰক আৱৰি ধৰে (সংস্থা-প্ৰশাসক আৰু ক্লাষ্টাৰৰ ছুপাৰইউজাৰে ডেটাবেছৰ বাহিৰলৈও অনুসন্ধান কৰিব পাৰে); উপলব্ধ নহ'লে নাপোৱা-গ'ল ত্ৰুটি ঘূৰাই দিয়া হয়। `pg_get_viewdef`-এ ভিউৰ OID-ও গ্ৰহণ কৰে; `pg_database_size`-এ বৰ্তমানৰ দৃশ্যমান ডেটাবেছত অনুসন্ধান কৰে আৰু ইণ্ডেক্সৰ বাইটসমূহো অন্তৰ্ভুক্ত কৰে। `set_config`-ৰ পৰিৱৰ্তনসমূহ একে সেশনৰ ভিতৰত দৃশ্যমান।
