# anydb_base

anydb को हरेक तहमा साझा आधारभूत प्रकार: टेनेन्ट र वस्तु पहिचान, अनुमति बिट, कुञ्जी दायरा, संस्करण टिप्पणी, PostgreSQL सङ्ख्या, शून्य-कपी `Datum`, स्तम्भ-आधारित सूक्ष्म-ब्याच र एकीकृत त्रुटि।

यसले केवल `anydb_int` मा निर्भर गर्छ, IO गर्दैन। माथिल्लो तहले यसलाई टेनेन्ट पृथक्करण, कुञ्जी-स्थानको सीमा, रनटाइम प्रकार र विफलताको अर्थ-विज्ञान वर्णन गर्न प्रयोग गर्छ।

`OwnedDatum`, `SqlDecimal` र टाइमस्ट्याम्प प्रकारहरू SQL इन्जिन, `core/tuple` पंक्ति-एन्कोडिङ र `kv/tikv` डिकोडिङ पथले समानांतरमा प्रयोग गर्छन्, त्यसैले उच्च-परिशुद्धता दशमलव र समय निर्भरता crate स्तरमा साझा राखिन्छ, SQL बोलीअनुसार विशेषता छुट्याइँदैन।

## प्रयोग

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // 0 नम्बर टेनेन्ट प्रणाली डायरेक्टरीका लागि आरक्षित छ; व्यवसायिक टेनेन्ट शून्यभन्दा फरक हुनैपर्छ।
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // अर्ध-खुला दायरा [prefix, strinc(prefix)); पूर्ण 0xFF उपसर्ग कुञ्जी-स्थानको अन्त्यसम्म विस्तार हुन्छ।
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric ले NaN तथा धनात्मक र ऋणात्मक अनन्त समर्थन गर्छ।
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // स्तम्भ-आधारित सूक्ष्म-ब्याचले निश्चित-चौडाइका स्तम्भहरू संरक्षण गर्छ र खाली मान दर्शाउन छुट्टै बिटम्याप प्रयोग गर्छ।
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## अन्तरम्मुख

### पहिचान र अनुमति

- `TenantId`: `u64` टेनेन्ट पहिचान, `SYS` को मान 0 हो र प्रणाली डायरेक्टरीका लागि आरक्षित छ; `check_user` ले प्रणाली टेनेन्ट अस्वीकार गर्छ।
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: चार-स्तरीय नाम-स्थान र डायरेक्टरी-वस्तु पहिचान (`ScopeId` ले Mode A साझा टेम्प्लेट अग्र-पृथक्करणका लागि प्रयोग हुन्छ, `ColId` ले Fory Tag ID को रूपमा पनि काम गर्छ)।
- `RoleScope`: भूमिकाको प्रशासनिक व्यापकता, `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped` — सम्पूर्ण रिपोजिटरीमा अद्वितीय परिभाषा, `to_u8` / `from_u8` मेटाडेटा एन्कोडिङ/डिकोडिङका लागि उपलब्ध।
- `StorageEpoch`: भण्डारण पुस्ता, `advance` ले O(1) मा छनोट र पुराना कार्यहरूको पृथक्करण गर्छ।
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` अनुमति बिटहरू, बिट सञ्चालन र `ALL` संयोजन समर्थित।

### भण्डारण तहीकरण

- `StorageTier`: `Hot`, `Hybrid`, `Cold` — तातो पथको डिफल्ट `Hot` हो।
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`।
- `TierPolicy`: `Copy` को तहीकरण र लेखन नीति, `HOT_ONLY` शून्य-लागत डिफल्ट मान हो, `is_hot_only` र `allows_write` `const fn` हुन्; `Cold` वा `ReadOnly` दुवैले लेखन अस्वीकार गर्छन्।

### कुञ्जी दायरा

- `KeyBound`: `Unbounded`, `Included`, `Excluded` गरी तीन प्रकारका अन्त्यबिन्दु।
- `KeyRange`: अर्ध-खुला दायरा `[begin, end)`, `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` र `fingerprint` उपलब्ध गराउँछ।
- `strinc`: उपसर्गको तुरुन्तै पछिको मान; खाली उपसर्ग वा पूर्ण `0xFF` उपसर्गले `None` फर्काउँछ।

### संस्करण र कुञ्जी-स्थान

- `Tso`: TiKV PD ले विनियोजन गरेको 64-बिट एकदिष्ट टाइमस्ट्याम्प अर्याकल (माथिल्ला 46 बिट भौतिक मिलिसेकेन्ड + तल्ला 18 बिट तार्किक काउन्टर), `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` उपलब्ध गराउँछ।
- `KeyspaceId`: TiKV API v2 को 24-बिट क्लस्टर keyspace ID सत्यापन गर्छ (ऊपरी सीमा `MAX_KEYSPACE_ID = 0x00FF_FFFF`), `api_v2_prefix` ले 4 बाइट `[b'x', b2, b1, b0]` आउटपुट गर्छ; `api_v2_upper_bound` ले अपवर्जक ऊपरी सीमा दिन्छ, अन्तिम keyspace ले `[b'y']` फर्काएर TiKV को खाली-नहुने `end_key` नियमसँग मेल खान्छ।
- `KeyPrefix`: इनलाइन स्ट्याक भण्डारणको भौतिक कुञ्जी उपसर्ग (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` र `range` उपलब्ध गराउँछ।
- `RootScope`: TiKV क्लस्टर-स्तरीय मूल पृथक्करण डोमेन, जसमा `Default` (`"anydb"`), `Named` (`named` द्वारा निर्मित, खाली नहुने र `'/'` नभएको सत्यापन गरिन्छ) र `Id(KeyspaceId)` समावेश छन्।

### सङ्ख्या र प्रकार

- `PgNumeric`: सीमित दशमलवसँगै `NaN`, `Infinity`, `-Infinity` समर्थन गर्छ; क्रमबद्धता PostgreSQL अनुरूप हुन्छ; विश्लेषण, प्रारूपीकरण र शून्यबाट अर्ध-दूरी पूर्णाङ्कीकरण समर्थित।
- `SqlType`: PostgreSQL 19 का आंतरिक प्रकार, असंकेतित र उच्च-चौडाइका विस्तारित प्रकार (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), साथै MariaDB र Oracle का `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` दुवैतिर्फी म्यापिङ, विस्तारित प्रकारका लागि सरणी OID को प्रत्यक्ष र प्रतिप्रत्यक्ष म्यापिङ पनि उपलब्ध।
- `OidMap`: PostgreSQL का मूल OID र स्थिर विस्तारित दायरा `EXT_BASE`।

### डेटा मोडेल

- `Datum<'a>`: टेक्स्ट, बाइट-स्ट्रिङ र सङ्ख्या उधार लिएर शून्य-कपी डिकोडिङ; यसका अतिरिक्त `Date` (Unix युगका दिन), `Time` / `TimeTz` (माइक्रोसेकेन्ड), `Interval`, `Vector`, `Oid` र `Jsonb` छन्।
- `OwnedDatum`: टेक्स्ट, बाइट-स्ट्रिङ र सरणीको स्वामित्व राख्छ, तिनलाई पुनः `Datum` का रूपमा उधार दिन सक्छ।
- `PgInterval`: PostgreSQL `interval` को महिना, दिन र माइक्रोसेकेन्ड गरी तीन-खण्डीय निरूपण; महिना र दिन निश्चित अवधि नभई क्यालेन्डर-आधारित मात्रा हुन्।
- `RowSlice<'a>`: `SmallVec` मा इनलाइन 16 वटा मान भएको पङ्क्ति।
- `BatchChunk`: निश्चित-चौडाइ स्तम्भ बफर, खाली-मान बिटम्याप र `SelVec` सक्रिय पङ्क्ति चयन; `SelVec` ले सम्पूर्ण चयन र बिट मास्क दुवै समर्थन गर्छ।

### समयसीमा समाप्ति

- `TimeoutKind`: कथन, कारोबार, कारोबारभित्रको निष्क्रियता, लक प्रतीक्षा र सत्र निष्क्रियता — पाँच प्रकारका समयसीमा; `sqlstate` र `message` PostgreSQL 19 का SQLSTATE र मूल सन्देशसँग मेल खान्छन्, `is_fatal` ले `ERROR` र `FATAL` छुट्याउँछ।
- `TimeoutCeiling`: टेनेन्ट, डेटाबेस वा भूमिका मध्ये कुनै एक तहले लगाएको कडा सर्वाधिक सीमा; `strict_multi_tenant` ले बहु-टेनेन्ट पृथकताका लागि डिफाल्ट मान दिन्छ; `0` ले त्यो तहमा सीमा नभएको जनाउँछ। `validate_child` ले माता-तहभन्दा ढिलो उपतह कन्फिग अस्वीकार गर्छ, `validate_explicit_set` ले माता-तह गैर-शून्य हुँदा सीमा-पार मान र स्पष्ट `0` दुवै अस्वीकार गर्छ (सट्टामा `RESET` वरस प्रयोग गरिन्छ), `clamp_to` ले चालु अवस्थामा माता-तहअनुसार विद्यमान कन्फिग कडा बनाउँछ।
- `TimeoutCfg`: सत्रले अनुरोध गरेको समयसीमा मान; `0` ले अनुरोध नगरिएको जनाउँछ, र यसले कुनै पनि गैर-शून्य सर्वाधिक सीमा पार गर्न सक्दैन।
- `EffectiveTimeout`: `resolve` ले सत्र अनुरोध र टेनेन्ट, डेटाबेस, भूमिका गरी चार तहमध्ये सबैभन्दा कम गैर-शून्य मान लिन्छ; `lock_ttl_cap_ms` केवल पछिका तीन तहद्वारा निर्धारित हुन्छ, प्रक्रिया-स्तरीय वैश्विक सर्वाधिक सीमा हुँदैन।
- `resolve_conn_limit`: टेनेन्ट, डेटाबेस, भूमिका गरी तीन तहमध्ये सबैभन्दा कम प्रभावकारी कनेक्सन सीमा लिन्छ; `0` र ऋणात्मक मानले त्यो तहमा सीमा नभएको वा वरस जनाउँछ, तीनै तहमा सीमा नभए `0` फर्कछ।
- `TimeoutBudget`: कथन, कारोबार र लक — तीन समूहका `Instant` समाप्ति-सीमा; यसले `effective_deadline`, `remaining_ms`, `remaining_dur` र `expired_kind` उपलब्ध गराउँछ; बराबरी हुँदा लकलाई प्राथमिकता दिइन्छ, र `FATAL` को प्राथमिकताका कारण कारोबार-समयसीमा पहिले प्रतिवेदन गरिन्छ।

### त्रुटि र उपकरण

- `Error`: वर्गीकृत त्रुटि; `sqlstate` ले PostgreSQL SQLSTATE सँग मेल खान्छ, `is_retryable` ले पुनः-प्रयासयोग्य द्वन्द्व चिह्नित गर्छ, `to_pg_diag` ले यसलाई लाइन-अप निदानमा रूपान्तरण गर्छ।
- `PgDiag`: PostgreSQL v3 `ErrorResponse` का `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` क्षेत्रहरूसँग मेल खान्छ; `with_detail`, `with_hint`, `with_position`, `with_object` र बारम्बार आउने त्रुटिका निर्माता उपलब्ध गराउँछ।
- `pg_err`: `tool/pgErrSync.js` द्वारा PostgreSQL 19 बाट जनाइएका 269 वटा SQLSTATE स्थिरांक र 3603 वटा त्रुटि-टेम्प्लेट; `lookup_errmsg_sqlstate` ले शाब्दिक टुक्राअनुसार सन्देश मिलाएर SQLSTATE फर्कछ।
- `Result<T>`: `Error` स्थिर रूपमा प्रयोग गर्ने परिणाम-पर्यायनाम।
- `crc32`, `now_us`: रेकर्ड सत्यापन र माइक्रोसेकेन्ड-स्तरीय स्थूल-कोर्सा घडि।
