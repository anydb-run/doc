# anydb_base

anydb-nin bütün qatları üçün ortaq əsas tiplər: tenant və obyekt identifikatorları, icazə bitləri, açar aralıqları, versiya markaları, PostgreSQL ədədləri, sıfır köçürməli `Datum`, sütunlu mikro-bağlamalar və vahid xəta.

O yalnız `anydb_int`-dən asılıdır və IO aparmır. Üst qatlar ondan tenant təcridini, açar məkanının sərhədlərini, onlayn tipləri və uğursuzluq semantikasını təsvir etmək üçün istifadə edir.

`OwnedDatum`, `SqlDecimal` və zaman markası tiplərindən SQL mühərriki, `core/tuple` sətir kodlaşdırması və `kv/tikv` ayırdetmə yolları eyni vaxtda istifadə edir. Buna görə də yüksək dəqiqlikli onluq və zaman asılılıqları crate səviyyəsində paylaşılır, SQL dialektləri üzrə xüsusiyyətlərə bölünmür.

## İstifadə

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // 0 nömrəli tenant sistem kataloqu üçün saxlanılır; biznes tenant-ları mütləq sıfırdan fərqli olmalıdır.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Yarımaçıq aralıq [prefix, strinc(prefix))；bütün 0xFF prefiksləri açar məkanının sonuna qədər uzanır.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric tipi NaN və müsbət/mənfi sonsuzluğu dəstəkləyir.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Sütunlu mikro-bağlamalar sabit enli sütunları saxlayır və boş dəyərləri ayrıca bitmap vasitəsilə qeyd edir.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Arayüz

### Identifikatorlar və icazələr

- `TenantId`: `u64` tenant identifikatoru; `SYS` 0-dır və sistem kataloqu üçün saxlanılır; `check_user` sistem tenant-larını rədd edir.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: dörd səviyyəli adlandırma məkanları və kataloq obyekt identifikatorları (`ScopeId` Mode A-da paylaşılan şablonların başlanğıc təcridi üçün istifadə olunur, `ColId` eyni zamanda Fory Tag ID kimi də xidmət edir).
- `RoleScope`: rolun inzibati əhatə dairəsi — `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`; bütün anbarda yeganə müəyyənləşdirmədir; `to_u8` / `from_u8` metadatanın kodlaşdırılması və ayırdetməsi üçün istifadə olunur.
- `StorageEpoch`: yaddaş nəsli; `advance` köhnə tapşırıqların O(1) qaydasında kəsilməsi və təcridi üçün istifadə olunur.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` icazə bitləri; bit əməliyyatlarını və `ALL` kombinasiyasını dəstəkləyir.

### Yaddaşın qatlara bölünməsi

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; isti yol üçün standart `Hot`-dur.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy`-un qatlama və yazma siyasəti; `HOT_ONLY` sıfır əlavə xərci olan standart dəyərdir, `is_hot_only` və `allows_write` `const fn`-dir; `Cold` və ya `ReadOnly` hallarında yazma rədd edilir.

### Açar aralıqları

- `KeyBound`: `Unbounded`, `Included`, `Excluded` olmaqla üç növ sonluq.
- `KeyRange`: yarımaçıq aralıq `[begin, end)`; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` və `fingerprint` metodlarını təqdim edir.
- `strinc`: prefiksin dərhal sonrakı prefiksi; boş prefiks və ya tam `0xFF` prefiksi `None` qaytarır.

### Versiya və açar məkanı

- `Tso`: TiKV PD tərəfindən təyin olunan 64 bitlik monoton Timestamp Oracle (yuxarı 46 bit fiziki millisekund + aşağı 18 bit məntiqi sayğac); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` metodlarını təqdim edir.
- `KeyspaceId`: TiKV API v2 üçün 24 bitlik klaster keyspace ID-sini yoxlayır (maksimum `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` 4 baytlıq `[b'x', b2, b1, b0]` çıxışı verir; `api_v2_upper_bound` eksklüziv yuxarı sərhədi təqdim edir, son keyspace üçün isə TiKV-nin boş olmayan `end_key` qaydasına uyğun olaraq `[b'y']` qaytarır.
- `KeyPrefix`: daxili yığımda saxlanılan fiziki açar prefiksi (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` və `range` metodlarını təqdim edir.
- `RootScope`: TiKV klaster səviyyəli kök təcrid sahəsi; `Default` (`"anydb"`), `Named` (`named` konstruktoru ilə yaradılır, boş olmaması və `'/'` ehtiva etməməsi yoxlanılır) və `Id(KeyspaceId)` variantlarını əhatə edir.

### Ədədlər və tiplər

- `PgNumeric`: sonlu onluq ədədlər, `NaN`, `Infinity` və `-Infinity`; sıralama PostgreSQL qaydalarına uyğundur; ayırdetməni, formatlaşdırmanı və sıfırdan yarımmesafəli yuvarlaqlaşdırmanı dəstəkləyir.
- `SqlType`: PostgreSQL 19-un daxili tipləri, işarəsiz və geniş genişlikli genişləndirilmiş tiplər (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), həmçinin MariaDB və Oracle-ın `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` tipləri; `oid` / `from_oid` ikili əks-mappinqi mövcuddur, genişləndirilmiş tiplər üçün massiv OID-lərinin birbaşa və əks mappinqi də təmin olunur.
- `OidMap`: PostgreSQL-in yerli OID-ləri və sabit genişləndirmə intervalı `EXT_BASE`.

### Məlumat modeli

- `Datum<'a>`: mətni, bayt ardıcıllığını və ədədləri borc götürərək sıfır köçürmə ilə ayırdedir; ayrıca `Date` (Unix epokasından sayılan günlər), `Time` / `TimeTz` (mikrosekundlar), `Interval`, `Vector`, `Oid` və `Jsonb` tipləri var.
- `OwnedDatum`: mətni, bayt ardıcıllığını və vektorları mülkiyyətində saxlayır, ayrıca `Datum` kimi yenidən borc verilə bilər.
- `PgInterval`: PostgreSQL `interval` tipinin ay, gün və mikrosekunddan ibarət üç hissəli təsviri; ay və gün sabit müddət deyil, kalender ölçüləridir.
- `RowSlice<'a>`: `SmallVec` daxilində 16 dəyərin inteqrasiya olunduğu satır.
- `BatchChunk`: Sabit enli sütun buferi, boş dəyər bitmapi və `SelVec` aktiv satır seçimi; `SelVec` tam seçimi və bit maskasını dəstəkləyir.

### Vaxt aşımı

- `TimeoutKind`: Sorğu, əməliyyat, əməliyyat daxilində fasilə, kilid gözləntisi və sessiya fasiləsi olmaqla beş növ vaxt aşımı; `sqlstate` və `message` PostgreSQL 19-un SQLSTATE və orijinal mətninə uyğundur, `is_fatal` isə `ERROR` ilə `FATAL` arasında fərq qoyur.
- `TimeoutCeiling`: Kirayəçi, verilənlər bazası və ya rol səviyyələrindən hər hansı birində tətbiq olunan sərt yuxarı hədd; `strict_multi_tenant` çoxkirayəli təcrid üçün standart dəyəri təyin edir; `0` həmin səviyyədə heç bir məhdudiyyətin olmadığını bildirir. `validate_child` ana səviyyədən daha geniş olan alt səviyyə konfiqurasiyalarını rədd edir, `validate_explicit_set` ana səviyyə sıfırdan fərqli olduqda həm həddi aşan dəyərləri, həm də açıq şəkildə təyin edilmiş `0`-ı rədd edir (əvəzinə `RESET` vasitəsilə irsiliyə keçir), `clamp_to` isə iş zamanı mövcud konfiqurasiyanı ana səviyyəyə uyğun daraldır.
- `TimeoutCfg`: Sessiyanın tələb etdiyi vaxt aşımı dəyəri; `0` tələbin edilmədiyini bildirir və sıfırdan fərqli heç bir yuxarı həddi keçə bilməz.
- `EffectiveTimeout`: `resolve` sessiya tələbini və kirayəçi, verilənlər bazası, rol səviyyələrindən dördündəki ən kiçik sıfırdan fərqli dəyəri götürür; `lock_ttl_cap_ms` yalnız son üç səviyyə tərəfindən müəyyən edilir və proses səviyyəsində ümumi yuxarı hədd mövcud deyil.
- `resolve_conn_limit`: Kirayəçi, verilənlər bazası və rol səviyyələrindən ən kiçik etibarlı bağlantı limitini götürür; `0` və mənfi qiymətlər həmin səviyyədə məhdudiyyət olmadığını və ya irsiliyi bildirir, üç səviyyənin heç birində məhdudiyyət təyin edilmədikdə `0` qaytarılır.
- `TimeoutBudget`: Sorğu, əməliyyat və kilid üçün üç `Instant` bitiş vaxtı; `effective_deadline`, `remaining_ms`, `remaining_dur` və `expired_kind` metodlarını təqdim edir; bərabərlik halında kilid üstünlük qazanır, əməliyyat vaxt aşımı isə `FATAL` üstünlüyünə görə daha əvvəl bildirilir.

### Xətalar və alətlər

- `Error`: Təsnif edilmiş xətalar; `sqlstate` PostgreSQL SQLSTATE-ə uyğunlaşdırılır, `is_retryable` təkrar cəhd oluna bilən ziddiyyətləri işarələyir, `to_pg_diag` isə onlayn diaqnostikaya çevirir.
- `PgDiag`: PostgreSQL v3 `ErrorResponse`-un `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` sahələrini uyğunlaşdırır; `with_detail`, `with_hint`, `with_position`, `with_object` və tez-tez rast gəlinən xətalar üçün konstruktör təqdim edir.
- `pg_err`: `tool/pgErrSync.js` tərəfindən PostgreSQL 19-dan yaradılmış 269 SQLSTATE sabiti və 3603 xəta şablonu; `lookup_errmsg_sqlstate` mesajı literal parçaya görə uyğunlaşdıraraq SQLSTATE qaytarır.
- `Result<T>`: Daim `Error` istifadə edən nəticənin taksonomik adı.
- `crc32`, `now_us`: Yoxlama qeydləri və mikrosekund dəqiqliyində xüsusilə qısa intervallı saat.
