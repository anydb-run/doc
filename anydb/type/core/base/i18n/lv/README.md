# anydb_base

`anydb` visiem slāņiem kopīgā bāzes tipu kopa: organizāciju un objektu identifikatori, atļauju biti, atslēgu diapazoni, versiju laika zīmogi, PostgreSQL skaitļu tipi, bezkopēšanas `Datum`, kolonnu mikrobatchi un vienoti kļūdu apraksti.

Šis modulis ir atkarīgs tikai no `anydb_int` un neveic nekādas I/O darbības. Augstāka līmeņa moduļi to izmanto, lai aprakstītu organizāciju izolāciju, atslēgu telpas robežas, tīkla pārraides tipus un kļūdu semantiku.

`OwnedDatum`, `SqlDecimal` un laika zīmogu tipus vienlaikus izmanto SQL dzinējs, `core/tuple` rindu kodēšana un `kv/tikv` dekodēšanas ceļš. Tādēļ augstas precizitātes decimālie skaitļi un ar laiku saistītās atkarības tiek saglabātas kopīgas crate līmenī un netiek sadalītas pa dažādiem SQL dialektiem.

## CPU mērīšana pēc pieprasījuma

`cpu::CpuMeter` lasa pavediena CPU pulksteni, kad asinhronais uzdevums sāk un beidz darboties. Laiks, kas pavadīts, gaidot tīklu vai bloķējumu, netiek ieskaitīts. Hostēto pakalpojumu noklusējuma grupas CPU laika limits vienai izpildīšanai ir 1 sekunde.

`UsageSlice` ir fiksēts 128 baitu ieraksts, ko darba kodols nodod apkopotājam. `user_id` ir stabils datubāzes lietotāja numurs autentifikācijas laikā; 0 nozīmē, ka lietotājs nav piesaistīts. `cpu_ns` saglabā pavediena CPU nanosekundes, kas pēc apkopošanas pa lietotājiem tiek pārskaitītas. Pieslēgšanās lomas un diagnostikas skaitītāji mikrosekundēs netiek ieskaitīti.

## Lietošanas piemērs

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizācija 0 ir rezervēta sistēmas katalogiem; biznesa organizācijām jābūt ar vērtību, kas nav nulle.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Pa kreisi slēgts un pa labi atvērts diapazons [prefix, strinc(prefix)); pilnībā no 0xFF sastāvošs prefikss var tikt paplašināts līdz atslēgu telpas beigām.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL skaitļu tipi atbalsta NaN, kā arī pozitīvo un negatīvo bezgalību.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolonnu mikrobatchi glabā fiksēta platuma kolonnas un izmanto atsevišķu bitu karti tukšo vērtību reģistrēšanai.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Saskarne

### Identitāte un atļaujas

- `OrgId`: organizācijas identifikators ar tipu `u64`; `SYS` atbilst 0 un ir rezervēts sistēmas katalogiem. `check_user` noraida sistēmas organizācijas.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：četrpakāpju telpas nosaukumu un kataloga objektu identifikatori.
- `RoleScope`: lomas pārvaldības diapazons — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Šī definīcija ir unikāla visā koda bāzē; tā nodrošina metodes `to_u8` / `from_u8` metadatu kodēšanai un dekodēšanai.
- `StorageEpoch`: glabāšanas paaudze. `advance` tiek izmantots, lai veiktu O(1) apgriešanu un izolētu novecojušus uzdevumus.
- `PrivFlag`: atļauju biti, kas atbilst `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` un `MAINTAIN`; tiek atbalstītas bitu operācijas un kombinācija `ALL`.

### Glabāšanas slāņošana

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; karstajam ceļam noklusējuma vērtība ir `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy` slāņošanas un rakstīšanas politika; `HOT_ONLY` ir bezizmaksu noklusējuma vērtība; `is_hot_only` un `allows_write` ir `const fn`; gan `Cold`, gan `ReadOnly` noraida rakstīšanu.

### Atslēgu diapazoni

- `KeyBound`: trīs galapunktu tipi — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: pusatvērts diapazons `[begin, end)`; nodrošina `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` un `fingerprint`.
- `strinc`: tiešais prefiksa pēctecis; tukšs prefikss vai pilnībā no `0xFF` sastāvošs prefikss atgriež `None`.

### Versija un atslēgu telpa

- `Tso`: TiKV PD piešķirts 64 bitu monotoni augošs laika zīmoga ģenerators (46 augstākie biti — fiziskās milisekundes + 18 zemākie biti — loģiskais skaitītājs); nodrošina `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: TiKV API v2 24 bitu klastera atslēgu telpas ID ar validāciju (augšējā robeža `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` atgriež 4 baitus `[b'x', b2, b1, b0]`; `api_v2_upper_bound` atgriež ekskluzīvu augšējo robežu, bet pēdējai atslēgu telpai atgriež `[b'y']`, lai atbilstu TiKV noteikumam, ka `end_key` nedrīkst būt tukšs.
- `KeyPrefix`: stekā ielikts fiziskās atslēgas prefikss (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); nodrošina `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` un `range`.
- `RootScope`: TiKV klastera līmeņa saknes izolācijas diapazons, kas ietver `Default` (`"anydb"`), `Named` (izveidots ar `named`; tiek pārbaudīts, ka tas nav tukšs un nesatur `'/'`) un `Id(KeyspaceId)`.

### Skaitliskie un tipi

- `PgNumeric`: galīgie decimālie skaitļi, kā arī `NaN`, `Infinity`, `-Infinity`; kārtība atbilst PostgreSQL; tiek atbalstīta parsēšana, formatēšana un noapaļošana ar pusēm prom no nulles.
- `SqlType`: PostgreSQL 19 iebūvētie tipi, bezzīmju un plaši paplašinātie tipi (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), kā arī MariaDB un Oracle tipi `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` nodrošina abvirzienu pārveidošanu, bet paplašinātajiem tipiem ir arī tiešā un apgrieztā masīvu OID kartējums.
- `OidMap`: PostgreSQL natīvie OID un fiksētais paplašinājumu diapazons `EXT_BASE`.

### Datu modelis

- `Datum<'a>`: nulles kopēšanas dekodēšana, izmantojot aizņēmumu teksta, baitu virkņu un skaitlisko vērtību; ietver arī `Date` (dienas kopš Unix laikmeta sākuma), `Time` / `TimeTz` (mikrosekundēs), `Interval`, `Vector`, `Oid` un `Jsonb`.
- `OwnedDatum`: iezīm tekstu, baitu virkni un vektoru; var atkārtoti izmantot kā `Datum`.
- PostgreSQL `interval` tips, ko izsaka ar trim komponentēm — mēnešiem, dienām un mikrosekundēm; mēneši un dienas ir kalendāra laika daudzumi, nevis fiksēta ilguma skaitliskas vērtības.
- Rindu struktūra, kas vienā `SmallVec` tieši iekļauj 16 vērtības.
- Ietver fiksēta platuma kolonnu buferi, nullu bitu karti un `SelVec` aktīvo rindu atlasei; `SelVec` atbalsta visu izvēli un bitu maskas.

### Laika limits

- Piecas laika limitu kategorijas — apstrādes laiks, transakcija, bezdarbība transakcijā, bloķēšanas gaidīšana un sesijas bezdarbība. `sqlstate` un `message` atbilst PostgreSQL 19 SQLSTATE un sākotnējam ziņojuma tekstim; `is_fatal` atšķir `ERROR` no `FATAL`.
- Fikssēts augšējais limits, kas piemērojams organizācijas, datubāzes vai lomas līmenī. `strict_multi_org` nodrošina noklusējuma vērtību vairāku organizāciju izolācijai; `0` nozīmē, ka šajā līmenī ierobežojumu nav. `validate_child` noraida apakšlīmeņa iestatījumus, kas ir mazāk stingri par vecāklīmeni; `validate_explicit_set` noraida vērtības ārpus diapazona, kā arī `0`, kas norādīts eksplicīti, ja vecāklīmenis nav nulle (lai mantotu, izmantojiet `RESET`); `clamp_to` darbības laikā sašaurina esošo iestatījumu, lai tas atbilstu vecāklīmeņa augšējam limitam.
- Sesijas pieprasītais laika limits; `0` nozīmē, ka limits nav pieprasīts, un nevienu nullei nēesošu augšējo limitu nevar apiet.
- `resolve` izvēlas mazāko nullei nēesošo vērtību no četriem līmeņiem — sesijas pieprasījuma, organizācijas, datubāzes un lomas; `lock_ttl_cap_ms` nosaka tikai pēdējie trīs līmeņi, un procesa līmeņa globālais augšējais limits netiek noteikts.
- `resolve_conn_limit`: izvēlas mazāko derīgo savienojumu skaita augšējo limitu organizācijas, datubāzes un lomas līmeņos; `0` vai negatīva vērtība nozīmē, ka šajā līmenī ierobežojuma nav vai tas tiek mantots no augstākā līmeņa. Ja neviens no trim līmeņiem nav iestatījis limitu, tiek atgriezts `0`.
- Ietver trīs `Instant` beigu termiņu grupas — apstrādei, transakcijai un bloķēšanai —, nodrošinot `effective_deadline`, `remaining_ms`, `remaining_dur` un `expired_kind`. Vienlaicīgas beigas gadījumā priekšroka ir bloķēšanas laika limitam; transakcijas laika limits tiek aktivizēts pirmais, jo tā līmenis ir `FATAL`.

### Kļūdas un utilitāres

- Kļūdu klasifikācija. `sqlstate` atbilst PostgreSQL SQLSTATE, `is_retryable` iezīmē atkārtojamus konfliktus, bet `to_pg_diag` pārveido informāciju par diagnostikas datiem tīkla pārraidei.
- Kartē PostgreSQL v3 `ErrorResponse` laukus `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`; nodrošina `with_detail`, `with_hint`, `with_position`, `with_object` un konstruktorus izplatītām kļūdu situācijām.
- `pg_err`: 269 SQLSTATE konstantes un 3 603 kļūdu ziņojumu veidnes, ko `tool/pgErrSync.js` ģenerēja no PostgreSQL 19; `lookup_errmsg_sqlstate` atrod ziņojumu, salīdzinot burtiskus fragmentus, un atgriež SQLSTATE.
- `Result<T>`: rezultāta alias, kas vienmēr izmanto `Error`.
- `crc32`, `now_us`: reģistrē kontrolsummu un rupjas granularitātes pulksteni ar mikrosekundes precizitāti.
