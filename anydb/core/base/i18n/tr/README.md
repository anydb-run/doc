# anydb_base

anydb'nin tüm katmanları arasında paylaşılan temel türler: org ve nesne tanımlayıcıları, izin bitleri, anahtar aralıkları, sürüm damgaları, PostgreSQL sayısal türleri, sıfır kopyalamalı `Datum`, sütunlu mikro toplu işler ve birleşik hatalar.

Yalnızca `anydb_int`'e bağlıdır ve herhangi bir G/Ç işlemi gerçekleştirmez. Üst katmanlar, org izolasyonunu, anahtar uzayı sınırlarını, ağ türlerini ve hata anlambilimini tanımlamak için bu katmanı kullanır.

`OwnedDatum`, `SqlDecimal` ve zaman damgası türleri, SQL motoru, `core/tuple` satır kodlaması ve `kv/tikv` kod çözme yolu tarafından eş zamanlı olarak kullanılır. Bu nedenle yüksek hassasiyetli ondalıklı sayı ve zaman bağımlılıkları crate düzeyinde paylaşılmaya devam eder ve her SQL diyalekti için özelliklere ayrılmaz.

## Kullanım

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0, sistem kataloğu için ayrılmıştır; iş org'ları sıfırdan farklı olmalıdır.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Yarı açık aralık [prefix, strinc(prefix)); tümü 0xFF olan bir önek, anahtar uzayının sonuna kadar uzanır.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL sayısal türü NaN ile pozitif/negatif sonsuzluğu destekler.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Sütunlu mikro toplu işler, sabit genişlikli sütunları depolar ve null değerleri kaydetmek için ayrı bir bitmap kullanır.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Arayüz

### Kimlik ve İzinler

- `OrgId`: bir `u64` org tanımlayıcısı; `SYS` 0'dır ve sistem kataloğu için ayrılmıştır. `check_user`, sistem org'unu reddeder.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: dört seviyeli ad alanı ve katalog nesne tanımlayıcıları (`ScopeId`, Mode A paylaşılan şablonları için öncelikli izolasyon sağlar; `ColId` aynı zamanda Fory Etiket Kimliği olarak işlev görür).
- `RoleScope`: bir rolün idari kapsamı — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Tüm depo genelinde tek bir tanım olarak bulunur; `to_u8` / `from_u8`, metaveri kodlama ve kod çözme için sağlanır.
- `StorageEpoch`: depolama nesli. `advance`, O(1) kesme işlemi ve eski görevleri izole etmek için kullanılır.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` ve `MAINTAIN` için izin bitleri; bit düzeyinde işlemler ve `ALL` kombinasyonu desteği sunar.

### Depolama katmanlama

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; sıcak yol varsayılan olarak `Hot`'tur.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy` için katmanlama ve yazma politikası; `HOT_ONLY` sıfır ek yük varsayılanıdır; `is_hot_only` ve `allows_write` `const fn`'dir; `Cold` veya `ReadOnly` her ikisi de yazma işlemlerini reddeder.

### Anahtar aralıkları

- `KeyBound`: üç uç nokta türü — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: yarı açık aralık `[begin, end)`; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ve `fingerprint` sağlar.
- `strinc`: bir önekin hemen ardılı; boş bir önek veya tümü `0xFF` olan bir önek için `None` döndürür.

### Sürüm ve anahtar uzayı

- `Tso`: TiKV PD tarafından tahsis edilen 64-bit monoton Zaman Damgası Oracle'ı (46 yüksek dereceli fiziksel milisaniye biti + 18 düşük dereceli mantıksal sayaç biti); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` sağlar.
- `KeyspaceId`: TiKV API v2 için 24-bit küme anahtar uzayı kimliğini doğrular (üst sınır `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` 4 bayt `[b'x', b2, b1, b0]` çıktısı verir; `api_v2_upper_bound` hariç üst sınırı verir ve TiKV'nin boş olmayan `end_key` kuralına uymak için son anahtar uzayı için `[b'y']` döndürür.
- `KeyPrefix`: satır içi bir yığında fiziksel anahtar öneki (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ve `range` sağlar.
- `RootScope`: TiKV küme düzeyinde kök izolasyon kapsamı; `Default` (`"anydb"`), `Named` (`named` aracılığıyla oluşturulur; boş olmadığı ve `'/'` içermediği doğrulanır) ve `Id(KeyspaceId)` içerir.

### Sayısal ve türler

- `PgNumeric`: sonlu ondalıkların yanı sıra `NaN`, `Infinity`, `-Infinity`; sıralama PostgreSQL'i takip eder; ayrıştırma, biçimlendirme ve sıfırdan uzağa yuvarlama desteklenir.
- `SqlType`: PostgreSQL 19 yerleşik türleri, işaretsiz ve genişletilmiş türler (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), ayrıca MariaDB ve Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` çift yönlüdür ve genişletilmiş türler ayrıca ileri/geri dizi-OID eşlemelerini taşır.
- `OidMap`: PostgreSQL yerel OID'si ve sabit uzantı aralığı `EXT_BASE`.

### Veri Modeli

- `Datum<'a>`: Sıfır kopyalı ayrıştırma için metni, bayt dizilerini ve sayısal değerleri ödünç alır; ayrıca `Date` (Unix zaman başlangıcından bu yana gün sayısı), `Time` / `TimeTz` (mikrosaniye), `Interval`, `Vector`, `Oid` ve `Jsonb` içerir.
- `OwnedDatum`: Metni, bayt dizilerini ve vektörleri sahiplenir ve `Datum` olarak yeniden ödünç alınabilir.
- `PgInterval`: PostgreSQL `interval` türünün aylar, günler ve mikrosaniyeler cinsinden üç bileşenli temsili; burada aylar ve günler sabit süreler yerine takvim tabanlı niceliklerdir.
- `RowSlice<'a>`: 16 değeri bir `SmallVec` içinde satır içi olarak barındıran bir satır.
- `BatchChunk`: Sabit genişlikli bir sütun arabelleği, null bitmap'i ve aktif satır seçimi için bir `SelVec`; `SelVec`, "hepsini seç" ve bit maskesi işlevlerini destekler.

### Zaman Aşımı

- `TimeoutKind`: Beş zaman aşımı kategorisi—ifade, işlem, işlemde boşta, kilit bekleme ve oturum boşta. `sqlstate` ve `message` alanları PostgreSQL 19'un SQLSTATE'ine ve orijinal mesaj metnine eşlenir; `is_fatal` ise `ERROR` ile `FATAL` durumlarını ayırt eder.
- `TimeoutCeiling`: Kurum, veritabanı veya rol düzeyinde uygulanan katı bir üst sınır. `strict_multi_org`, çoklu kurum izolasyonu için varsayılan değeri sağlar; `0` o düzeyde sınır olmadığı anlamına gelir. `validate_child`, alt düzeydeki bir ayarı ebeveyn ayarından daha gevşekse reddeder; `validate_explicit_set`, hem aralık dışı değerleri hem de ebeveyn sıfır değilken açıkça belirtilen `0` değerini reddeder (bunun yerine `RESET` ile devralınmalıdır); `clamp_to`, çalışma zamanındaki mevcut ayarları ebeveynin üst sınırına göre sıkılaştırır.
- `TimeoutCfg`: Oturum tarafından talep edilen zaman aşımı değeri; `0` talep edilmediği ve sıfır olmayan herhangi bir üst sınırı aşamayacağı anlamına gelir.
- `EffectiveTimeout`: `resolve` yöntemi, oturum talebi, kurum, veritabanı ve rol olmak üzere dört katmandaki en küçük sıfır olmayan değeri seçer; `lock_ttl_cap_ms` yalnızca son üç katman tarafından belirlenir ve süreç düzeyinde genel bir üst sınır yoktur.
- `resolve_conn_limit`: Kurum, veritabanı ve rol katmanları arasındaki en küçük etkin bağlantı üst sınırını seçer; `0` veya negatif bir değer, o katmanda sınır olmadığı veya devralınacağı anlamına gelir. Üç katmanın hiçbiri bir sınır belirlemezse `0` döndürür.
- `TimeoutBudget`: İfadeler, işlemler ve kilitler için üç `Instant` son kullanma tarihi seti; `effective_deadline`, `remaining_ms`, `remaining_dur` ve `expired_kind` alanlarını sunar. Eşitlik durumunda kilit zaman aşımına öncelik verilir; işlem zaman aşimleri `FATAL` oldukları için ilk olarak ortaya çıkarılır.

### Hatalar ve Yardımcı Araçlar

- `Error`: Kategorize edilmiş hatalar. `sqlstate` alanı PostgreSQL SQLSTATE'ine eşlenir, `is_retryable` alanı yeniden denenebilir çakışmaları belirtir ve `to_pg_diag` yöntemi hatayı ağ üzerinden aktarılan bir tanısal mesaja dönüştürür.
- `PgDiag`: PostgreSQL v3 `ErrorResponse` yapısındaki `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` alanlarını eşler; `with_detail`, `with_hint`, `with_position`, `with_object` yöntemlerini ve yaygın hata durumları için oluşturucuları sağlar.
- `pg_err`: `tool/pgErrSync.js` aracılığıyla PostgreSQL 19'dan oluşturulan 269 SQLSTATE sabiti ve 3.603 hata mesajı şablonu; `lookup_errmsg_sqlstate`, mesajları tam metin parçacıklarına göre eşleştirir ve SQLSTATE değerini döndürür.
- `Result<T>`: Her zaman `Error` kullanan bir sonuç takma adı.
- `crc32`, `now_us`: Kayıt sağlama toplamlarını ve mikrosaniye çözünürlüğüne sahip kaba taneli bir saati kaydeder.
