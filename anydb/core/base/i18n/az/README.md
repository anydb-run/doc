# anydb_base

anydb-nin bütün qatlarında ortaq əsas növlər: org və obyekt identifikatorları, imtiyaz bitləri, açar diapazonları, versiya damğaları, PostgreSQL rəqəmi, sıfır-koopiya `Datum`, sütunlu mikro-partiyalar və birləşdirilmiş xəta tipləri.

Yalnız `anydb_int`-dən asılıdır və heç bir I/O aparmır. Yuxarı qatlar onu org təcridi, açar məkanının sərhədləri, sim növü və uğursuzluq semantikasını təsvir etmək üçün istifadə edir.

`OwnedDatum`, `SqlDecimal` və zaman damğası növləri SQL mühərriki, `core/tuple` sətir kodlaşdırması və `kv/tikv` dekodlama yolu tərəfindən eyni vaxtda istifadə olunur. Yüksək dəqiqlikli onluq və zaman asılılıqları buna görə də krate səviyyəsində ortaq qalır və SQL dialektləri üzrə xüsusiyyətlərə bölünmür.

## İstifadə

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 sistem kataloqu üçün ayrılmışdır; biznes orgları sıfırdan fərqli olmalıdır.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Yarı-açıq interval [prefix, strinc(prefix)); bütün 0xFF prefiksi açar məkanının sonuna qədər uzanır.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL rəqəmi NaN və müsbət/mənfi sonsuzluğu dəstəkləyir.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Sütunlu mikro-partiyalar sabit enli sütunları saxlayır və null-ları qeyd etmək üçün ayrıca bitmap istifadə edir.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Arayüz

### Kimlik və İmtiyazlar

- `OrgId`: `u64` org identifikatoru; `SYS` 0-dır və sistem kataloqu üçün ayrılmışdır. `check_user` sistem orgunu rədd edir.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: dörd səviyyəli ad fəzası və kataloq obyekt identifikatorları (`ScopeId` Mode A ortaq şablonları üçün əsas təcrid təmin edir; `ColId` həmçinin Fory Tag ID kimi xidmət edir).
- `RoleScope`: rolun idarəetmə dərinliyi — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Bütün repozitoriya üzrə yeganə tərifdir; `to_u8` / `from_u8` meta məlumatın kodlaşdırılması və dekodlanması üçün təmin olunur.
- `StorageEpoch`: saxlama nəsli. `advance` O(1) kəsilmə və köhnə tapşırıqların təcridi üçün istifadə olunur.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` və `MAINTAIN` üçün imtiyaz bitləri, bitviş əməliyyatları və `ALL` kombinasiyası dəstəyi ilə.

### Saxlama qatlaşdırması

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; isti yol üçün standart dəyər `Hot`-dur.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy` üçün qatlaşma və yazma siyasəti; `HOT_ONLY` sıfır xərclə standart dəyəridir; `is_hot_only` və `allows_write` `const fn`-dir; `Cold` və ya `ReadOnly` hər ikisi yazmaları rədd edir.

### Açar aralıqları

- `KeyBound`: üç son nöqtə tipi — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: yarım-açıq interval `[begin, end)`; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` və `fingerprint` təmin edir.
- `strinc`: prefiksin dərhal sonrakısı; boş prefiks və ya bütün `0xFF` prefiksi üçün `None` qaytarır.

### Versiya və açar fəzası

- `Tso`: TiKV PD tərəfindən ayrılan 64-bit monoton Timestamp Oracle (46 yüksək tərtibli fiziki millisaniyə biti + 18 aşağı tərtibli məntiqli sayğac biti); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` təmin edir.
- `KeyspaceId`: TiKV API v2 üçün 24-bit klaster açar fəzası ID-ni təsdiqləyir (yuxkı sərhəd `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` 4 bayt `[b'x', b2, b1, b0]` çıxarır; `api_v2_upper_bound` xaric edən yuxkı sərhədi verir, son açar fəzası üçün TiKV-in boş olmayan `end_key` qaydasına uyğun gəlməsi məqsədilə `[b'y']` qaytarır.
- `KeyPrefix`: daxili yığındakı fiziki açar prefiksi (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` və `range` təmin edir.
- `RootScope`: TiKV klaster səviyyəsində kök izolasiya məhdudiyyəti; `Default` (`"anydb"`), `Named` (`named` vasitəsilə yaradılır; boş olmadığı və `'/'` ehtiva etmədiyi yoxlanılır) və `Id(KeyspaceId)` daxildir.

### Rəqəmi və tiplər

- `PgNumeric`: sonlu onluq ədədlər, əlavə olaraq `NaN`, `Infinity`, `-Infinity`; sıralandırma PostgreSQL-dən izləyir; təhlil, qeyd etmə və sıfırdan uzağa yarım yaxınlashdırma dəstəklənir.
- `SqlType`: PostgreSQL 19 daxili tipləri, işarəsiz və geniş genişləndirilmiş tiplər (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), əlavə olaraq MariaDB və Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` iki istiqamətlidir və genişləndirilmiş tiplər həmçinin gözlə/geri massiv-OID əks etdirmələrini daşıyır.
- `OidMap`: PostgreSQL yerli OID və sabit genişləndirmə diapazonu `EXT_BASE`.

### Məlumat modeli

- `Datum<'a>`: sıfır kopyalaşma dekodlama üçün mətni, bayt zəncirlərini və rəqəmi qiymətləri borrows (istiqraz) edirlər; əlavə olaraq `Date` (Unix epoxu günündən bəri keçən günlər), `Time` / `TimeTz` (mikrosaniyə), `Interval`, `Vector`, `Oid` və `Jsonb` daxildir.
- `OwnedDatum`: mətni, bayt zəncirlərini və vektorları sahiblik edir və `Datum` kimi yenidən borrows (istiqraz) edilə bilər.
- `PgInterval`: PostgreSQL `interval` növünün aylar, günlər və mikrosekundlar üzrə üçkomponentli təsviri; burada aylar və günlər sabit müddətlər deyil, təqvim əsaslı kəmiyyətlərdir.
- `RowSlice<'a>`: `SmallVec` daxilində 16 dəyəri satır içində yerləşdirən satır.
- `BatchChunk`: Sabit enli sütun buferi, null bitmap və aktiv satırların seçimi üçün `SelVec`; `SelVec` hamısını seçmə və bit maskası funksiyalarını dəstəkləyir.

### Vaxt aşımı

- `TimeoutKind`: Beş vaxt aşımı kateqoriyası — ifadə, əməliyyat, əməliyyat daxilində fəaliyyətsizlik, kilidlənmə gözləntisi və sessiyanın fəaliyyətsizliyi. `sqlstate` və `message` PostgreSQL 19-un SQLSTATE və ilkin mesaj mətninə uyğun gəlir; `is_fatal` isə `ERROR` ilə `FATAL` arasındakı fərqi müəyyənləşdirir.
- `TimeoutCeiling`: Qurum, verilənlər bazası və ya rol səviyyəsində tətbiq olunan sərt yuxarı hədd. `strict_multi_org` çoxqurumlu təcrid üçün standart dəyəri təmin edir; `0` həmin səviyyədə heç bir məhdudiyyətin olmadığını bildirir. `validate_child` ana səviyyədəkindən daha yumşaq olan alt səviyyə tənzimləməsini rədd edir; `validate_explicit_set` həm diapazon xaricindəki dəyərləri, həm də ana səviyyə sıfırdan fərqli olduqda açıq şəkildə təyin edilmiş `0` dəyərini rədd edir (əvəzinə miras almaq üçün `RESET` istifadə edin); `clamp_to` mövcud tənzimləmələri iş zamanı ana səviyyənin yuxarı həddinə uyğun şəkildə sərtləşdirir.
- `TimeoutCfg`: Sessiyanın tələb etdiyi vaxt aşımı dəyəri; `0` tələb edilmədiyini və sıfırdan fərqli heç bir yuxarı həddi keçə bilmədiyini bildirir.
- `EffectiveTimeout`: `resolve` sessiya tələbi, qurum, verilənlər bazası və rol olmaqla dörd səviyyə üzrə ən kiçik sıfırdan fərqli dəyəri seçir; `lock_ttl_cap_ms` yalnız son üç səviyyə ilə müəyyənləşir və proses səviyyəsində ümumi yuxarı hədd tətbiq edilmir.
- `resolve_conn_limit`: Qurum, verilənlər bazası və rol səviyyələrindəki ən kiçik effektiv əlaqə limitini seçir; `0` və ya mənfi dəyər həmin səviyyədə məhdudiyyətin olmadığını və ya miras alınacağını bildirir. Üç səviyyənin heç biri limit təyin etmədisə, `0` qaytarılır.
- `TimeoutBudget`: İfadələr, əməliyyatlar və kilidlər üçün üç `Instant` son müddət dəsti; `effective_deadline`, `remaining_ms`, `remaining_dur` və `expired_kind` məlumatlarını təqdim edir. Dəyərlər bərabər olduqda kilidlənmə vaxt aşımı üstünlük qazanır; əməliyyat vaxt aşımı isə `FATAL` olduğuna görə ilk olaraq üzə çıxarılır.

### Xətalar və köməkçi alətlər

- `Error`: Kateqoriyalara bölünmüş xətalar. `sqlstate` PostgreSQL SQLSTATE-ə uyğun gəlir, `is_retryable` təkrar cəhd edilə bilən ziddiyyətləri işarələyir, `to_pg_diag` isə xətanı şəbəkə üzərində ötürülən diaqnostikaya çevirir.
- `PgDiag`: PostgreSQL v3 `ErrorResponse` strukturu daxilindəki `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` sahələrini əks etdirir; `with_detail`, `with_hint`, `with_position`, `with_object` metodlarını və geniş yayılmış xəta halları üçün konstrukturları təmin edir.
- `pg_err`: 269 SQLSTATE sabiti və `tool/pgErrSync.js` vasitəsilə PostgreSQL 19-dan yaradılmış 3,603 xəta mesajı şablonu; `lookup_errmsg_sqlstate` mesajları literal fraqmentlərə görə uyğunlaşdırır və SQLSTATE-i qaytarır.
- `Result<T>`: Həmişə `Error`-dan istifadə edən nəticə aliası.
- `crc32`, `now_us`: Rekord yoxlama toplarını və mikrosekund ayırdetməsi olan qaba dənəcərli saatı qeydə alır.
