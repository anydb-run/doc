# anydb_base

anydb کی تمام تہوں میں مشترکہ بنیادی اقسام: ٹیننٹ اور آبجیکٹ شناخت، اجازت کے بِٹس، کلے کے وقفے، ورژن اسٹیمپ، PostgreSQL اعداد، زیرو کاپی `Datum`، کالمی مائیکرو بچ اور یکساں خطاؤں کا نظام۔

یہ صرف `anydb_int` پر انحصار کرتا ہے اور کوئی IO نہیں کرتا۔ اعلیٰ تہیں اسے ٹیننٹ الگائو، کلے اسپیس کی حدود، آن لائن اقسام اور ناکامی کے معنویات بیان کرنے کے لیے استعمال کرتی ہیں۔

`OwnedDatum`، `SqlDecimal` اور ٹائم اسٹیمپ اقسام کو SQL انجن، `core/tuple` کی رو انکوڈنگ اور `kv/tikv` کی ڈیکوڈنگ پاتھ تینوں استعمال کرتے ہیں، اس لیے اعلیٰ درستگی والے اعشاری اعداد اور وقت سے متعلق انحصار crate کی سطح پر مشترک رکھے جاتے ہیں اور SQL ڈائیلاکٹ کے لحاظ سے خصوصیات الگ نہیں کی جاتیں۔

## استعمال

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // 0 نمبر ٹیننٹ سسٹم ڈائریکٹری کے لیے محفوظ ہے؛ کاروباری ٹیننٹ لازماً غیر صفر ہونے چاہییں۔
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // نیم کھلا وقفہ [prefix, strinc(prefix))؛ مکمل 0xFF پریفکس کلے اسپیس کے آخر تک پھیلا ہوا ہے۔
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric، NaN اور مثبت و منفی لامتناہی دونوں کی حمایت کرتا ہے۔
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // کالمی مائیکرو بچ مستقل چوڑائی والے کالم محفوظ کرتے ہیں اور خالی قدروں کو ریکارڈ کرنے کے لیے الگ بِٹ میپ استعمال کرتے ہیں۔
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## انٹرفیس

### شناخت اور اجازت نامے

- `TenantId`: `u64` ٹیننٹ شناخت؛ `SYS` کی قدر 0 ہے اور سسٹم ڈائریکٹری کے لیے محفوظ ہے؛ `check_user` سسٹم ٹیننٹ کو مسترد کرتا ہے۔
- `DatabaseId`، `SchemaId`، `TableId`، `ScopeId`، `ColId`، `IndexId`، `RoleId`، `Oid`: چار سطحی نامی خلا اور ڈائریکٹری آبجیکٹ شناختیں (`ScopeId`، Mode A میں شیئرڈ ٹیمپلیٹ کے ابتدائی الگائو کے لیے استعمال ہوتا ہے، جبکہ `ColId` ایک ساتھ Fory Tag ID کے طور پر بھی کام کرتا ہے)۔
- `RoleScope`: کردار کی انتظامی وسعت؛ `ClusterSuperuser`، `TenantAdmin`، `DatabaseScoped`۔ پورے ریپوٹری میں منفرد تعریف؛ `to_u8` / `from_u8` میٹا ڈیٹا کی انکوڈنگ اور ڈیکوڈنگ کے لیے فراہم کرتے ہیں۔
- `StorageEpoch`: اسٹوریج نسل؛ `advance` کو O(1) میں پرانے ٹاسکس کو تراشنے اور الگ کرنے کے لیے استعمال کیا جاتا ہے۔
- `PrivFlag`: اجازت کے بِٹس `USAGE`، `CREATE`، `CONNECT`، `SELECT`، `INSERT`، `UPDATE`، `DELETE`، `TRUNCATE`، `REFERENCES`، `TRIGGER`، `MAINTAIN`؛ بِٹ وائی آپریشنز اور `ALL` امتزاج کی حمایت کرتا ہے۔

### اسٹوریج کی تہہ بندی

- `StorageTier`: `Hot`، `Hybrid`، `Cold`؛ ہاٹ پاتھ کا ڈیفالٹ `Hot` ہے۔
- `TierWritePolicy`: `ReadWrite`، `AppendOnly`، `ReadOnly`۔
- `TierPolicy`: `Copy` کی تہہ بندی اور رائٹ پالیسی؛ `HOT_ONLY` صفر اضافی لاگت والی ڈیفالٹ قدر ہے، جبکہ `is_hot_only` اور `allows_write`، `const fn` ہیں؛ `Cold` یا `ReadOnly` دونوں تحریر کو مسترد کرتے ہیں۔

### کلے کے وقفے

- `KeyBound`: تین اقسام کے اختتامی نقاط — `Unbounded`، `Included`، `Excluded`۔
- `KeyRange`: نیم کھلا وقفہ `[begin, end)`؛ `new`، `checked`، `all`، `prefix_range`، `contains`، `is_empty` اور `fingerprint` فراہم کرتا ہے۔
- `strinc`: پریفکس کا فوراً اگلا قدر؛ خالی پریفکس یا مکمل `0xFF` پریفکس کے لیے `None` واپس کرتا ہے۔

### ورژن اور کلے اسپیس

- `Tso`: TiKV PD کی جانب سے مختص 64 بِٹ یک سمتی Timestamp Oracle (اعلیٰ 46 بِٹس فزیکل ملی سیکنڈ + نچلے 18 بِٹس لاجیکل کاؤنٹر)؛ `compose`، `physical_ms`، `logical`، `to_be_bytes` / `from_be_bytes` فراہم کرتا ہے۔
- `KeyspaceId`: TiKV API v2 کے 24-بِٹ کلستر keyspace ID کی تصدیق (زیادہ سے زیادہ قدر `MAX_KEYSPACE_ID = 0x00FF_FFFF`)؛ `api_v2_prefix` چار بِٹس `[b'x', b2, b1, b0]` آؤٹ پٹ کرتا ہے؛ `api_v2_upper_bound` غیر حصری بالائی حد فراہم کرتا ہے، اور آخری keyspace کے لیے `[b'y']` واپس کرتا ہے تاکہ TiKV کے غیر خالی `end_key` اصول سے مطابقت ہو۔
- `KeyPrefix`: اندرونی اسٹیک اسٹوریج کے لیے فزیکل کلے پریفکس (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`)؛ `from_keyspace`، `from_slice`، `pack` / `strip`، `pack_range` اور `range` فراہم کرتا ہے۔
- `RootScope`: TiKV کلستر سطح کا بنیادی الگائو دائرہ، جس میں `Default` (`"anydb"`)، `Named` (`named` سے بنایا جاتا ہے اور اس کی تصدیق ہوتی ہے کہ وہ غیر خالی ہے اور `'/'` نہیں رکھتا) اور `Id(KeyspaceId)` شامل ہیں۔

### اعداد اور اقسام

- `PgNumeric`: محدود اعشاری اعداد کے ساتھ `NaN`، `Infinity` اور `-Infinity`؛ ترتیب PostgreSQL کی پیروی کرتی ہے؛ پارسنگ، فارمیٹنگ اور نصف دور صفر روپ میں راونڈنگ کی حمایت کرتا ہے۔
- `SqlType`: PostgreSQL 19 کی اندرونی اقسام، غیر نشان زدہ اور اعلیٰ چوڑائی والی توسیعی اقسام (`i8`، `u8`، `u16`، `u32`، `u64`، `i128`، `u128`، `vector`)، نیز MariaDB اور Oracle کی `year`، `set64`، `binary_float`، `binary_double`، `raw`، `blob`، `clob`؛ `oid` / `from_oid` دو طرفہ نقشہ بندی فراہم کرتے ہیں، جبکہ توسیعی اقسام کے لیے ایری OID کی مثبت اور معکوس دونوں نقشہ بندی بھی موجود ہے۔
- `OidMap`: PostgreSQL کی اصل OID اور مستقل توسیعی حد `EXT_BASE`۔

### ڈیٹا ماڈل

- `Datum<'a>`: متن، بَیٹ اسٹرنگز اور اعداد کے حوالے استعمال کرتا ہے اور زیرو کاپی ڈیکوڈنگ کرتا ہے؛ اس کے علاوہ `Date` (Unix ایپوک کے دن)، `Time` / `TimeTz` (مائیکرو سیکنڈ)، `Interval`، `Vector`، `Oid` اور `Jsonb` بھی موجود ہیں۔
- `OwnedDatum`: متن، بَیٹ اسٹرنگز اور ویکٹرز کی مالک؛ اسے دوبارہ `Datum` کے طور پر حوالہ دیا جا سکتا ہے۔
- `PgInterval`: PostgreSQL `interval` کی ماہ، دن اور مائیکرو سیکنڈ کی تین حصوں والی نمائندگی؛ ماہ اور دن کیلنڈر مقداریں ہیں، نہ کہ مقررہ مدت۔
- `RowSlice<'a>`: `SmallVec` میں ان لائن طور پر 16 اقدار رکھنے والی قطار۔
- `BatchChunk`: مقررہ چوڑائی والے کالم بفر، خالی اقدار کا بٹ میپ اور `SelVec` کے ذریعے فعال قطاروں کا انتخاب؛ `SelVec` مکمل انتخاب اور بٹ ماسک کی حمایت کرتا ہے۔

### ٹائم آؤٹ

- `TimeoutKind`: اسٹیٹمنٹ، ٹرانزیکشن، ٹرانزیکشن میں غیر سرگرمی، قفل انتظار اور سیشن غیر سرگرمی کے پانچ اقسام کے ٹائم آؤٹ؛ `sqlstate` اور `message` بالترتیب PostgreSQL 19 کے SQLSTATE اور اصل متن سے مطابقت رکھتے ہیں، `is_fatal`، `ERROR` اور `FATAL` میں فرق کرتا ہے۔
- `TimeoutCeiling`: ٹیننٹ، ڈیٹا بیس یا رول میں سے کسی بھی سطح پر نافذ شدہ سخت حد؛ `strict_multi_tenant` ملٹی ٹیننٹ الگائو کے لیے ڈیفالٹ قدر مہیا کرتا ہے؛ `0` کا مطلب ہے کہ اس سطح پر کوئی حد نہیں۔ `validate_child` والد سطح سے نرم تر بچہ سطح کی ترتیب کو مسترد کرتا ہے، `validate_explicit_set` والد سطح غیر صفر ہونے پر حد سے تجاوز کرنے والی اقدار اور صراحتِ صفر دونوں کو مسترد کرتا ہے (جگہ میں `RESET` سے وراثت لیں)، `clamp_to` وقتِ عمل پر والد سطح کے مطابق موجودہ ترتیب کو سخت کرتا ہے۔
- `TimeoutCfg`: سیشن کی جانب سے مطلوبہ ٹائم آؤٹ قدر؛ `0` کا مطلب ہے کہ کوئی درخواست نہیں دی گئی، اور یہ کسی بھی غیر صفر حد کو نظرانداز نہیں کر سکتا۔
- `EffectiveTimeout`: `resolve` سیشن کی درخواست اور ٹیننٹ، ڈیٹا بیس، رول کی چار سطحوں میں سے کم از کم غیر صفر قدر منتخب کرتا ہے؛ `lock_ttl_cap_ms` صرف آخری تین سطحوں سے متعین ہوتا ہے، کوئی پروسیس سطح کی عالمی حد موجود نہیں۔
- `resolve_conn_limit`: ٹیننٹ، ڈیٹا بیس اور رول کی تین سطحوں میں سے کم از کم مؤثر کنکشن حد منتخب کرتا ہے؛ `0` اور منفی اقدار کا مطلب ہے کہ اس سطح پر کوئی حد نہیں یا وراثت ہے، اور اگر تینوں سطحوں پر کوئی حد نہ ہو تو `0` واپس کیا جاتا ہے۔
- `TimeoutBudget`: اسٹیٹمنٹ، ٹرانزیکشن اور قفل کے لیے تین گروہ `Instant` اختتامی مہلتیں؛ `effective_deadline`، `remaining_ms`، `remaining_dur` اور `expired_kind` فراہم کرتا ہے؛ برابر ہونے پر قفل کو ترجیح ملتی ہے، اور `FATAL` کی وجہ سے ٹرانزیکشن ٹائم آؤٹ پہلے رپورٹ کیا جاتا ہے۔

### ایررز اور ٹولز

- `Error`: درجہ بند ایرر؛ `sqlstate`، PostgreSQL کے SQLSTATE سے مطابقت رکھتا ہے، `is_retryable` دوبارہ کوشش کے قابل تصادمات کو نشان زد کرتا ہے، اور `to_pg_diag` اسے آن لائن تشخیصی معلومات میں تبدیل کرتا ہے۔
- `PgDiag`: PostgreSQL v3 کے `ErrorResponse` کے `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` فیلڈز سے مطابقت رکھتا ہے، اور `with_detail`، `with_hint`، `with_position`، `with_object` کے علاوہ عام ایرر کنسٹرکٹرز فراہم کرتا ہے۔
- `pg_err`: `tool/pgErrSync.js` کے ذریعے PostgreSQL 19 سے تیار کردہ 269 SQLSTATE مستقلات اور 3603 ایرر ٹیمپلیٹس؛ `lookup_errmsg_sqlstate` متن کے حروفی ٹکڑوں سے میچ کرتے ہوئے ایرر میسج تلاش کرتا ہے اور SQLSTATE واپس کرتا ہے۔
- `Result<T>`: `Error` استعمال کرنے والا مستقل نتیجے کا متبادل نام۔
- `crc32`، `now_us`: ریکارڈ ٹکریشن اور مائیکرو سیکنڈ سطح کی مبنی گھڑی۔
