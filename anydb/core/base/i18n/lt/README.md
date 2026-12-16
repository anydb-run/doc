# anydb_base

Pagrindiniai tipai, bendrinami tarp visų anydb sluoksnių: organizacijos ir objektų identifikatoriai, privilegijų bitai, raktų intervalai, versijų žymos, PostgreSQL skaitmenys, nulinio kopijavimo `Datum`, stulpinės mikro-partijos ir vieningos klaidos.

Ji priklauso tik nuo `anydb_int` ir neatlieka įvesties/išvesties operacijų. Viršutiniai sluoksniai ją naudoja aprašyti organizacijos izoliaciją, raktų erdvės ribas, protokolo tipus ir klaidų semantiką.

`OwnedDatum`, `SqlDecimal` ir laiko žymos tipai vienu metu naudojami SQL variklio, `core/tuple` eilučių kodavimo ir `kv/tikv` dekodavimo kelio. Todėl didelio tikslumo dešimtainiai ir laiko priklausomybės išlieka bendrinamos krepšio lygmenyje ir nėra skeliamos į funkcijas pagal SQL dialektą.

## Naudojimas

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizacija 0 rezervuota sistemos katalogui; verslo organizacijos turi būti nelygios nuliui.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Pusiau atviras intervalas [prefix, strinc(prefix)); visas 0xFF prefiksas tęsiasi iki raktų erdvės pabaigos.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL skaitmenys palaiko NaN ir teigiamą/neigiamą begalybę.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Stulpinės mikro-partijos saugo fiksuoto pločio stulpus ir naudoja atskirą bitinį žemėlapį null reikšmėms fiksuoti.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Sąsaja

### Tapatybė ir privilegijos

- `OrgId`: `u64` organizacijos identifikatorius; `SYS` yra 0 ir rezervuotas sistemos katalogui. `check_user` atmeta sistemos organizaciją.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: keturių lygių vardynų erdvės ir katalogo objektų identifikatoriai (`ScopeId` užtikrina pirminę izoliaciją A režimo bendrinamiems šablonams; `ColId` taip pat veikia kaip Fory žymės ID).
- `RoleScope`: rolės administracinis mastas — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Tai vienintelis apibrėžimas visoje saugykloje; `to_u8` / `from_u8` pateikiami metaduomenų kodavimui ir dekodavimui.
- `StorageEpoch`: saugojimo generacija. `advance` naudojamas O(1) apkarpymui ir pasenusių užduočių izoliavimui.
- `PrivFlag`: privilegijų bitai `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` ir `MAINTAIN`, su bitinių operacijų palaikymu ir `ALL` deriniu.

### Saugojimo sluoksniavimas

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; karštasis kelias pagal numatymą yra `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy` sluoksniavimas ir rašymo politika; `HOT_ONLY` yra numatytasis be kaštų; `is_hot_only` ir `allows_write` yra `const fn`; tiek `Cold`, tiek `ReadOnly` atmeta rašymą.

### Raktų intervalai

- `KeyBound`: trys galinių taškų tipai — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: pusiau atviras intervalas `[begin, end)`; pateikia `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ir `fingerprint`.
- `strinc`: priešdėlio tiesioginis seklys; tuščiam priešdėliui arba tik iš `0xFF` susidedančiam priešdėliui grąžina `None`.

### Versija ir raktų erdvė

- `Tso`: 64 bitų monotoninis laiko žymos orakulas, priskiriamas TiKV PD (46 aukštesnės reikšmės fizinės milisekundės bitai + 18 žemesnės reikšmės loginio skaitiklio bitai); pateikia `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validuoja 24 bitų klasterio raktų erdvės ID TiKV API v2 (viršutinė riba `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` grąžina 4 baitus `[b'x', b2, b1, b0]`; `api_v2_upper_bound` pateikia išskirtinę viršutinę ribą, paskutinei raktų erdvei grąžina `[b'y']`, atitinkančią TiKV ne tuščios `end_key` taisyklę.
- `KeyPrefix`: fizinio rakto priešdėlis stoko viduje (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); pateikia `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ir `range`.
- `RootScope`: TiKV klasterio lygio šakninė izoliacijos sritis, apimanti `Default` (`"anydb"`), `Named` (sukurta naudojant `named`; validuojama, kad nebūtų tuščia ir neturėtų `'/'`) ir `Id(KeyspaceId)`.

### Skaičiai ir tipai

- `PgNumeric`: baigtiniai dešimtainiai, taip pat `NaN`, `Infinity`, `-Infinity`; tvarka atitinka PostgreSQL; palaiko parsavimą, formatavimą ir apvalinimą nuo nulio.
- `SqlType`: PostgreSQL 19 įdiegtieji tipai, neginamieji ir platūs plėtiniai tipai (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), be to MariaDB ir Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` yra abiejų krypčių, o plėtiniai tipai taip pat apima tiesioginius ir atvirkštinius masyvo OID atvaizdavimus.
- `OidMap`: PostgreSQL natūralusis OID ir fiksuotas plėtinių intervalas `EXT_BASE`.

### Duomenų modelis

- `Datum<'a>`: perima nuorodas į tekstą, baitų eilutes ir skaitines reikšmes, siekiant dekoduoti be kopijavimo; taip pat apima `Date` (dienos nuo Unix epochos), `Time` / `TimeTz` (mikrosekundės), `Interval`, `Vector`, `Oid` ir `Jsonb`.
- `OwnedDatum`: valdo tekstą, baitų eilutes ir masyvus, o juos galima vėl perimti kaip `Datum`.
- Tryjų komponentų PostgreSQL `interval` atstovavimas mėnesiais, dienomis ir mikrosekundėmis, kur mėnesiai ir dienos yra kalendoriuje grindžiami dydžiai, o ne fiksuoti laiko tarpai.
- Eilutė, kurioje 16 reikšmių įterpiama tiesiai į `SmallVec`.
- Fiksuoto pločio stulpelio buferis, nulių bitų vaizdas ir `SelVec` aktyvių eilučių parinkimui; `SelVec` palaiko „pasirinkti viską" bei bitų kaukę.

### Laiko limitas

- Penkios laiko limito kategorijos – teiginio, transakcijos, neaktyvumo transakcijoje, užrakto laukimo ir sesijos neaktyvumo. `sqlstate` ir `message` atitinka PostgreSQL 19 SQLSTATE bei originalų pranešimo tekstą; `is_fatal` skiria `ERROR` nuo `FATAL`.
- Griežta viršutinė riba, nustatoma organizacijos, duomenų bazės arba vaidmens lygmeniu. `strict_multi_org` nurodo numatytąją vertę kelių organizacijų izoliacijai; `0` reiškia, kad tame lygmenyje ribos nėra. `validate_child` atmeta vaiko lygmens nustatymą, jei jis mažiau griežtesnis už tėvo nustatymą; `validate_explicit_set` atmeta tiek reikšmes už nustatytų ribų, tiek aiškiai nurodytą `0`, kai tėvo reikšmė nėra nulis (vietoj to reikėtų naudoti `RESET`, kad būtų paveldėta); `clamp_to` vykdomuoju metu sugriežtina esamus nustatymus, pritaikant tėvo viršutinę ribą.
- Sesijos prašomas laiko limito vertė; `0` reiškia, kad limitas neprašytas ir negali apeiti jokios nenulinės viršutinės ribos.
- `resolve` pasirenka mažiausią nenulinę reikšmę iš keturių lygmenų – sesijos prašymo, organizacijos, duomenų bazės ir vaidmens; `lock_ttl_cap_ms` nustatoma tik pagal paskutinius tris lygmenis, be jokio proceso lygmens bendrojo viršutinio limito.
- `resolve_conn_limit`: Pasirenka mažiausią veiksmingą jungčių limitą tarp organizacijos, duomenų bazės ir vaidmens lygmenų; `0` arba neigiama reikšmė tame lygmenyje reiškia, kad limito nėra arba jis paveldimas. Jei nė vienas iš trijų lygmenų nenustato limito, grąžinama `0`.
- Trys `Instant` terminų rinkiniai teiginiams, transakcijoms ir užraktams, atskleidžiantys `effective_deadline`, `remaining_ms`, `remaining_dur` ir `expired_kind`. Esant lygybei, pirmenybė teikiama užraktų laiko limitams; transakcijų laiko limitai pateikiami pirmiausia, nes jie yra `FATAL`.

### Klaidos ir pagalbinės priemonės

- Kategorizuotos klaidos. `sqlstate` atitinka PostgreSQL SQLSTATE, `is_retryable` žymi, ar konfliktą galima pakartoti, o `to_pg_diag` konvertuoja į tinklu perduodamą diagnostikos pranešimą.
- Atitinka PostgreSQL v3 `ErrorResponse` laukus `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`; pateikia `with_detail`, `with_hint`, `with_position`, `with_object` ir konstruktorius dažniausiai pasitaikančioms klaidoms.
- `pg_err`: 269 SQLSTATE konstantų ir 3 603 klaidų pranešimų šablonų, sugeneruotų iš PostgreSQL 19 naudojant `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` atpažįsta pranešimus pagal tiesioginius fragmentus ir grąžina SQLSTATE.
- `Result<T>`: Rezultato aliasas, kuris visada naudoja `Error`.
- `crc32`, `now_us`: Įrašų kontrolės sumos ir grubaus grūdinimo laikrodis su mikrosekundžių skiriamąja geba.
