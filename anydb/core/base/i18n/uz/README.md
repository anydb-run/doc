# anydb_base

anydb ning barcha qatlamlarida umumiy asosiy turlar: tashkilot va obyekt identifikatorlari, imtiyoz bitlari, kalit diapazonlari, versiya markalari, PostgreSQL sonli qiymatlar, nol nusxali `Datum`, kolonkali mikro-batchlar va birlashtirilgan xatolar.

U faqat `anydb_int` ga bogʻliq va I/O amallarini bajarmaydi. Yuqori qatlamlar undan tashkilot izolyatsiyasini, kalitlar makoni chegaralarini, tarmoq turlarini va nosozlik semantikasini tavsiflash uchun foydalanadi.

`OwnedDatum`, `SqlDecimal` va vaqt markasi turlari SQL mexanizmi, `core/tuple` qator kodlashi va `kv/tikv` dekodlash yoʻli tomonidan bir vaqtda ishlatiladi. Shu sababli yuqori aniqlikdagi oʻnlik kasr va vaqt bogʻliqliklari kryt darajasida umumiy qoladi va SQL dialektlari boʻyicha xususiyatlarga ajratilmaydi.

## Foydalanish

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Tashkilot 0 tizim katalogi uchun ajratilgan; biznes tashkilotlari nolga teng boʻlmasligi kerak.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Yarmocha interval [prefix, strinc(prefix)); barcha 0xFF prefiksi kalitlar makonining oxirigacha choʻziladi.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL sonli qiymati NaN va musbat/menfiy cheksizlikni qoʻllab-quvvatlaydi.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolonkali mikro-batchlar oʻzgarmas kenglikdagi kolonkalarni saqlaydi va nulllarni qayd etish uchun alohida bitmapdan foydalanadi.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfeys

### Shaxs va imtiyozlar

- `OrgId`: `u64` tashkilot identifikatori; `SYS` 0 ga teng va tizim katalogi uchun ajratilgan. `check_user` tizim tashkilotini rad etadi.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: to'rt darajali nomlar makoni va katalog obyektlari identifikatorlari (`ScopeId` Mode A umumiy shablonlari uchun asosiy izolyatsiyani ta'minlaydi; `ColId` ham Fory Tag ID vazifasini bajaradi).
- `RoleScope`: rolning ma'muriy doirasi — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. U butun repozitoriy bo'ylab yagona ta'rif hisoblanadi; `to_u8` / `from_u8` metama'lumotlarni kodlash va dekodlash uchun taqdim etilgan.
- `StorageEpoch`: saqlash generatsiyasi. `advance` O(1) kesish va eskirgan vazifalarni ajratish uchun ishlatiladi.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` va `MAINTAIN` imtiyozlari uchun bitlar; bit darajasidagi amallar va `ALL` kombinatsiyasini qo'llab-quvvatlaydi.

### Saqlash qatlamlari

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; issiq yo'l standart ravishda `Hot` bo'ladi.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy` uchun qatlamlash va yozish siyosati; `HOT_ONLY` sifir qo'shimcha xarajatli standartdir; `is_hot_only` va `allows_write` — `const fn`; `Cold` yoki `ReadOnly` ikkalasi ham yozishlarni rad etadi.

### Kalit diapazonlari

- `KeyBound`: uchta chegara turi — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: yarim ochiq interval `[begin, end)`; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` va `fingerprint` funksiyalari mavjud.
- `strinc`: prefiksning darhol keyingisi; bo'sh prefiks yoki butunlay `0xFF` dan iborat prefiks uchun `None` qaytaradi.

### Versiya va kalitlar fazosi

- `Tso`: TiKV PD tomonidan ajratilgan 64-bit monotonik vaqt orakuli (46 ta yuqori tartibli fizik millisekund biti + 18 ta past tartibli mantiqiy hisoblagich biti); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` funksiyalari mavjud.
- `KeyspaceId`: TiKV API v2 uchun 24-bit klaster kalitlar fazosi ID'ini tekshiradi (yuqori chegara `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` 4 bayt `[b'x', b2, b1, b0]` chiqaradi; `api_v2_upper_bound` eksklyuziv yuqori chegarani beradi, TiKVning bo'sh bo'lmagan `end_key` qoidasiga mos keladigan oxirgi kalitlar fazosi uchun `[b'y']` qaytaradi.
- `KeyPrefix`: ichki stekdagi fizik kalit prefiksi (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` va `range` funksiyalari mavjud.
- `RootScope`: TiKV klaster darajasidagi root izolyatsiya doirasi; `Default` (`"anydb"`), `Named` (`named` orqali yaratiladi; bo'sh emasligi va `'/'` belgisizligi tekshiriladi) va `Id(KeyspaceId)` variantlarini o'z ichiga oladi.

### Sonli qiymatlar va turlar

- `PgNumeric`: cheklangan o'nli sonlar, shuningdek `NaN`, `Infinity`, `-Infinity`; tartiblash PostgreSQL qoidalari asosida amalga oshiriladi; tahlil qilish, formatlash va noldan uzoqlashuvchi yarim yuvarilishni qo'llab-quvvatlaydi.
- `SqlType`: PostgreSQL 19 ichki turlari, ishorasiz va kengaytirilgan turlar (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), shuningdek MariaDB va Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` turlari; `oid` / `from_oid` ikki tomonlama, kengaytirilgan turlar esa oldinga/teskari massiv-OID moslamalarini ham o'z ichiga oladi.
- `OidMap`: PostgreSQL native OID va muntazam kengaytma diapazoni `EXT_BASE`.

### Ma'lumotlar modeli

- `Datum<'a>`: nusxasiz dekodlash uchun matn, baytliq satrlar va sonli qiymatlarni qarzga oladi; `Date` (Unix epochdan boshlab kunlar), `Time` / `TimeTz` (mikrosekundlar), `Interval`, `Vector`, `Oid` va `Jsonb` variantlarini ham o'z ichiga oladi.
- `OwnedDatum`: matn, baytliq satrlar va vektorlarning egasi bo'ladi va `Datum` sifatida qayta qarzga olinishi mumkin.
- `PgInterval`: PostgreSQL `interval` turlari uch komponentli tasviri — oy, kun va mikrosekund; bunda oy va kunlar aniq davomiylik emas, balki kalendar asosidagi miqdorlardir.
- `RowSlice<'a>`: `SmallVec` ichida 16 ta qiymatni yozib oladigan satr.
- `BatchChunk`: Oʻzgarmaydigan kenglikdagi ustun buferi, null-bit kartasi va faol satrlarni tanlash uchun `SelVec`; `SelVec` barchasini tanlash va bitli maskani qoʻllab-quvvatlaydi.

### Vaqt cheklovi

- `TimeoutKind`: Vaqt cheklovining besh turi — bayonot, tranzaksiya, tranzaksiyada befaollik, qulf kutish va sessiya befaolligi. `sqlstate` va `message` PostgreSQL 19'dagi SQLSTATE hamda asl xabar matniga mos keladi; `is_fatal` esa `ERROR`ni `FATAL`dan ajratadi.
- `TimeoutCeiling`: Tashkilot, ma'lumotlar bazasi yoki rol darajasida belgilanadigan qat'iy yuqori chegaradir. `strict_multi_org` ko'p tashkilotli izolyatsiya uchun standart qiymatni ta'minlaydi; `0` ushbu darajada cheklov yo'qligini anglatadi. `validate_child` ota darajadagidan bo'shroq farzand darajasi sozlamasini rad etadi; `validate_explicit_set` ham chegaradan tashqaridagi qiymatlarni, ham ota daraja noldan farqli bo'lganda aniq belgilangan `0`ni rad etadi (uning o'rniga meros olish uchun `RESET`dan foydalaning); `clamp_to` amaldagi sozlamalarni ish vaqtida ota daraja chegarasiga mos ravishda qattiqroq qiladi.
- `TimeoutCfg`: Sessiya tomonidan so'ralgan vaqt cheklovi qiymati; `0` so'rov yuborilmaganini va noldan farqli har qanday yuqori chegaradan o'tib ketib bo'lmasligini anglatadi.
- `EffectiveTimeout`: `resolve` sessiya so'rovi, tashkilot, ma'lumotlar bazasi va rol darajalaridagi to'rtta qatlamdan eng kichik noldan farqli qiymatni tanlaydi; `lock_ttl_cap_ms` faqat so'nggi uch qatlam asosida belgilanadi va jarayon darajasidagi umumiy cheklov mavjud emas.
- `resolve_conn_limit`: Tashkilot, ma'lumotlar bazasi va rol darajalaridagi eng kichik samarali ulanish cheklovini tanlaydi; `0` yoki manfiy qiymat ushbu qatlamda cheklov yo'qligini yoki meros olinishini anglatadi. Agar uch qatlamning hech biri cheklov belgilamagan bo'lsa, `0` qaytariladi.
- `TimeoutBudget`: Bayonotlar, tranzaksiyalar va qulflar uchun uchta `Instant` muddat to'plami; `effective_deadline`, `remaining_ms`, `remaining_dur` va `expired_kind`ni taqdim etadi. Qiymatlar teng bo'lsa, qulf vaqt cheklovlari ustunlik qiladi; tranzaksiya vaqt cheklovlari birinchi bo'lib namoyon etiladi, chunki ular `FATAL` hisoblanadi.

### Xatolar va yordamchi vositalar

- `Error`: Turlarga ajratilgan xatolar. `sqlstate` PostgreSQL SQLSTATE'iga mos keladi, `is_retryable` qayta urinish mumkin bo'lgan ziddiyatlarni belgilaydi, `to_pg_diag` esa xatoni tarmoq orqali uzatiladigan diagnostikaga aylantiradi.
- `PgDiag`: PostgreSQL v3 `ErrorResponse`ining `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` maydonlarini aks ettiradi; `with_detail`, `with_hint`, `with_position`, `with_object` metodlari hamda ko'p uchraydigan xato holatlari uchun konstruktirlarni taqdim etadi.
- `pg_err`: PostgreSQL 19 dan `tool/pgErrSync.js` yordamida yaratilgan 269 ta SQLSTATE konstantasi va 3,603 ta xato xabari shabloni; `lookup_errmsg_sqlstate` xabarlarini so'zma-so'z fragmentlar orqali moslashtiradi va SQLSTATE qiymatini qaytaradi.
- `Result<T>`: Natija aliasi, har doim `Error` dan foydalanadigan.
- `crc32`, `now_us`: Rasmlar uchun kontrol summalar va mikrosuniyi aniqlikdagi katta donadorlikka ega soat.
