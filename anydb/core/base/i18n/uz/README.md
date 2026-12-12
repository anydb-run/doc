# anydb_base

anydb qatlamlarining hammasida umumiy asosiy turlar: tenant va obyekt identifikatorlari, ruxsat bitlari, kalit oraliqlari, versiya tamg'alari, PostgreSQL sonlari, nol nusxalashli `Datum`, ustunli mikro-batchlar va yagona xato turlari.

U faqat `anydb_int`ga bog'liq bo'lib, IO amalini bajarmaydi. Yuqori qatlam undan tenant izolyatsiyasi, kalit makoni chegaralari, onlayn turlar va nosozlik semantikasini tavsiflash uchun foydalanadi.

`OwnedDatum`, `SqlDecimal` va timestamp turlari SQL mexanizmi, `core/tuple` qator kodlashi hamda `kv/tikv` dekodlash yo'llari tomonidan bir vaqtda ishlatiladi. Shu sababli yuqori aniqlikdagi o'nlik sonlar va vaqtga bog'liqlik crate darajasida umumiy saqlanadi, SQL dialektlari bo'yicha xususiyatlarga ajratilmaydi.

## Foydalanish

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // 0-raqamli ijarachi tizim katalogi uchun saqlangan; biznes ijarachilari nolga teng bo'lmasligi shart.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Yarmochiq interval [prefix, strinc(prefix)); to'liq 0xFF prefiksi kalitlar fazosining oxirigacha cho'ziladi.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric NaN va musbat/manfiy cheksizliklarni qo'llab-quvvatlaydi.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Ustunli mikro-batch doimiy kenglikdagi ustunlarni saqlaydi va bo'sh qiymatlarni alohida bitmap orqali qayd etadi.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfeys

### Identifikatorlar va huquqlar

- `TenantId`: `u64` ijarachi identifikatori, `SYS` qiymati 0 bo'lib tizim katalogi uchun saqlangan; `check_user` tizim ijarachilarini rad etadi.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: to'rt darajali nomlash fazosi va katalog obyektlari identifikatorlari (`ScopeId` Mode A'dagi umumiy shablon prefiks izolyatsiyasi uchun ishlatiladi, `ColId` esa bir vaqtda Fory Tag ID sifatida ham xizmat qiladi).
- `RoleScope`: rol ma'muriy kengligi, `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`, butun omborda yagona ta'rif, `to_u8` / `from_u8` metama'lumotlarni kodlash va dekodlash uchun.
- `StorageEpoch`: saqlash avlodi, `advance` O(1) tartibda kesish va eski vazifalarni ajratish uchun ishlatiladi.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` huquq bitlari, bit amallari va `ALL` kombinatsiyasini qo'llab-quvvatlaydi.

### Saqlash qatlamlari

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; issiq yo'l uchun standart qiymat `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy` qatlami va yozish siyosati, `HOT_ONLY` nol xarajatli standart qiymat, `is_hot_only` va `allows_write` — `const fn`; `Cold` yoki `ReadOnly` yozishni rad etadi.

### Kalit oraliqlari

- `KeyBound`: `Unbounded`, `Included`, `Excluded` — uch xil chek nuqta.
- `KeyRange`: yarmochiq interval `[begin, end)`, `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` va `fingerprint` funksiyalarini taqdim etadi.
- `strinc`: prefiksning yaqin keyingi qiymati; bo'sh prefiks yoki to'liq `0xFF` prefiksi `None` qaytaradi.

### Versiya va kalitlar fazosi

- `Tso`: TiKV PD tomonidan ajratiladigan 64 bitli monoton Timestamp Oracle (yuqori 46 bit — fizik millisekund + quyi 18 bit — mantiqiy sanoq), `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes` funksiyalarini taqdim etadi.
- `KeyspaceId`: TiKV API v2 uchun 24-bitli klaster keyspace ID'ni tekshiradi (yuqori chegara `MAX_KEYSPACE_ID = 0x00FF_FFFF`), `api_v2_prefix` 4 baytli `[b'x', b2, b1, b0]` natijasini chiqaradi; `api_v2_upper_bound` eksklyuziv yuqori chegarani beradi, oxirgi keyspace TiKV'ning bo'sh bo'lmagan `end_key` qoidasiga mos kelish uchun `[b'y']` qaytaradi.
- `KeyPrefix`: ichki yig'mada saqlanadigan fizik kalit prefiksi (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` va `range` funksiyalarini taqdim etadi.
- `RootScope`: TiKV klaster darajasidagi ildiz izolyatsiya sohasi, `Default` (`"anydb"`), `Named` (`named` orqali yaratiladi, bo'sh emasligi va ichida `'/'` yo'qligi tekshiriladi) va `Id(KeyspaceId)`ni o'z ichiga oladi.

### Sonlar va turlar

- `PgNumeric`: chekli o'nlik sonlar hamda `NaN`, `Infinity`, `-Infinity`; tartiblash PostgreSQL'ga muvofiq; tahlil, formatlash va nol uzoq tomonga yarmicha yuvarlashni qo'llab-quvvatlaydi.
- `SqlType`: PostgreSQL 19'ning ichki turlari, ishorasiz va yuqori kenglikdagi kengaytirilgan turlar (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), shuningdek MariaDB va Oracle'ning `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` turlari; `oid` / `from_oid` ikki tomonlama moslash, kengaytirilgan turlar bir vaqtda massiv OID'lari uchun to'g'ri va teskari moslashni taqdim etadi.
- `OidMap`: PostgreSQL'ning asl OID'lari va `EXT_BASE` doimiy kengaytirilgan oraliq.

### Ma'lumotlar modeli

- `Datum<'a>`: matn, baytli ketma-ketlik va sonlarni qarz olib, nol nusxalash bilan dekodlaydi; shuningdek `Date` (Unix davr boshidan sanalgun kuni), `Time` / `TimeTz` (mikrosekund), `Interval`, `Vector`, `Oid` va `Jsonb`.
- `OwnedDatum`: matn, baytli ketma-ketlik va vektorlarga egalik qiladi, ularni `Datum` sifatida qayta qarzga berish mumkin.
- `PgInterval`: PostgreSQL `interval` turining oy, kun va mikrosekunddan iborat uch qismli ifodasi; oy va kunlar doimiy vaqt birliklari emas, balki kalendar miqdorlaridir.
- `RowSlice<'a>`: `SmallVec` ichida 16 ta qiymatni inline saqlaydigan qator.
- `BatchChunk`: o'zgaruvchan emas kenglikdagi ustun buferlari, bo'sh qiymatlar bitmapi va `SelVec` faol qatorlar tanlovi; `SelVec` butun tanlov hamda bit niqoblarini qo'llab-quvvatlaydi.

### Vaqt cheklovi

- `TimeoutKind`: operator, tranzaksiya, tranzaksiya ichida bo'sh tashlanish, qulfoch kutish va sessiya bo'sh tashlanishi — besh xil vaqt cheklovi; `sqlstate` va `message` PostgreSQL 19 ning SQLSTATE va asl matniga mos keladi, `is_fatal` `ERROR` va `FATAL` ni farqlaydi.
- `TimeoutCeiling`: ijarechi, ma'lumotlar bazasi yoki rol qatlamlaridan istalgan qatlamda qo'llanadigan qat'iy yuqori chegara; `strict_multi_tenant` ko'p ijarechali ajratilish uchun standart qiymatni beradi; `0` shu qatlamda cheklov yo'qligini bildiradi. `validate_child` ota-qatlamdan kengroq bo'lgan farzand-qatlam sozlamalarini rad etadi; `validate_explicit_set` ota-qatlam nola bo'lganda chegaradan oshgan qiymatlar hamda aniq `0` ni (o'rniga `RESET` orqali meros olishni) bir vaqtda rad etadi; `clamp_to` ish vaqtida ota-qatlam asosida mavjud sozlamalarni qat'iyroq qiladi.
- `TimeoutCfg`: sessiya so'ragan vaqt cheklovi qiymati; `0` so'rov yo'qligini bildiradi, har qanday nola yuqori chekaradan o'tib ketish imkoni yo'q.
- `EffectiveTimeout`: `resolve` sessiya so'rovi, ijarechi, ma'lumotlar bazasi va rol — to'rt qatlamdagi eng kichik nola qiymatni oladi; `lock_ttl_cap_ms` faqat oxirgi uch qatlam tomonidan belgilanadi, jarion darajasidagi global yuqori chegara mavjud emas.
- `resolve_conn_limit`: ijarechi, ma'lumotlar bazasi va rol uch qatlamidagi eng kichik faol ulanish chegarasini oladi; `0` va manfiy sonlar shu qatlamda cheklov yo'qligini yoki meros olishni bildiradi, uch qatlam ham cheklov qo'ymagan bo'lsa `0` qaytariladi.
- `TimeoutBudget`: operator, tranzaksiya va qulfoch uch guruhdagi `Instant` oxirgi muddatlar; `effective_deadline`, `remaining_ms`, `remaining_dur` va `expired_kind` usullarini taqdim etadi; durang holatida qulfoch ustuvor, tranzaksiya vaqt cheklovi esa `FATAL` sabab birinchi bo'lib hisobot beriladi.

### Xatolar va vositalar

- `Error`: turlar bo'yicha tasniflangan xato; `sqlstate` PostgreSQL SQLSTATE ga moslanadi, `is_retryable` takrorlash mumkin bo'lgan kelishmovuqlarni belgilaydi, `to_pg_diag` onlayn diagnostikaga aylantiradi.
- `PgDiag`: PostgreSQL v3 `ErrorResponse` ning `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` maydonlariga moslanadi; `with_detail`, `with_hint`, `with_position`, `with_object` hamda yuqori chastotali xato konstruktorlarini taqdim etadi.
- `pg_err`: `tool/pgErrSync.js` orqali PostgreSQL 19 dan generatsiya qilingan 269 ta SQLSTATE doimiysi va 3603 ta xato shabloni; `lookup_errmsg_sqlstate` literal fragment bo'yicha xabar moslashini tekshirib SQLSTATE ni qaytaradi.
- `Result<T>`: doim `Error` ishlatiladigan natija aliasi.
- `crc32` va `now_us`: yozuvlarni tekshirish va mikrosanali qorag' donadorli soat.
