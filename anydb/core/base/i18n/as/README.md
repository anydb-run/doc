# anydb_base

anydb-ৰ সকলো স্তৰত উমৈহতীয়াভাৱে ব্যৱহৃত মৌলিক টাইপসমূহ: org আৰু object identifier, privilege bit, key range, version stamp, PostgreSQL numeric, zero-copy `Datum`, columnar micro-batch, আৰু একীকৃত ত্ৰুটি।

ই কেৱল `anydb_int`-ৰ ওপৰত নিৰ্ভৰ কৰে আৰু কোনো I/O সম্পন্ন নকৰে। ওপৰৰ স্তৰসমূহে ইয়াক org isolation, keyspace সীমা, wire type আৰু failure semantics বৰ্ণনা কৰিবলৈ ব্যৱহাৰ কৰে।

`OwnedDatum`, `SqlDecimal` আৰু timestamp টাইপসমূহ SQL engine, `core/tuple` row encoding আৰু `kv/tikv` decode path-এ একেলগে ব্যৱহাৰ কৰে। সেয়েহে উচ্চ-নিৰ্ভুলতাৰ decimal আৰু time-সম্পৰ্কীয় নিৰ্ভৰতাসমূহ crate-স্তৰত উমৈহতীয়া হৈ থাকে আৰু প্ৰতিটো SQL dialect-ৰ বাবে পৃথক feature-ত বিভক্ত কৰা নহয়।

## ব্যৱহাৰ

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0, system catalog-ৰ বাবে সংৰক্ষিত; ব্যৱসায়িক orgসমূহ শূন্যৰ বাহিৰৰ হ'ব লাগিব।
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // অৰ্ধ-খোলা ব্যৱধান [prefix, strinc(prefix)); সম্পূৰ্ণ 0xFF প্ৰিফিক্সে keyspace-ৰ শেষলৈকে বিস্তৃত হয়।
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric-এ NaN আৰু ধনাত্মক/ঋণাত্মক infinity সমৰ্থন কৰে।
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Columnar micro-batch-এ fixed-width columnসমূহ সঞ্চয় কৰে আৰু null-সমূহ নথিভুক্ত কৰিবলৈ পৃথক bitmap ব্যৱহাৰ কৰে।
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## ইণ্টাৰফেচ

### পৰিচয় আৰু সুবিধা

- `OrgId`: এটা `u64` org identifier; `SYS` হৈছে 0 আৰু system catalog-ৰ বাবে সংৰক্ষিত। `check_user`-এ system org-ক প্ৰত্যাখ্যান কৰে।
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: চাৰি-স্তৰীয় namespace আৰু catalog object identifierসমূহ (`ScopeId`-এ Mode A-ৰ shared template-সমূহৰ বাবে অগ্ৰগামী isolation প্ৰদান কৰে; `ColId`-এ Fory Tag ID হিচাপেও কাম কৰে)।
- `RoleScope`: এটা role-ৰ প্ৰশাসনিক কাৰ্যক্ষেত্ৰ — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`। ই সমগ্ৰ repository-ত একক সংজ্ঞা; metadata encoding আৰু decoding-ৰ বাবে `to_u8` / `from_u8` প্ৰদান কৰা হৈছে।
- `StorageEpoch`: storage generation। `advance`-ক O(1) truncation আৰু stale taskসমূহক পৃথক কৰিবলৈ ব্যৱহাৰ কৰা হয়।
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` আৰু `MAINTAIN`-ৰ privilege bitসমূহ; bitwise operation আৰু `ALL` সংযোগৰ সমৰ্থনসহ।

### Storage layering

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; হট পাথৰৰ ডিফল্ট হৈছে `Hot`।
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`।
- `TierPolicy`: `Copy`-ৰ বাবে লেয়াৰিং আৰু ৰাইট পলিচি; `HOT_ONLY` হৈছে শূন্য-ওভাৰহেড ডিফল্ট; `is_hot_only` আৰু `allows_write` হৈছে `const fn`; `Cold` বা `ReadOnly`—দুয়োটাই ৰাইট প্ৰত্যাখ্যান কৰে।

### কী ৰেঞ্জসমূহ

- `KeyBound`: তিনিটা এণ্ডপইণ্ট প্ৰকাৰ — `Unbounded`, `Included`, `Excluded`।
- `KeyRange`: অৰ্ধ-খোলা অন্তৰাল `[begin, end)`; ই `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty`, আৰু `fingerprint` প্ৰদান কৰে।
- `strinc`: কোনো প্ৰিফিক্সৰ তৎক্ষণাৎ পৰৱৰ্তী; খালী প্ৰিফিক্স বা সকলো `0xFF` হোৱা প্ৰিফিক্সৰ বাবে `None` ঘূৰাই দিয়ে।

### সংস্কৰণ আৰু কীস্পেচ

- `Tso`: TiKV PD-এ বণ্টন কৰা ৬৪-বিটৰ মনোটোনিক টাইমষ্টেম্প অৰেকল (৪৬টা উচ্চ-ক্ৰমৰ ফিজিকেল-মিলিছেকেণ্ড বিট + ১৮টা নিম্ন-ক্ৰমৰ লজিকেল-কাউণ্টাৰ বিট); ই `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` প্ৰদান কৰে।
- `KeyspaceId`: TiKV API v2-ৰ বাবে ২৪-বিটৰ ক্লাষ্টাৰ কীস্পেচ ID বৈধতা পৰীক্ষা কৰে (উচ্চতম সীমা `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix`-এ ৪ বাইট `[b'x', b2, b1, b0]` আউটপুট কৰে; `api_v2_upper_bound`-এ একচ্যুছিভ উচ্চতম সীমা দিয়ে আৰু TiKV-ৰ অ-খালী `end_key` নিয়মৰ সৈতে মিল কৰিবলৈ শেষ কীস্পেচৰ বাবে `[b'y']` ঘূৰাই দিয়ে।
- `KeyPrefix`: ইনলাইন ষ্টেকত থকা ফিজিকেল কী প্ৰিফিক্স (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); ই `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range`, আৰু `range` প্ৰদান কৰে।
- `RootScope`: TiKV ক্লাষ্টাৰ-স্তৰৰ ৰুট আইছ'লেচন স্কোপ; ইয়াত `Default` (`"anydb"`), `Named` (`named`-ৰ জৰিয়তে নিৰ্মিত; অ-খালী আৰু `'/'`-ৰহিত বুলি বৈধতা পৰীক্ষা কৰা), আৰু `Id(KeyspaceId)` অন্তৰ্ভুক্ত।

### সংখ্যাত্মক আৰু টাইপসমূহ

- `PgNumeric`: সসীম দশমিকৰ লগতে `NaN`, `Infinity`, `-Infinity`; ক্ৰম নিৰ্ণয় PostgreSQL-ৰ অনুসৰি হয়; ই পাৰ্চিং, ফৰ্মেটিং, আৰু শূন্যৰ পৰা আঁতৰি ৰাউণ্ডিং সমৰ্থন কৰে।
- `SqlType`: PostgreSQL 19-ৰ বিল্ট-ইন টাইপসমূহ, আনচাইন্ড আৰু উইড সম্প্ৰসাৰিত টাইপসমূহ (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), লগতে MariaDB আৰু Oracle-ৰ `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` দুয়োদিশীয়, আৰু সম্প্ৰসাৰিত টাইপসমূহে ফৰৱাৰ্ড/ৰিভাৰ্ছ এৰে-OID মেপিংও বহন কৰে।
- `OidMap`: PostgreSQL-ৰ মূল OID আৰু স্থিৰ সম্প্ৰসাৰিত পৰিসৰ `EXT_BASE`।

### ডাটা মডেল

- `Datum<'a>`: জিৰা-কপী ডিকোডিংৰ বাবে টেক্সট, বাইট স্ট্ৰিং, আৰু সংখ্যিক মান বিলোম কৰে; ইয়াত `Date` (Unix epoch-ৰ পৰা দিন), `Time` / `TimeTz` (মাইক্ৰ'ছেকেণ্ড), `Interval`, `Vector`, `Oid`, আৰু `Jsonb`-ও অন্তৰ্ভুক্ত।
- `OwnedDatum`: টেক্সট, বাইট স্ট্ৰিং, আৰু ভেক্টৰ সঞ্চালন কৰে, আৰু `Datum` হিচাপে পুনৰ বিলোম কৰিব পৰা যায়।
- `PgInterval`: মাহ, দিন আৰু মাইক্ৰ'ছেকেণ্ডত PostgreSQL-ৰ `interval`-ৰ তিনি-উপাদানবিশিষ্ট উপস্থাপন; ইয়াত মাহ আৰু দিন স্থিৰ সময়াৱধিৰ পৰিৱৰ্তে কেলেণ্ডাৰভিত্তিক ৰাশি।
- `RowSlice<'a>`: `SmallVec`-ৰ ভিতৰত ১৬টা মান অন্তৰ্নিহিতভাৱে সংৰক্ষণ কৰা এটা ৰ'।
- `BatchChunk`: স্থিৰ-প্ৰস্থৰ কলাম বাফাৰ, নাল বিটমেপ আৰু সক্ৰিয় ৰ' নিৰ্বাচনৰ বাবে `SelVec`; `SelVec`-এ সকলো নিৰ্বাচন আৰু বিটমাস্ক দুয়োটা সমৰ্থন কৰে।

### সময়সীমা

- `TimeoutKind`: পাঁচটা সময়সীমা শ্ৰেণী—কাৰ্যবাক্য, লেনদেন, লেনদেনত নিষ্ক্ৰিয়, লক অপেক্ষা আৰু ছেছন নিষ্ক্ৰিয়। `sqlstate` আৰু `message`-এ PostgreSQL 19-ৰ SQLSTATE আৰু মূল বাৰ্তাৰ পাঠৰ সৈতে মিল ৰাখে; `is_fatal`-এ `ERROR` আৰু `FATAL`-ৰ মাজত পাৰ্থক্য কৰে।
- `TimeoutCeiling`: সংস্থা, ডেটাবেছ বা ৰ'ল স্তৰত আৰোপ কৰা কঠোৰ সৰ্বোচ্চ সীমা। `strict_multi_org`-এ বহু-সংস্থা বিচ্ছেদনৰ বাবে ডিফল্ট প্ৰদান কৰে; `0`-ৰ অৰ্থ সেই স্তৰত কোনো সীমা নাই। `validate_child`-এ মূল স্তৰতকৈ ঢিলা শিশু-স্তৰৰ বিন্যাস প্ৰত্যাখ্যান কৰে; `validate_explicit_set`-এ পৰিসৰবাহিৰৰ মান আৰু মূল স্তৰটো শূন্য নহ'লে স্পষ্টভাৱে দিয়া `0`—দুয়োটাই প্ৰত্যাখ্যান কৰে (ইয়াৰ পৰিৱৰ্তে `RESET` ব্যৱহাৰ কৰি উত্তৰাধিকাৰ লাভ কৰিব পাৰি); `clamp_to`-এ চলা সময়তে বিদ্যমান বিন্যাসসমূহ মূল স্তৰৰ সৰ্বোচ্চ সীমাৰ অনুৰূপ কঠোৰ কৰে।
- `TimeoutCfg`: ছেছনে অনুৰোধ কৰা সময়সীমাৰ মান; `0`-ৰ অৰ্থ অনুৰোধ কৰা হোৱা নাই আৰু ই কোনো অশূন্য সৰ্বোচ্চ সীমা অতিক্ৰম কৰিব নোৱাৰে।
- `EffectiveTimeout`: `resolve`-এ ছেছন অনুৰোধ, সংস্থা, ডেটাবেছ আৰু ৰ'ল—এই চাৰি স্তৰৰ মাজৰ সৰ্বনিম্ন অশূন্য মান বাছি লয়; `lock_ttl_cap_ms` কেৱল শেষৰ তিনিটা স্তৰৰ দ্বাৰা নিৰ্ধাৰিত হয় আৰু ইয়াত প্ৰক্ৰিয়া-স্তৰৰ কোনো সাৰ্বজনীন সৰ্বোচ্চ সীমা নাথাকে।
- `resolve_conn_limit`: সংস্থা, ডেটাবেছ আৰু ৰ'ল স্তৰসমূহৰ মাজৰ সৰ্বনিম্ন কাৰ্যকৰী সংযোগ সীমা বাছি লয়; `0` বা ঋণাত্মক মানৰ অৰ্থ সেই স্তৰত কোনো সীমা নাই বা উত্তৰাধিকাৰ লোৱা হয়। তিনিওটা স্তৰৰ কোনোটোৱেই সীমা নিৰ্ধাৰণ নকৰিলে ই `0` ঘূৰাই দিয়ে।
- `TimeoutBudget`: কাৰ্যবাক্য, লেনদেন আৰু লকৰ বাবে `Instant` সময়সীমাৰ তিনিটা সমষ্টি; ইয়াত `effective_deadline`, `remaining_ms`, `remaining_dur` আৰু `expired_kind` উপলব্ধ। সমান হ'লে লক সময়সীমাৰ অগ্ৰাধিকাৰ থাকে; লেনদেন সময়সীমা প্ৰথমে প্ৰকাশ কৰা হয় কিয়নো সেইবোৰ `FATAL`।

### ত্ৰুটি আৰু সহায়ক সঁজুলি

- `Error`: শ্ৰেণীবদ্ধ ত্ৰুটি। `sqlstate`-এ PostgreSQL SQLSTATE-ৰ সৈতে মিল ৰাখে, `is_retryable`-এ পুনৰ চেষ্টা কৰিব পৰা সংঘাতসমূহ চিহ্নিত কৰে আৰু `to_pg_diag`-এ ইয়াক নেটৱৰ্ক-প্ৰেৰণযোগ্য ডায়েগনষ্টিকলৈ ৰূপান্তৰ কৰে।
- `PgDiag`: PostgreSQL v3-ৰ `ErrorResponse`-ৰ `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ক্ষেত্ৰসমূহৰ সৈতে মিল ৰাখে; ই `with_detail`, `with_hint`, `with_position`, `with_object` আৰু সাধাৰণ ত্ৰুটিৰ ক্ষেত্ৰসমূহৰ বাবে নিৰ্মাতা প্ৰদান কৰে।
- `pg_err`: `tool/pgErrSync.js` দ্বাৰা PostgreSQL 19ৰ পৰা সৃষ্টি কৰা 269টি SQLSTATE ধ্ৰুৱক আৰু 3,603টি ত্ৰুটি-বাৰ্তাৰ টেমপ্লেট; `lookup_errmsg_sqlstate`-এ আক্ষৰিক অংশসমূহৰ জৰিয়তে বাৰ্তাসমূহ মিলাই SQLSTATE ঘূৰাই দিয়ে।
- `Result<T>`: এনে এটা ফলাফলৰ প্ৰতীক, যিয়ে সদায় `Error` ব্যৱহাৰ কৰে।
- `crc32`, `now_us`: ৰেকৰ্ডৰ চেকছাম আৰু মাইক্ৰ'ছেকেণ্ডৰ বিভাজন-ক্ষমতাযুক্ত স্থূল-স্তৰৰ ঘড়ী।
