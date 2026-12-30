# anydb_base

anydb'nin tüm katmanları tarafından ortak kullanılan temel türler: organizasyon ve nesne tanımlayıcıları, izin bayrakları, anahtar aralıkları, sürüm zaman damgaları, PostgreSQL sayısal türleri, sıfır kopyalamalı `Datum`, sütun tabanlı mikro parti ve birleşik hata yönetimi.

Bu modül yalnızca `anydb_int`'e bağımlıdır ve herhangi bir G/Ç işlemi içermez. Üst katman modülleri, organizasyonel izolasyonu, anahtar uzayı sınırlarını, ağ aktarım türlerini ve hata anlambilimini tanımlamak için bu modülü kullanır.

`OwnedDatum`, `SqlDecimal` ve zaman damgası türleri; SQL motoru, `core/tuple` satır kodlaması ve `kv/tikv` kod çözme yolları tarafından eşzamanlı olarak kullanılır. Bu nedenle yüksek hassasiyetli ondalıklı sayılar ve zamana bağlı bağımlılıklar crate düzeyinde paylaşılmaya devam eder ve SQL lehçelerine göre farklı özelliklere ayrılmaz.

## İstek başına CPU ölçümü

`cpu::CpuMeter`, asenkron görevin başlangıcında ve sonunda iş parçacığı CPU saatini okur. Ağ ve kilit beklenirken geçen süre ücretlendirilmez. Yönetilen hizmetler için varsayılan grupta tek seferlik CPU zaman sınırı 1 saniyedir.

`UsageSlice`, iş çekirdeklerinin toplayıcıya teslim ettiği sabit 128 baytlık bir kayıttır. `user_id`, kimlik doğrulama anındaki kararlı veritabanı kullanıcı numarasıdır; sıfır, atamasız durumu belirtir. `cpu_ns`, iş parçacığı CPU nanosaniyelerini saklar ve kullanıcı bazında toplandıktan sonra dönüştürülür. Giriş rolleri ve mikrosaniye cinsinden tanısal sayımlar ücretlendirmeye dahil edilmez.

## Kullanım örneği

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizasyon 0, sistem dizinleri için ayrılmıştır; iş organizasyonları sıfırdan farklı bir değer olmalıdır.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Solu kapalı, sağı açık aralık [prefix, strinc(prefix)); tamamen 0xFF'den oluşan önek, anahtar uzayının sonuna kadar genişletilebilir.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL sayısal türleri NaN ile pozitif ve negatif sonsuz değerleri destekler.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Sütun tabanlı mikro parti, sabit genişlikteki sütunları depolar ve boş değerleri kaydetmek için ayrı bir bitmap kullanır.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Arayüz

### Kimlik ve izinler

- `OrgId`: `u64` türünde organizasyon tanımlayıcısı; `SYS` 0'a karşılık gelir ve sistem dizinleri için ayrılmıştır. `check_user`, sistem organizasyonlarını reddeder.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: Dört seviyeli ad alanı ve dizin nesnesi tanımlayıcıları.
- `RoleScope`: Rolün yönetim kapsamı — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Bu tanım tüm kod tabanında benzersizdir; meta verilerin kodlanması ve çözülmesi için `to_u8` / `from_u8` yöntemleri sağlar.
- `StorageEpoch`: Depolama nesli. `advance`, O(1) kesintiyi gerçekleştirmek ve süresi dolmuş görevleri izole etmek için kullanılır.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` ve `MAINTAIN` izinlerine karşılık gelen bayraklar; bit düzeyinde işlemleri ve `ALL` kombinasyonunu destekler.

### Depolama katmanlama

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; sıcak yol varsayılan olarak `Hot`'tur.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy` için katmanlama ve yazma politikası; `HOT_ONLY` sıfır ek maliyetli varsayılan değerdir; `is_hot_only` ve `allows_write` `const fn`'dir; `Cold` veya `ReadOnly` yazma işlemlerini reddeder.

### Anahtar aralığı

- `KeyBound`: Üç uç nokta türü — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: Yarı açık aralık `[begin, end)`; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ve `fingerprint` yöntemlerini sağlar.
- `strinc`: Öneğin doğrudan sonraki değeri; boş önek veya tamamen `0xFF`'den oluşan önek `None` döndürür.

### Sürüm ve anahtar uzayı

- `Tso`: TiKV PD tarafından tahsis edilen 64 bit monoton artan zaman damgası jeneratörü (46 bit yüksek kısımda fiziksel milisaniye + 18 bit düşük kısımda mantıksal sayaç); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` yöntemlerini sağlar.
- `KeyspaceId`: TiKV API v2 için 24 bit küme anahtar uzayı kimliğini doğrular (üst sınır `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` 4 baytlık `[b'x', b2, b1, b0]` çıktısı verir; `api_v2_upper_bound` hariç üst sınırı döndürür, son anahtar uzayı TiKV'nin boş olmayan `end_key` kuralına uymak için `[b'y']` döndürür.
- `KeyPrefix`: Yığında satır içi fiziksel anahtar öneki (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ve `range` yöntemlerini sağlar.
- `RootScope`: TiKV küme düzeyindeki kök izolasyon kapsamı; `Default` (`"anydb"`), `Named` (`named` ile oluşturulur; boş olmama ve `'/'` içermeme doğrulaması yapılır) ve `Id(KeyspaceId)` içerir.

### Sayısal ve türler

- `PgNumeric`: Sonlu ondalıklı sayılar ile `NaN`, `Infinity`, `-Infinity`; sıralama PostgreSQL'i takip eder; ayrıştırma, biçimlendirme ve yarı sıfırdan uzak yuvarlamayı destekler.
- `SqlType`: PostgreSQL 19 yerleşik türleri, işaretsiz ve genişletilmiş türler (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), ayrıca MariaDB ve Oracle'ın `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` türleri; `oid` / `from_oid` çift yönlü dönüşüm sağlar, genişletilmiş türler ayrıca ileri/ters dizi OID eşlemelerini de taşır.
- `OidMap`: PostgreSQL yerel OID'leri ve sabit genişletme aralığı `EXT_BASE`.

### Veri Modeli

- `Datum<'a>`: Metinleri, bayt dizilerini ve sayısal değerleri sıfır kopyalamalı ayrıştırma için ödünç kullanır; ayrıca `Date` (Unix zaman başlangıcından bu yana geçen gün sayısı), `Time` / `TimeTz` (mikrosaniye), `Interval`, `Vector`, `Oid` ve `Jsonb` türlerini de içerir.
- `OwnedDatum`: Metinleri, bayt dizilerini ve vektörleri sahiplenir; bu değerler daha sonra `Datum` olarak yeniden ödünç alınabilir.
- Ay, gün ve mikrosaniye olmak üzere üç bileşenden oluşan PostgreSQL `interval` türü; ay ve gün, sabit süreli sayısal değerler değil, takvime dayalı zaman miktarlarıdır.
- Bir `SmallVec` içinde doğrudan satır içi olarak 16 değer barındıran satır yapısı.
- Sabit genişlikli sütun tamponu, null-bit haritası ve aktif satır seçimi için kullanılan `SelVec`'i içerir; `SelVec`, tümünü seçme ve bit maskesi uygulama işlemlerini destekler.

### Zaman Aşımı

- İfade, işlem, işlem içi boşta kalma, kilit bekleme ve oturum boşta kalma olmak üzere beş zaman aşımı kategorisi. `sqlstate` ve `message` alanları PostgreSQL 19'daki SQLSTATE ve orijinal mesaj metnine karşılık gelir; `is_fatal` ise `ERROR` ile `FATAL` durumlarını ayırt etmek için kullanılır.
- Organizasyon, veritabanı veya rol düzeyinde uygulanan katı üst sınırlar. `strict_multi_org`, çoklu organizasyon izolasyonu için varsayılan değeri sağlar; `0` ise bu düzeyde sınır olmadığını belirtir. `validate_child`, ebeveyn ayarından daha gevşek olan alt ayarları reddeder; `validate_explicit_set`, geçerlilik aralığının dışındaki değerleri ve ebeveyn değeri sıfır değilken açıkça ayarlanan `0` değerini reddeder (kalıtım için `RESET` kullanılmalıdır); `clamp_to` ise çalışma zamanında mevcut ayarları ebeveyn üst sınırına uyacak şekilde sıkılaştırır.
- Oturum tarafından talep edilen zaman aşımı değeri; `0` talep edilmediğini ve sıfır olmayan herhangi bir üst sınırın aşılamayacağını belirtir.
- `resolve`, oturum talebi, organizasyon, veritabanı ve rol olmak üzere dört düzeydeki en küçük sıfır olmayan değeri seçer; `lock_ttl_cap_ms` ise yalnızca son üç düzey tarafından belirlenir ve işlem düzeyinde genel bir üst sınır belirlemez.
- `resolve_conn_limit`: Organizasyon, veritabanı ve rol düzeylerindeki en küçük geçerli bağlantı sayısı üst sınırını seçer; `0` veya negatif değerler, bu düzeyde sınır olmadığını veya üst düzeyden kalıtım yapılacağını belirtir. Her üç düzeyde de sınır ayarlanmamışsa `0` döndürülür.
- İfade, işlem ve kilit olmak üzere üç grupta `Instant` bitiş sürelerini barındırır; `effective_deadline`, `remaining_ms`, `remaining_dur` ve `expired_kind` yöntemlerini sunar. Zaman aşımı süreleri çakıştığında kilit zaman aşımı öncelikli kabul edilir; işlem zaman aşımı ise `FATAL` düzeyinde olduğu için ilk tetiklenen olur.

### Hatalar ve Yardımcı Araçlar

- Hata sınıflandırması. `sqlstate` PostgreSQL SQLSTATE değerine karşılık gelir, `is_retryable` yeniden denenebilecek çakışmaları işaretler ve `to_pg_diag` bu bilgileri ağ üzerinden aktarılacak teşhis verilerine dönüştürür.
- PostgreSQL v3 `ErrorResponse` içindeki `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` alanlarını eşler; `with_detail`, `with_hint`, `with_position`, `with_object` yöntemlerini ve yaygın hata senaryoları için oluşturucuları sunar.
- `pg_err`: `tool/pgErrSync.js` aracılığıyla PostgreSQL 19'dan oluşturulan 269 adet SQLSTATE sabiti ve 3.603 hata mesajı şablonu. `lookup_errmsg_sqlstate`, mesajlardaki metinsel parçalarla eşleştirme yaparak ilgili SQLSTATE değerini döndürür.
- `Result<T>`: Her zaman `Error` kullanan bir sonuç takma adı.
- `crc32`, `now_us`: Bütünlük kontrolü (checksum) kaydı ile mikrosaniye hassasiyetine sahip kaba taneli saat bilgisi sağlar.
