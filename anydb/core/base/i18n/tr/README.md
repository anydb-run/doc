# anydb_base

anydb'nin tüm katmanlarında ortak kullanılan temel türler: kiracı ve nesne tanımlayıcıları, izin bayrakları, anahtar aralıkları, sürüm damgaları, PostgreSQL sayısal değerleri, sıfır kopyalamalı `Datum`, sütun tabanlı mikro toplu işlemler ve birleşik hata yönetimi.

Yalnızca `anydb_int`'e bağımlıdır, IO gerçekleştirmez. Üst katmanlar kiracı izolasyonunu, anahtar uzayı sınırlarını, çevrimiçi türleri ve hata anlambilimini tanımlamak için bunu kullanır.

`OwnedDatum`, `SqlDecimal` ve zaman damgası türleri eşzamanlı olarak SQL motoru, `core/tuple` satır kodlaması ve `kv/tikv` kod çözme yolları tarafından kullanılır; bu nedenle yüksek hassasiyetli ondalıklı sayılar ve zamanla ilgili bağımlılıklar crate düzeyinde paylaşılır, SQL lehçesine göre özelliklere ayrılmaz.

## Kullanım

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // 0 numaralı kiracı sistem dizinleri için ayrılmıştır; iş kiracıları sıfırdan farklı olmalıdır.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Yarı açık aralık [prefix, strinc(prefix)); tamamen 0xFF olan önek, anahtar uzayının sonuna kadar uzanır.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric, NaN ile pozitif ve negatif sonsuz değerleri destekler.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Sütun tabanlı mikro toplu işlemler sabit genişlikli sütunları kaydeder ve boş değerleri ayrı bir bitmap ile izler.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Arayüzler

### Tanımlayıcılar ve İzinler

- `TenantId`: `u64` kiracı tanımlayıcısı; `SYS` 0'dır ve sistem dizinleri için ayrılmıştır; `check_user` sistem kiracılarını reddeder.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: Dört seviyeli ad alanı ve dizin nesnesi tanımlayıcıları (`ScopeId`, Mode A'da paylaşılan şablonların önek izolasyonu için kullanılır; `ColId` aynı zamanda Fory Tag ID olarak da işlev görür).
- `RoleScope`: Rolün idari kapsamı; `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`. Tüm depo için benzersiz tanımlama; `to_u8` / `from_u8` meta veri kodlama ve kod çözme için kullanılır.
- `StorageEpoch`: Depolama nesli; `advance`, O(1) kesme ve eski görevlerin izolasyonu için kullanılır.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` izin bayrakları; bit düzeyinde işlemleri ve `ALL` kombinasyonunu destekler.

### Depolama Katmanları

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; sıcak yol varsayılan olarak `Hot`'tur.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy`'nin katmanlama ve yazma politikası; `HOT_ONLY` sıfır ek maliyetli varsayılan değerdir, `is_hot_only` ve `allows_write` `const fn`'dir; `Cold` veya `ReadOnly` yazmayı reddeder.

### Anahtar Aralıkları

- `KeyBound`: `Unbounded`, `Included`, `Excluded` olmak üzere üç uç nokta türü.
- `KeyRange`: Yarı açık aralık `[begin, end)`; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ve `fingerprint` sağlar.
- `strinc`: Öneğin hemen sonraki değeri; boş önek veya tamamen `0xFF` olan önek `None` döndürür.

### Sürüm ve Anahtar Uzayı

- `Tso`: TiKV PD tarafından tahsis edilen 64 bit monotonik Timestamp Oracle (yüksek 46 bit fiziksel milisaniye + düşük 18 bit mantıksal sayaç); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` sağlar.
- `KeyspaceId`: TiKV API v2'nin 24 bit küme keyspace ID'sini doğrular (üst sınır `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` 4 baytlık `[b'x', b2, b1, b0]` çıktısı verir; `api_v2_upper_bound` hariç tutucu üst sınırı sunar, son keyspace TiKV'nin boş olmayan `end_key` kuralıyla eşleşmesi için `[b'y']` döndürür.
- `KeyPrefix`: Dahili yığın depolamasındaki fiziksel anahtar öneki (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ve `range` sağlar.
- `RootScope`: TiKV küme düzeyindeki kök izolasyon alanı; `Default` (`"anydb"`), `Named` (`named` ile oluşturulur, boş olmadığı ve `'/'` içermediği doğrulanır) ve `Id(KeyspaceId)` içerir.

### Sayısal Değerler ve Türler

- `PgNumeric`: Sonlu ondalıklı sayılar ile `NaN`, `Infinity`, `-Infinity`; sıralama PostgreSQL'i takip eder; ayrıştırma, biçimlendirme ve sıfırdan yarı uzak yuvarlamayı destekler.
- `SqlType`: PostgreSQL 19 yerleşik türleri, işaretsiz ve geniş genişlikli genişletilmiş türler (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), ayrıca MariaDB ve Oracle'ın `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` türleri; `oid` / `from_oid` çift yönlü eşleme, genişletilmiş türler aynı zamanda dizi OID'lerinin ileri ve geri eşlemelerini sunar.
- `OidMap`: PostgreSQL yerel OID'leri ile sabit genişletme aralığı `EXT_BASE`.

### Veri Modeli

- `Datum<'a>`: Metin, bayt dizisi ve sayısal değerleri ödünc alır, sıfır kopyalamalı kod çözme; ayrıca `Date` (Unix dönemi gün sayısı), `Time` / `TimeTz` (mikrosaniye), `Interval`, `Vector`, `Oid` ve `Jsonb` bulunur.
- `OwnedDatum`: Metin, bayt dizisi ve vektörlere sahip olur, `Datum` olarak yeniden ödünç verilebilir.
- `PgInterval`: PostgreSQL `interval` türünün ay, gün ve mikrosaniye olmak üzere üç parçalı temsili; ay ve gün, sabit süreler yerine takvim tabanlı miktarlardır.
- `RowSlice<'a>`: `SmallVec` içinde satır başına 16 değeri satır içi olarak saklayan satır tipi.
- `BatchChunk`: Sabit genişlikli sütun arabelleği, boş değer bitmap'i ve `SelVec` ile aktif satır seçimi; `SelVec` tümünü seçme ve bit maskesi desteği sunar.

### Zaman aşımı

- `TimeoutKind`: İfade, işlem, işlem içi boşta bekleme, kilit bekleme ve oturum boşta bekleme olmak üzere beş tür zaman aşımı; `sqlstate` ve `message` alanları PostgreSQL 19'un SQLSTATE kodu ve orijinal mesajıyla eşleşir, `is_fatal` ise `ERROR` ile `FATAL` durumlarını ayırt eder.
- `TimeoutCeiling`: Kiracı, veritabanı veya rol katmanlarından herhangi birinde uygulanan katı üst sınır; `strict_multi_tenant` çoklu kiracı izolasyonu için varsayılan değeri belirler; `0` bu katmanda sınır konulmadığını gösterir. `validate_child`, üst katmandan daha gevşek alt katman yapılandırmalarını reddeder; `validate_explicit_set`, üst katman sıfır değilken hem sınırı aşan değerleri hem de açık `0` değerini reddeder (bunun yerine `RESET` ile kalıtım kullanılır); `clamp_to` ise çalışma zamanında mevcut yapılandırmayı üst katmana göre daraltır.
- `TimeoutCfg`: Oturum tarafından istenen zaman aşımı değeri; `0` istek yapılmadığını gösterir ve sıfır olmayan herhangi bir üst sınırı aşamaz.
- `EffectiveTimeout`: `resolve`, oturum isteği ile kiracı, veritabanı ve rol olmak üzere dört katmandaki en küçük sıfır olmayan değeri alır; `lock_ttl_cap_ms` yalnızca son üç katman tarafından belirlenir ve işlem düzeyinde genel bir üst sınır bulunmaz.
- `resolve_conn_limit`: Kiracı, veritabanı ve rol olmak üzere üç katmandaki en küçük geçerli bağlantı üst sınırını alır; `0` ve negatif değerler bu katmanda sınır konulmadığını veya kalıtım olduğunu gösterir, üç katmanın hiçbiri sınır belirlemediğinde `0` döndürülür.
- `TimeoutBudget`: İfade, işlem ve kilit için üç `Instant` bitiş süresi grubu; `effective_deadline`, `remaining_ms`, `remaining_dur` ve `expired_kind` yöntemlerini sunar; eşitlik durumunda kilit önceliklidir, işlem zaman aşımı ise `FATAL` nedeniyle önce bildirilir.

### Hatalar ve araçlar

- `Error`: Kategorize edilmiş hata; `sqlstate` PostgreSQL SQLSTATE'ine eşlenir, `is_retryable` yeniden denenebilir çakışmaları işaretler, `to_pg_diag` ise çevrimiçi teşhis formatına dönüştürür.
- `PgDiag`: PostgreSQL v3 `ErrorResponse`'un `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` alanlarına eşlenir; `with_detail`, `with_hint`, `with_position`, `with_object` ve sık karşılaşılan hata oluşturma yapılandırıcılarını sunar.
- `pg_err`: `tool/pgErrSync.js` tarafından PostgreSQL 19'dan üretilen 269 SQLSTATE sabiti ve 3603 hata şablonu; `lookup_errmsg_sqlstate`, mesajdaki tam metin parçacıklarına göre eşleştirme yaparak SQLSTATE döndürür.
- `Result<T>`: Sabit olarak `Error` kullanan sonuç takma adı.
- `crc32`, `now_us`: Bütünlük denetimi ve mikrosaniye düzeyinde kaba taneli saat.
