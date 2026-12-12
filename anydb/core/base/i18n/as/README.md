# anydb_base

anydb ৰ প্ৰতিটো স্তৰত সাধাৰণভাৱে ব্যৱহাৰ কৰা মৌলিক প্ৰকাৰ: টেনাণ্ট আৰু অবজেক্ট চিন, স্বীকৃতি বিট, চাবি পৰিসৰ, সংস্কৰণ চিহ্ন, PostgreSQL সংখ্যা, জেৰ'ক'পাই `Datum`, স্তম্ভ-ভিত্তিক মাইক্ৰ'ব্যাচ আৰু একৰূপ বিকাৰ।

ই কেৱল `anydb_int` ৰ ওপৰত নির্ভৰশীল, কোনো IO নকৰে। ওপৰৰ স্তৰসমূহে ইয়াৰে টেনাণ্ট পৃথকীকৰণ, চাবি-অৱস্থান সীমা, ওয়ায়াৰ প্ৰকাৰ আৰু বিফলতাৰ অৰ্থ বৰ্ণনা কৰে।

`OwnedDatum`, `SqlDecimal` আৰু টাইমষ্টাম্প প্ৰকাৰসমূহ একেলগে SQL ইঞ্জিন, `core/tuple` শাৰী এনক'ডিং আৰু `kv/tikv` ডিক'ডিং পথত ব্যৱহাৰ হয়, সেয়ে উচ্চ-সূক্ষ্মতা দশমিক আৰু সময়-নির্ভৰশীলতা ক্ৰেট-স্তৰৰ সাধাৰণভাৱে ৰখা হয়, SQL ভাষা অনুসৰি বৈশিষ্ট্য ভাগ নকৰা হয়।

## ব্যৱহাৰ

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // 0 নং টেনাণ্ট প্ৰণালী ক্যাটেল'গৰ বাবে সংৰক্ষিত, ব্যৱসায়িক টেনাণ্ট শূন্যৰ বাহিৰতে হ'ব লাগিব।
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // আধা-খোলা ব্যাৱাহাৰ [prefix, strinc(prefix)); সকলো 0xFF প্ৰিফিক্স চাবি-অৱস্থানৰ অন্তলৈকে বিস্তাৰিত।
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric NaN আৰু ধনাত্মক/ঋণাত্মক অনিৰ্বচনীয় সহায় কৰে।
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // স্তম্ভ-ভিত্তিক মাইক্ৰ'ব্যাচ স্থিৰ-প্ৰস্থ স্তম্ভ সংৰক্ষণ কৰে আৰু স্বতন্ত্ৰ বিটম্যাপৰে শূন্য মানৰ চিহ্ন ৰখা হয়।
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## ইণ্টাফেচ

### চিন আৰু স্বীকৃতি

- `TenantId`: `u64` টেনাণ্ট চিন, `SYS` 0 আৰু প্ৰণালী ক্যাটেল'গৰ বাবে সংৰক্ষিত; `check_user` প্ৰণালী টেনাণ্ট প্ৰত্যাখ্যা কৰে।
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: চাৰি-স্তৰীয় নামস্পেচ আৰু ক্যাটেল'গ অবজেক্ট চিন (`ScopeId` Mode A সাধাৰণ টেমপ্লেট আগভাগ পৃথকীকৰণত, `ColId` একেবাৰে Fory Tag ID হিচাপে)।
- `RoleScope`: ভূমিকা প্ৰশাসনিক প্ৰাঙ্গণ, `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`, গোটেই ৰিপ'জ'ত একমাত্ৰ সংজ্ঞা, `to_u8` / `from_u8` মেটাডাটা এনক'ড-ডিক'ডৰ বাবে।
- `StorageEpoch`: সঁজুলি পৰিপাৱ, `advance` O(1) ট্ৰাংকেচন আৰু পৰৱৰ্তী কাম পৃথকীকৰণত ব্যৱহাৰ।
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` স্বীকৃতি বিট, বিট অপাৰেশন আৰু `ALL` সংযোজন সহায়।

### সঁজুলি স্তৰীকৰণ

- `StorageTier`: `Hot`, `Hybrid`, `Cold`, গৰম পথৰ স্বতঃস্ফূৰ্ত `Hot`।
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`।
- `TierPolicy`: `Copy` স্তৰীকৰণ আৰু লিখ পলيسى, `HOT_ONLY` জেৰ'খৰচা স্বতঃস্ফূৰ্ত মান, `is_hot_only` আৰু `allows_write` `const fn`; `Cold` বা `ReadOnly` দুয়োটাই লিখক্ৰিয়া নাকচ কৰে।

### চাবি পৰিসৰ

- `KeyBound`: `Unbounded`, `Included`, `Excluded` তিনিধৰণৰ সমাপ্তি।
- `KeyRange`: আধা-খোলা ব্যাৱাহাৰ `[begin, end)`, `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` আৰু `fingerprint` প্ৰদান কৰে।
- `strinc`: প্ৰিফিক্সৰ পৰৱৰ্তী মান; খালী প্ৰিফিক্স বা সকলো `0xFF` প্ৰিফিক্স `None` প্ৰতিগত কৰে।

### সংস্কৰণ আৰু চাবি-অৱস্থান

- `Tso`: TiKV PD-এ প্ৰদান কৰা 64-বিট একমূখী টাইমষ্টাম্প অৰেকল (উচ্চ 46 বিট ভৌত মিলিছেকেণ্ড + নিম্ন 18 বিট মানিক কাউণ্টাৰ), `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` প্ৰদান কৰে।
- `KeyspaceId`: TiKV API v2 ৰ 24-বিট ক্লুচ্টাৰ চাবি-অৱস্থান ID সত্যপ্ৰমাণ কৰে (সৰ্বোচ্চ `MAX_KEYSPACE_ID = 0x00FF_FFFF`), `api_v2_prefix` 4 বাইট `[b'x', b2, b1, b0]` প্ৰতিগত কৰে; `api_v2_upper_bound` বৰ্জনমূলক ওপৰৰ সীমা প্ৰদান কৰে, অন্তিম চাবি-অৱস্থান `[b'y']` প্ৰতিগত কৰে যাতে TiKV ৰ ন-খালী `end_key` নিয়মৰ সৈতে মিলে।
- `KeyPrefix`: ইনলাইন ষ্টেক-সংৰক্ষিত ভৌত চাবি প্ৰিফিক্স (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` আৰু `range` প্ৰদান কৰে।
- `RootScope`: TiKV ক্লুচ্টাৰ-স্তৰৰ মূল পৃথকীকৰণ ড'মেইন, `Default` (`"anydb"`), `Named` (`named` সংগঠন আৰু খালী নহয় আৰু `'/'` নাই যাচাই কৰে) আৰু `Id(KeyspaceId)` সামৰি ৰাখে।

### সংখ্যা আৰু প্ৰকাৰ

- `PgNumeric`: সীমিত দশমিক প্লেছ `NaN`, `Infinity`, `-Infinity`, সজ্জা PostgreSQL অনুসৰী; বিশ্লেষণ, সাজৰাণ আৰু আধা-দূৰশূন্য rounding সহায়।
- `SqlType`: PostgreSQL 19 বহিঃস্থ প্ৰকাৰ, অ-চিহ্ন আৰু অধিক-বিট-প্ৰস্থ ব্ৰহ্মাণ্ড প্ৰকাৰ (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), তৎপৰিৱৰ্তে MariaDB আৰু Oracle ৰ `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` দ্বিমুখী মানিচিটিং, ব্ৰহ্মাণ্ড প্ৰকাৰে তালিকাক OID ৰ পূৰ্বাণু-উল্টিমানিচিটিংও প্ৰদান কৰে।
- `OidMap`: PostgreSQL নিৰ্মল OID আৰু স্থিৰ ব্ৰহ্মাণ্ড পৰিসৰ `EXT_BASE`।

### তথ্য মডেল

- `Datum<'a>`: ধাৰণ কৰা টেক্স্ট, বাইট-শ্ৰেণী আৰু সংখ্যা, জেৰ'ক'পাই ডিক'ডিং; আনতকৈ `Date` (Unix epoch দিবস), `Time` / `TimeTz` (মাইক্ৰ'ছেকেণ্ড), `Interval`, `Vector`, `Oid` আৰু `Jsonb`।
- `OwnedDatum`: স্বতন্ত্ৰ টেক্স্ট, বাইট-শ্ৰেণী আৰু ভেক্টৰ, পুনৰ `Datum` হিচাপে ধাৰণ কৰিব পাৰি।
- `PgInterval`: PostgreSQL `interval` ৰ মাহ, দিন আৰু মাইক্ৰ'ছেকেণ্ড ত্ৰি-খণ্ড প্ৰতিনিধিত্ব, মাহ আৰু দিন পঞ্জিকা পৰিমাণ, স্থিৰ কাল নহয়।
- `RowSlice<'a>`: `SmallVec`-ৰ ভিতৰত ইনলাইন কৰা ১৬টা মানৰ শাৰী।
- `BatchChunk`: স্থিৰ-প্ৰস্থৰ স্তম্ভ বাফাৰ, শূন্য-মানৰ বিটমেপ আৰু `SelVec`-ৰ সক্ৰিয় শাৰী নিৰ্বাচন; `SelVec`-এ সম্পূৰ্ণ নিৰ্বাচন আৰু বিটমাস্ক দুয়োটা সমৰ্থন কৰে।

### সময়সীমা

- `TimeoutKind`: কোৱেৰী, লেনদেন, লেনদেনৰ ভিতৰৰ নিষ্ক্ৰিয়তা, লক অপেক্ষা আৰু ছেশ্যন নিষ্ক্ৰিয়তা—এই পাঁচ প্ৰকাৰৰ সময়সীমা; `sqlstate` আৰু `message`-এ PostgreSQL 19-ৰ SQLSTATE আৰু মূল পাঠৰ সৈতে মিল ৰাখে, আৰু `is_fatal`-এ `ERROR` আৰু `FATAL` পৃথক কৰে।
- `TimeoutCeiling`: টেনেণ্ট, ডেটাবেছ বা ৰোল—যিকোনো স্তৰত প্ৰয়োগ কৰা কঠোৰ সৰ্বোচ্চ সীমা; `strict_multi_tenant`-এ বহু-টেনেণ্ট বিচ্ছেদৰ বাবে ডিফল্ট মান দিয়ে; `0`-এ সেই স্তৰত কোনো সীমা নথকা বুজায়। `validate_child`-এ মূল স্তৰতকৈ ঢিলা উপ-স্তৰৰ কনফিগাৰেচন প্ৰত্যাখ্যান কৰে; `validate_explicit_set`-এ মূল স্তৰ অশূন্য হ'লে সীমা অতিক্ৰম কৰা মান আৰু স্পষ্টভাৱে দিয়া `0`—দুয়োটাই প্ৰত্যাখ্যান কৰে (ইয়াৰ পৰিৱৰ্তে `RESET`-ৰ জৰিয়তে উত্তৰাধিকাৰ গ্ৰহণ কৰায়); `clamp_to`-এ ৰানটাইমত মূল স্তৰ অনুসৰি বৰ্তমানৰ কনফিগাৰেচন সংকুচিত কৰে।
- `TimeoutCfg`: ছেশ্যনে অনুৰোধ কৰা সময়সীমাৰ মান; `0`-এ অনুৰোধ নকৰা বুজায় আৰু ই কোনো অশূন্য সৰ্বোচ্চ সীমা অতিক্ৰম কৰিব নোৱাৰে।
- `EffectiveTimeout`: `resolve`-এ ছেশ্যনৰ অনুৰোধ আৰু টেনেণ্ট, ডেটাবেছ, ৰোল—এই চাৰি স্তৰৰ মাজৰ সৰ্বনিম্ন অশূন্য মান লয়; `lock_ttl_cap_ms` কেৱল শেষ তিনিটা স্তৰে নিৰ্ধাৰণ কৰে, প্ৰক্ৰিয়া-স্তৰৰ কোনো সাৰ্বজনীন সৰ্বোচ্চ সীমা নাই।
- `resolve_conn_limit`: টেনেণ্ট, ডেটাবেছ আৰু ৰোল—এই তিনিটা স্তৰৰ সৰ্বনিম্ন কাৰ্যকৰী সংযোগ সীমা লয়; `0` আৰু ঋণাত্মক মানে সেই স্তৰত সীমা নথকা বা উত্তৰাধিকাৰ গ্ৰহণ কৰা বুজায়; তিনিওটা স্তৰতে সীমা নথকা হ'লে `0` ঘূৰাই দিয়ে।
- `TimeoutBudget`: কোৱেৰী, লেনদেন আৰু লক—এই তিনিটা গোটৰ `Instant` সমাপ্তি-সময়; ই `effective_deadline`, `remaining_ms`, `remaining_dur` আৰু `expired_kind` প্ৰদান কৰে; সমতা হ'লে লকক অগ্ৰাধিকাৰ দিয়ে, আৰু `FATAL`-ৰ বাবে লেনদেনৰ সময়সীমা অতিক্ৰমৰ খবৰ আগতে প্ৰকাশ কৰা হয়।

### ত্ৰুটি আৰু সঁজুল

- `Error`：শ্ৰেণীবদ্ধ ত্ৰুটি, `sqlstate`-এ PostgreSQL SQLSTATE লৈ মেপ কৰে, `is_retryable`-এ পুনৰ প্ৰয়োগ কৰিব পৰা সংঘাত চিহ্নিত কৰে, `to_pg_diag`-এ অনলাইন ডায়াগন'ষ্টিকলৈ ৰূপান্তৰ কৰে।
- `PgDiag`：PostgreSQL v3 `ErrorResponse`-ৰ `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` ক্ষেত্ৰসমূহ মেপ কৰে, `with_detail`, `with_hint`, `with_position`, `with_object` আৰু উচ্চ-ফৰকীয়া ত্ৰুটিৰ কনষ্ট্ৰাক্টাৰ প্ৰদান কৰে।
- `pg_err`：`tool/pgErrSync.js`-এ PostgreSQL 19-ৰ পৰা উৎপন্ন কৰা 269টা SQLSTATE ধ্ৰুৱক আৰু 3603টা ত্ৰুটি টেমপ্লেট; `lookup_errmsg_sqlstate`-এ লিটাৰেল খণ্ড অনুসৰি বাৰ্তা মিলি SQLSTATE ঘূৰাই দিয়ে।
- `Result<T>`:`Error` ব্যৱহাৰ কৰা ফলাফলৰ স্থিৰ অপনেম।
- `crc32`, `now_us`: ৰেকৰ্ড প্ৰমাণীকৰণ আৰু মাইক্ৰ'ছেকেণ্ড-স্তৰৰ সৰু-দানৱ ক্লক।
