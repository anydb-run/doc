# anydb_base

anydb-in bütün qatları üçün ortaq əsas tiplər: təşkilat və obyekt identifikatorları, icazə bitləri, açar diapazonları, versiya zaman damğaları, PostgreSQL ədədi tipləri, sıfır köçürməli `Datum`, sütunlu mikro paketlər və vahid xəta mexanizmi.

Bu modul yalnız `anydb_int`-dən asılıdır və heç bir I/O əməliyyatı həyata keçirmir. Üst qat modulları ondan təşkilat təcridini, açar fəzası sərhədlərini, şəbəkə ötürmə tiplərini və uğursuzluq semantikasını təsvir etmək üçün istifadə edir.

`OwnedDatum`, `SqlDecimal` və zaman damğası tiplərindən SQL mühərriki, `core/tuple` sətir kodlaşdırması və `kv/tikv` ayırdetmə yolları eyni anda istifadə edir. Buna görə də yüksək dəqiqlikli onluq saylarla və zamanla bağlı asılılıqlar crate səviyyəsində ortaq saxlanılır və SQL dialektlərinə görə müxtəlif xüsusiyyətlərə bölünmür.

## Sorğuya görə CPU-nu hesablamaq

`cpu::CpuMeter` asinkron tapşırıqlar başladılarkən və başa çatdıqda axının CPU saatını oxuyur. Şəbəkə və kilidlər üzrə gözləmə müddəti hesaba alınmır. İdarə olunan xidmətlərin standart qrupu üçün bir dəfəlik CPU limiti 1 saniyədir.

`UsageSlice` iş nüvəsinin toplayıcıya təqdim etdiyi sabit 128 baytlıq qeyddir. `user_id` autentifikasiya zamanı sabit qalan verilənlər bazası istifadəçi nömrəsidir; sıfır heç bir istifadəçiyə aid olmadığını göstərir. `cpu_ns` axının CPU nanosekundlarını saxlayır və istifadəçilər üzrə cəmləndikdən sonra çevrilir. Giriş etmiş rollar və mikrosekundla ölçülən diaqnostik sayımlar hesablama daxil edilmir.

## İstifadə nümunəsi

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // 0 təşkilatı sistem kataloqu üçün saxlanılır; biznes təşkilatları sıfırdan fərqli olmalıdır.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Solu qapalı, sağı açıq [prefix, strinc(prefix)) aralığı; tam 0xFF prefiksi açar fəzasının sonunadək genişləndirilə bilər.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL ədədi tipləri NaN, həmçinin müsbət və mənfi sonsuzluğu dəstəkləyir.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Sütunlu mikro paketlər sabit enli sütunları saxlayır və boş dəyərləri ayrıca bitmap vasitəsilə qeyd edir.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Arayüz

### Şəxsiyyət və icazələr

- `OrgId`: `u64` tipində təşkilat identifikatoru; `SYS` 0-a uyğundur və sistem kataloqu üçün saxlanılır. `check_user` sistem təşkilatını rədd edir.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: dörd səviyyəli ad fəzası və kataloq obyektlərinin identifikatorları.
- `RoleScope`: rolun idarəetmə əhatə dairəsi — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Bu tərif bütün kod bazasında yeganədir; metadatanın kodlaşdırılması və ayırdetməsi üçün `to_u8` / `from_u8` metodları təqdim olunur.
- `StorageEpoch`: yaddaş nəsli. `advance` O(1) kəsməni həyata keçirmək və müddəti keçmiş tapşırıqları təcrid etmək üçün istifadə olunur.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` və `MAINTAIN` icazələrinə uyğun bitlər; bit üzrə əməliyyatları və `ALL` kombinasiyasını dəstəkləyir.

### Saxlama qatlaşdırması

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; isti yolun standart dəyəri `Hot`-dur.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy` üçün səviyyəli və yazma siyasəti; `HOT_ONLY` sıfır əlavə xərcə malik standart dəyərdir; `is_hot_only` və `allows_write` `const fn` funksiyalarıdır; `Cold` və ya `ReadOnly` hər ikisi yazma əməliyyatlarını rədd edir.

### Açar diapazonları

- `KeyBound`: üç növ son nöqtə — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: `[begin, end)` yarımaçıq aralığı; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` və `fingerprint` metodlarını təqdim edir.
- `strinc`: prefiksin birbaşa sonrakı dəyəri; boş prefiks və ya tam `0xFF` prefiksi `None` qaytarır.

### Versiya və açar fəzası

- `Tso`: TiKV PD tərəfindən ayrılan 64 bitlik monoton artan zaman damğası generatoru (46 bit yüksək sıralı fiziki millisaniyə + 18 bit aşağı sıralı məntiqi sayğac); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` metodlarını təqdim edir.
- `KeyspaceId`: TiKV API v2 üçün yoxlanılan 24 bitlik klaster açar fəzası ID-si (yuxarı sərhəd `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` 4 baytlıq `[b'x', b2, b1, b0]` çıxışı verir; `api_v2_upper_bound` eksklüziv yuxarı sərhədi qaytarır, son açar fəzası isə TiKV-nin boş olmayan `end_key` qaydasına uyğun olaraq `[b'y']` qaytarır.
- `KeyPrefix`: yığımda daxili fiziki açar prefiksi (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` və `range` metodlarını təqdim edir.
- `RootScope`: TiKV klaster səviyyəli kök təcrid sahəsi; `Default` (`"anydb"`), `Named` (`named` vasitəsilə yaradılır; boş olmaması və `'/'` ehtiva etməməsi yoxlanılır) və `Id(KeyspaceId)` variantlarını əhatə edir.

### Rəqəmi və tiplər

- `PgNumeric`: sonlu onluq saylar, həmçinin `NaN`, `Infinity` və `-Infinity`; sıralama PostgreSQL qaydalarına uyğundur; ayırdetməni, formatlaşdırmanı və sıfırdan yarımmesafəli yuvarlaqlaşdırmanı dəstəkləyir.
- `SqlType`: PostgreSQL 19 daxili tipləri, işarəsiz və genişləndirilmiş geniş tiplər (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), eləcə də MariaDB və Oracle-ın `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` tipləri; `oid` / `from_oid` ikili çevirməni dəstəkləyir, genişləndirilmiş tiplər həmçinin birbaşa və tərs massiv OID xəritələrini daşıyır.
- `OidMap`: PostgreSQL-in yerli OID-ləri və sabit genişləndirmə diapazonu `EXT_BASE`.

### Məlumat modeli

- `Datum<'a>`: mətn, bayt ardıcıllığı və ədədlərdən sıfır köçürməli deserializasiya; həmçinin `Date` (Unix dövründən bəri gün sayı), `Time` / `TimeTz` (mikrosekund), `Interval`, `Vector`, `Oid` və `Jsonb`.
- `OwnedDatum`: mətn, bayt ardıcıllığı və vektorlara malikdir, onları yenidən `Datum` kimi ödənə bilər.
- Ay, gün və mikrosekund olmaqla üç komponentdən ibarət PostgreSQL `interval` tipi; burada ay və gün sabit müddətli ədədi qiymətlər deyil, təqvim əsaslı zaman kəmiyyətləridir.
- Bir `SmallVec` daxilində 16 dəyəri birbaşa daxili yerləşdirən sətir strukturu.
- Sabit enli sütun buferi, boşluq bit kartı və aktiv sətirlərin seçimi üçün `SelVec` daxildir; `SelVec` tam seçimi və bit maskasını dəstəkləyir.

### Vaxt aşımı

- Beş vaxt bitimi kateqoriyası — ifadə, əməliyyat, əməliyyat daxilində fasilə, kilid gözləntisi və sessiya fasiləsi. `sqlstate` və `message` PostgreSQL 19-un SQLSTATE və ilkin mesaj mətninə uyğundur; `is_fatal` `ERROR` ilə `FATAL` arasında fərq qoymaq üçün istifadə olunur.
- Təşkilat, verilənlər bazası və ya rol səviyyəsində tətbiq olunan sərt yuxarı hədd. `strict_multi_org` çoxtəşkilatlı təcrid üçün standart dəyər təmin edir; `0` həmin səviyyədə məhdudiyyətin olmadığını bildirir. `validate_child` valideyn səviyyəsindən daha yumşaq alt səviyyə quruluşlarını rədd edir; `validate_explicit_set` diapazonu aşan qiymətləri və valideyn sıfırdan fərqli olduqda açıq şəkildə təyin edilmiş `0`-ı rədd edir (miras almaq üçün `RESET` istifadə edin); `clamp_to` isə iş zamanı mövcud quruluşu valideynin yuxarı həddinə uyğun şəkildə sərtləşdirir.
- Sessiyanın tələb etdiyi vaxt bitimi qiyməti; `0` heç nə tələb edilmədiyini və sıfırdan fərqli heç bir yuxarı həddin keçilməyəcəyini bildirir.
- `resolve` sessiya tələbi, təşkilat, verilənlər bazası və rol olmaqla dörd səviyyə arasından ən kiçik sıfırdan fərqli qiyməti seçir; `lock_ttl_cap_ms` yalnız son üç səviyyə ilə müəyyən edilir və proses səviyyəsində ümumi yuxarı hədd qoyulmur.
- `resolve_conn_limit`: təşkilat, verilənlər bazası və rol səviyyələrindən ən kiçik etibarlı bağlantı sayı yuxarı həddini seçir; `0` və ya mənfi qiymət həmin səviyyədə məhdudiyyətin olmadığını və ya yuxarı səviyyədən irasi alındığını bildirir. Hər üç səviyyədə məhdudiyyət təyin edilməyibsə, `0` qaytarılır.
- İfadə, əməliyyat və kilid üçün üç `Instant` bitiş vaxtını ehtiva edir; `effective_deadline`, `remaining_ms`, `remaining_dur` və `expired_kind` təqdim edir. Eyni anda düşdükdə kilid vaxt bitimi üstünlük qazanır; əməliyyat vaxt bitimi isə ilk tetiklənir, çünki səviyyəsi `FATAL`-dır.

### Xətalar və köməkçi alətlər

- Səhv təsnifatı. `sqlstate` PostgreSQL SQLSTATE-ə uyğundur, `is_retryable` təkrar cəhd edilə bilən ziddiyyətləri işarələyir, `to_pg_diag` isə onları şəbəkə ötürülməsi diaqnostik məlumatlarına çevirir.
- PostgreSQL v3 `ErrorResponse`-undakı `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` sahələrini xəritələyir; `with_detail`, `with_hint`, `with_position`, `with_object` və geniş yayılmış səhv ssenariləri üçün konstrukturlar təqdim edir.
- `pg_err`: `tool/pgErrSync.js` vasitəsilə PostgreSQL 19-dan yaradılmış 269 SQLSTATE sabiti və 3,603 səhv mesajı şablonu; `lookup_errmsg_sqlstate` mesajları hərfi parçalarla uyğunlaşdıraraq SQLSTATE qaytarır.
- `Result<T>`: həmişə `Error` istifadə edən nəticə tak adı.
- `crc32`, `now_us`: yoxlama cəmi və mikrosekund dəqiqliyinə malik kəskin saat qeydləri.
