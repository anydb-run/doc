# anydb_base

Kiekvieno lygio bendri baziniai tipai: organizacijų ir objektų identifikatoriai, leidimų bitai, raktų intervalai, versijų laiko žymos, PostgreSQL skaičių tipai, nulinio kopijavimo `Datum`, stulpeliniai mikrokiekiai ir vientisos klaidos.

Šis modulis priklauso tik nuo `anydb_int` ir neatlieka jokių I/O operacijų. Aukštesnio lygio moduliai jį naudoja organizaciniam izoliavimui, raktų erdvės riboms, tinklo perdavimo tipams ir klaidų semantikai apibūdinti.

`OwnedDatum`, `SqlDecimal` ir laiko žymų tipai vienu metu naudojami SQL variklio, `core/tuple` eilučių kodavimo ir `kv/tikv` dekodavimo takuose. Todėl didelio tikslumo dešimtainiai ir su laiku susijusios priklausomybės crate lygmeniu išlieka bendros ir neskirstomos pagal SQL dialektus į skirtingus bruožus.

## CPU skaičiavimas pagal užklausas

`cpu::CpuMeter` pradėjus ir baigiant vykdyti asinchronines užduotis nuskaito gijos CPU laikrodį. Laukimo dėl tinklo ir spynų laikas neįskaičiuojamas. Prieglobos paslaugų numatytojo grupės vienkartinis CPU limitas – 1 s.

`UsageSlice` – fiksuoto 128 baitų dydžio įrašas, kurį darbo gija perduoda rinkikliui. `user_id` – stabilus duomenų bazės naudotojo numeris, gautas autentifikavimo metu; nulis reiškia nepriskirtą naudotoją. `cpu_ns` saugo gijos CPU nanosekundes, kurios suverstos pagal naudotoją ir tada perskaičiuojamos. Prisijungimo vaidmenys ir mikrosekundėmis matuojami diagnostikos skaičiai į skaičiavimą neįtraukiami.

## Naudojimo pavyzdys

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizacija 0 rezervuojama sistemos katalogui; verslo organizacijoms privalo būti nelygios nuliui.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Kairysis uždarojo, dešinysis atviro intervalo [prefix, strinc(prefix)); visi 0xFF prefiksai gali būti išplėsti iki raktų erdvės pabaigos.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL skaitmeniniai tipai palaiko NaN bei teigiamą ir neigiamą begalybę.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Stulpelinė mikrobaidžių saugykla saugo fiksuoto pločio stulpelius ir naudoja atskirus bitų žemėlapius tuščioms reikšmėms fiksuoti.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Sąsaja

### Tapatybė ir teisės

- `OrgId` – `u64` tipo organizacijos identifikatorius; `SYS` atitinka 0 ir yra rezervuota sisteminiams katalogams. `check_user` atmeta sistemines organizacijas.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: keturių lygmenų vardų erdvės ir katalogo objektų identifikatoriai.
- `RoleScope` – vaidmens valdymo sritis: `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Šis apibrėžimas yra vienintelis visoje kodo bazėje; teikiami `to_u8` / `from_u8` metodai metaduomenų kodavimui ir dekodavimui.
- `StorageEpoch` – saugojimo karta. `advance` naudojamas O(1) apkarpyti ir izoliuoti pasenusius užduotis.
- `PrivFlag` – teisių bitai, atitinkantys `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` ir `MAINTAIN`; palaiko bitinius veiksmus bei `ALL` derinį.

### Saugojimo sluoksniavimas

- `StorageTier` – `Hot`, `Hybrid`, `Cold`; karštasis kelias pagal numatymą yra `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy` – `Copy` sluoksniavimo ir rašymo strategija; `HOT_ONLY` yra nulinės sąnaudų numatytoji; `is_hot_only` ir `allows_write` yra `const fn`; `Cold` ar `ReadOnly` atvejais rašymas atmetamas.

### Raktų intervalai

- `KeyBound` – trys galinių taškų tipai: `Unbounded`, `Included`, `Excluded`.
- `KeyRange` – pusiau atviras intervalas `[begin, end)`; teikiami `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` ir `fingerprint`.
- `strinc` – tiesioginis prefikso sekantis elementas; tuščias ar visiškai `0xFF` prefiksas grąžina `None`.

### Versija ir raktų erdvė

- `Tso` – TiKV PD priskiriamas 64 bitų monotoniškai didėjantis laiko žymos prognozuotojas (46 aukštieji bitai – fizinės milisekundės + 18 žemesnių bitų – loginis skaitiklis); teikiami `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId` – TiKV API v2 24 bitų klasterio raktų erdvės ID patikrinimas (viršutinė riba `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` išvedžioja 4 baitus `[b'x', b2, b1, b0]`; `api_v2_upper_bound` grąžina išskirtinę viršutinę ribą, o paskutinė raktų erdvė grąžina `[b'y']`, kad atitiktų TiKV taisyklę, pagal kurią `end_key` negali būti tuščias.
- `KeyPrefix` – krūvoje integruotas fizinio rakto prefiksas (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); teikiami `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` ir `range`.
- `RootScope` – TiKV klasterio lygio šakninis izoliavimo apimties vienetas, apimantis `Default` (`"anydb"`), `Named` (sukurtas per `named`; tikrinama, kad nebūtų tuščias ir neturėtų `'/'`) ir `Id(KeyspaceId)`.

### Skaičiai ir tipai

- `PgNumeric` – baigtiniai dešimtainiai skaičiai bei `NaN`, `Infinity`, `-Infinity`; rūšiavimas atitinka PostgreSQL; palaikomas analizavimas, formatavimas ir apvalinimas į artimiausią nulį.
- `SqlType` – PostgreSQL 19 įdiegti tipai, nesignuoti bei plati papildomų tipų gama (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), taip pat MariaDB ir Oracle tipai `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` atlieka abipusę konversiją, o papildomi tipai turi tiesioginį ir atvirkštinį masyvų OID žemėlapį.
- `OidMap` – natūralūs PostgreSQL OID ir fiksuotas papildomas intervalas `EXT_BASE`.

### Duomenų modelis

- `Datum<'a>`: nulinio kopijavimo dekodavimas, naudojant pasiskolintus tekstą, baitų srautus ir skaitines reikšmes; taip pat apima `Date` (dienų skaičius nuo Unix epochos), `Time` / `TimeTz` (mikrosekundės), `Interval`, `Vector`, `Oid` ir `Jsonb`.
- `OwnedDatum`: valdo tekstą, baitų srautus ir vektorius, kuriuos galima iš naujo pasiskolinti kaip `Datum`.
- PostgreSQL `interval` tipas, išreikštas trimis komponentais – mėnesiais, dienomis ir mikrosekundėmis; mėnesiai ir dienos yra kalendoriniai laiko vienetai, o ne fiksuotos trukmės skaitinės reikšmės.
- Eilutės struktūra, kuri tiesiogiai įterpia 16 reikšmių į `SmallVec`.
- Apima fiksuoto pločio stulpelių buferį, null reikšmių bitų vaizdą ir aktyvių eilučių atrankai skirtą `SelVec`; `SelVec` palaiko visų eilučių pasirinkimą ir bitų kaukes.

### Laiko limitas

- Penkios laukimo pabaigos kategorijos – užklausos, transakcijos, neaktyvumo transakcijos metu, blokavimo laukimo ir sesijos. `sqlstate` ir `message` atitinka PostgreSQL 19 SQLSTATE ir pradinį pranešimo tekstą; `is_fatal` skirta atskirti `ERROR` nuo `FATAL`.
- Organizacijos, duomenų bazės ar rolės lygmenyje taikomas tvirtas viršutinis limitas. `strict_multi_org` nustato numatytąją reikšmę daugelio organizacijų izoliacijai; `0` reiškia, kad šioje lygyje apribojimų nėra. `validate_child` atmeta vaikų lygmenies nustatymus, kurie yra laisvesni už tėvų; `validate_explicit_set` atmeta iš ribų išeinančias reikšmes ir aiškiai nustatytą `0`, kai tėvų reikšmė nėra lygi nuliui (jei norite paveldėti, naudokite `RESET`); `clamp_to` veikimo metu susiaurina esamus nustatymus, kad atitiktų tėvų viršutinį limitą.
- Sesijos prašomo laiko ištekėjimo reikšmė; `0` reiškia, kad prašymas nepasidarytas, ir neįmanoma aplenkti jokio ne nulinio viršutinio limito.
- `resolve` renka mažiausią ne nulinę reikšmę iš keturių lygmenų: sesijos prašymo, organizacijos, duomenų bazės ir rolės; `lock_ttl_cap_ms` lemiamas tik paskeriems trims lygmenims, procesų lygio globalaus viršutinio limito nėra.
- `resolve_conn_limit`: renkamas mažiausias veiksmingas ryšių skaičiaus viršutinis limitas iš organizacijos, duomenų bazės ir rolės lygmenų; `0` ar neigiama reikšmė reiškia, kad šioje lygyje apribojimo nėra arba paveldima iš aukštesnės lygmenies. Jei nė vienas iš trijų lygmenų apribojimo nenustatė, grąžinama `0`.
- Įtraukia tris `Instant` laiko ribas: klausimo, sandorio ir užrakto; pateikiamos `effective_deadline`, `remaining_ms`, `remaining_dur` ir `expired_kind`. Esant lygiui, užrakto laiko ištekėjimas turi pranašumą; sandorio laiko ištekėjimas pasiekiamas pirmas, nes jo lygis yra `FATAL`.

### Klaidos ir pagalbinės priemonės

- Klaidų klasifikacija. `sqlstate` atitinka PostgreSQL SQLSTATE, `is_retryable` žymi pakartojamą konfliktą, `to_pg_diag` jį konvertuoja į tinklo perdavimo diagnostinę informaciją.
- Atvaizduoja PostgreSQL v3 `ErrorResponse` laukus `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`; pateikiami `with_detail`, `with_hint`, `with_position`, `with_object` ir dažnų klaidų scenarijų konstruktoriuliai.
- `pg_err`: iš `tool/pgErrSync.js` generuotos iš PostgreSQL 19 – 269 SQLSTATE konstantos ir 3 603 klaidų pranešimų šablonai; `lookup_errmsg_sqlstate` atitinka pranešimą pagal tiesioginius fragmentus ir grąžina SQLSTATE.
- `Result<T>`: rezultatų alias, visuomet naudojantis `Error`.
- `crc32`, `now_us`: apskaičiuojamos tikrinamąsios sumos ir šiurkšaus grūdėtumo laikrodis su mikrosekundės tikslumu.
