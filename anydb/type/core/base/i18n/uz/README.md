# anydb_base

anydb qatlamlari uchun umumiy asosiy turlar: tashkilot va obyektni aniqlash kodlari, huquq bitlari, kalit diapazoni, versiya peshoʻnglari, PostgreSQL son turlari, nusxalasiz `Datum`, ustunli mikro-partiyalar hamda bitta xato tizimi.

Ushbu modul faqat `anydb_int` ga bogʻliq, I/O amallar oʻz ichiga olmaydi. Yuqori qatlamlar uni tashkiliy ajratish, kalit fazosi chegaralari, tarmoq uzatish turlari va xato semantikalarini tasviflash uchun ishlatadi.

`OwnedDatum`, `SqlDecimal` va peshoʻng turlari SQL dvigateli, `core/tuple` qator kodlash hamda `kv/tikv` dekodlash yoʻllari tomonidan bir vaqtda ishlatiladi. Shuning uchun yuqori aniqlikdagi onalik kasrlar va vaqtdan bogʻliq boʻlgan bogʻliqliklar crate darajasida umumiy holda saqlanadi va SQL dialektlari boʻyicha alohida xususiyatlarga boʻlinmaydi.

## Soʻrov boʻyicha oʻlchanadigan CPU

`cpu::CpuMeter` asinxron vazifa boshlanishi va tugashida oqim CPU soatini oʻqiydi. Tarmoq va qulflarni kutish uchun toʻxtatilgan vaqt hisobga olinmaydi. Boshqariluvchi xizmatlarning standart guruhida bir marta CPU cheklovi 1 soniya.

`UsageSlice` — ish yadrosi toʻplagichga beradigan doimiy 128 baytli yozuv. `user_id` — autifikatsiya paytidagi barqaror bazalar foydalanuvchisi raqami; nol — taqsimotlanmaganini bildiradi. `cpu_ns` oqim CPU nanosikllarini saqlaydi, foydalanuvchi boʻyicha jamlab soʻngra oʻtkaziladi. Kirish rollari va mikrosikllar boʻyicha diagnostik hisoblovchi hisobga olinmaydi.

## Foydalanish namunasi

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Tashkilot 0 tizim kataloglari uchun ajratilgan; biznes tashkilotlari nol boʻlmagan qiymat boʻlishi shart.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Chap toʻliq, oʻng ochiq oraligʻi [prefix, strinc(prefix)); toʻliq 0xFF prefiksi kalit fazosining oxirigacha kengaytirilishi mumkin.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL son turlari NaN hamda musbat va manfiy cheksizlikni qoʻllab-quvvatlaydi.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Ustunli mikro-patalar doimiy kenglikdagi ustunlarni saqlaydi va boʻsh qiymatlarni alohida bitmap orqali yozadi.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfeys

### Identi­fikatsiya va huquqlar

- `OrgId`: `u64` turidagi tashkilotni aniqlash kod; `SYS` 0 ga toʻgʻri keladi, tizim kataloglari uchun ajratilgan. `check_user` tizim tashkilotini rad etadi.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：тўрт даражали номенклатура фазоси ва каталог объектларининг идентификаторлари.
- `RoleScope`: rolnar boshqaruvi doirasi — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Ushbu taʼrif butun kod bazasida bitta; metadatalarni kodlash va dekodlash uchun `to_u8` / `from_u8` usullari taqdim etiladi.
- `StorageEpoch`: saqlash davri. `advance` O(1) kesishni amalga oshirish va muddati oʻtgan vazifalarni ajratish uchun ishlatiladi.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` va `MAINTAIN` ga mos huquq bitlari; bitma-bit amallar hamda `ALL` kombinatsiyasini qoʻllab-quvvatlaydi.

### Saqlash qatlamlari

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; issiq yoʻl uchun standart — `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy` qatlamlash va yozish siyosati; `HOT_ONLY` — nol xarajat standart qiymati; `is_hot_only` va `allows_write` `const fn` sifatida berilgan; `Cold` yoki `ReadOnly` yozishni rad etadi.

### Kalit diapazoni

- `KeyBound`: uch xil chegaraviy nuqta turi — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: yarim ochiq oraligʻi `[begin, end)`; `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` hamda `fingerprint` taqdim etiladi.
- `strinc`: prefiksga bevosita keyingi qiymat; boʻsh prefiks yoki toʻliq `0xFF` prefiks `None` qaytaradi.

### Versiya va kalitlar fazosi

- `Tso`: TiKV PD taqsim qiladigan 64 bitlik monoton oshadigan peshoʻng orakuli (46 bit yuqori fizik millisekund + 18 bit pastki mantiqiy hisoblagich); `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` taqdim etiladi.
- `KeyspaceId`: TiKV API v2 ning 24 bitlik klaster kalit fazosi ID sini (yuqori chegara `MAX_KEYSPACE_ID = 0x00FF_FFFF`) tekshiradi; `api_v2_prefix` 4 bayt `[b'x', b2, b1, b0]` chiqaradi; `api_v2_upper_bound` ekskluziv yuqori chegranı qaytaradi, oxirgi kalit fazosi TiKV boʻsh emas `end_key` qoidasiga muvofiq `[b'y']` qaytaradi.
- `KeyPrefix`: stakda ichki joylangan fizik kalit prefiksi (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` hamda `range` taqdim etiladi.
- `RootScope`: TiKV klaster darajasidagi ildiz ajratish doirasi; ichida `Default` (`"anydb"`), `Named` (`named` orqali tuziladi; boʻsh emasligi va `'/'` ichermasligi tekshiriladi) hamda `Id(KeyspaceId)` bor.

### Sonli qiymatlar va turlar

- `PgNumeric`: cheklangan onalik kasr hamda `NaN`, `Infinity`, `-Infinity`; tartib PostgreSQL ga muvofiq; tahlil, formatlash va yarim noldan uzoqlashtirish uslubidagi toʻgʻrilashni qoʻllab-quvvatlaydi.
- `SqlType`: PostgreSQL 19 ichki turlar, belgisiz va kengaytirilgan turlar (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), shuningdek MariaDB va Oracle ning `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` turlari; `oid` / `from_oid` ikki tomonlama oʻzaro oʻtkazish, kengaytirilgan turlar qoʻshimcha ravon/teskari massiv OID xaritalarini saqlaydi.
- `OidMap`: PostgreSQL nativ OID hamda doimiy kengaytirilgan diapazon `EXT_BASE`.

### Ma'lumotlar modeli

- `Datum<'a>`: matn, baytlar ketma-ketligi va son qiymatlar orqali nusxasiz dekodlashni amalga oshiradi; shuningdek, `Date` (Unix davr boshidan hisoblangan kunlar soni), `Time` / `TimeTz` (mikrosekund), `Interval`, `Vector`, `Oid` va `Jsonb` turlarini ham o'z ichiga oladi.
- `OwnedDatum`: matn, baytlar ketma-ketligi va vektorlarga egalik qiladi hamda ularni `Datum` sifatida qayta qarzga olish imkonini beradi.
- Oy, kun va mikrosekunddan iborat uch komponent orqali ifodalanadigan PostgreSQL `interval` turi; bu yerda oy va kun taqvim asosidagi vaqt miqdori bo'lib, doimiy davr qiymatidan farq qiladi.
- Bitta `SmallVec` ichida 16 ta qiymatni to'g'ridan-to'g'ri kiritilgan qator tuzilmasi.
- Doimiy kenglikdagi ustunlar buferi, bo'sh qiymatlar bit xaritasi va faol qatorlarni tanlash uchun `SelVec` ni o'z ichiga oladi; `SelVec` barchasini tanlash va bitlik maskadan foydalanishni qo'llab-quvvatlaydi.

### Vaqt cheklovi

- Besh xil o'tish muddati toifasi — buyruq, tranzaksiya, tranzaksiya ichidagi befaollik, qulf kutish va sessiya befaolligi. `sqlstate` va `message` PostgreSQL 19 dagi SQLSTATE hamda asl xabar matniga mos keladi; `is_fatal` `ERROR` va `FATAL` xatolarini ajratish uchun ishlatiladi.
- Tashkilot, ma'lumotlar bazasi yoki rol darajasida qo'llanadigan qat'iy yuqori chegara. `strict_multi_org` ko'p tashkilotli izolyatsiya uchun standart qiymatni ta'minlaydi; `0` ushbu darajada cheklov yo'qligini bildiradi. `validate_child` ota darajadagidan bo'shashib yuborilgan farzand sozlamalarini rad etadi; `validate_explicit_set` doiradan tashqaridagi qiymatlarni, shuningdek, ota daraja noldan farqli bo'lganda ochiq belgilangan `0` qiymatini rad etadi (meros olish uchun `RESET` dan foydalaning); `clamp_to` ish vaqtida mavjud sozlamani toraytirib, ota daraja chegarasiga moslashtiradi.
- Sessiya so'ragan o'tish muddati qiymati; `0` hech narsa so'ralmaganini bildiradi va noldan farqli hech qanday yuqori chegarani chetlab o'tish mumkin emas.
- `resolve` sessiya so'rovi, tashkilot, ma'lumotlar bazasi va rol — to'rt darajadagi eng kichik noldan farqli qiymatni tanlaydi; `lock_ttl_cap_ms` faqat so'nggi uch daraja asosida belgilanadi va jarayon darajasidagi umumiy yuqori chegara qo'llanilmaydi.
- `resolve_conn_limit`: tashkilot, ma'lumotlar bazasi va rol darajalaridagi eng kichik amaldagi ulanishlar soni
- `Instant` o'xirgi muddatlarining uch guruhini — operator, tranzaksiya va qulf — o'z ichiga oladi; `effective_deadline`, `remaining_ms`, `remaining_dur` va `expired_kind` ni taqdim etadi. Bir vaqtda yuz beradigan holatlarda qulf muddati o'tishi ustuvor bo'ladi; tranzaksiya muddati o'tishi esa avval amalga oshadi, chunki uning darajasi `FATAL` hisoblanadi.

### Xatolar va yordamchi vositalar

- Tasnif xatoligi. `sqlstate` PostgreSQL SQLSTATE ga mos keladi, `is_retryable` qayta urinish mumkin bo'lgan to'qnashuvni belgilaydi, `to_pg_diag` uni tarmoq orqali uzatiladigan diagnostika ma'lumotlariga aylantiradi.
- PostgreSQL v3 `ErrorResponse` dagi `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` maydonlarini moslashtiradi; `with_detail`, `with_hint`, `with_position`, `with_object` hamda keng tarqalgan xato holatlari uchun konstruktorlarni taqdim etadi.
- `pg_err`: `tool/pgErrSync.js` orqali PostgreSQL 19 dan yaratilgan 269 ta SQLSTATE doimiy qiymat va 3,603 ta xato xabar shabloni; `lookup_errmsg_sqlstate` xabarni harfiy fragmentlar orqali moslashtirib SQLSTATE qaytaradi.
- `Result<T>`: doim `Error` dan foydalanadigan natija aliasi.
- `crc32`, `now_us`: nazorat summasini hamda mikrosaniya aniqdiligiga ega katta qadamli soatni qayd etadi.
