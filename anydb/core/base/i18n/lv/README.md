# anydb_base

Pamattipi, kas tiek kopīgoti visos anydb slāņos: organizācijas un objektu identifikatori, atļauju biti, atslēgu diapazoni, versiju marķieri, PostgreSQL skaitļi, nulkopijas `Datum`, kolonnu mikro-bači un vienoti kļūdu tipi.

Tas ir atkarīgs tikai no `anydb_int` un neveic nekādu I/O. Augstākie slāņi to izmanto, lai aprakstītu organizācijas izolāciju, atslēgu telpas robežas, tīkla tipus un kļūdu semantiku.

`OwnedDatum`, `SqlDecimal` un laika zīmogu tipi tiek vienlaikus izmantoti SQL dzinī, `core/tuple` rindu kodēšanā un `kv/tikv` dekodēšanas ceļā. Tādēļ augstas precizitātes decimālo un laika atkarības paliek kopīgas kastes līmenī un netiek sadalītas funkcijās pēc SQL dialekta.

## Izmantošana

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 ir rezervēta sistēmas katalogam; biznesa organizācijām nedrīkst būt nulle.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Pusāvērts intervāls [prefix, strinc(prefix)); pilnīgi 0xFF prefikss paplašinās līdz atslēgu telpas beigām.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL skaitlis atbalsta NaN un pozitīvo/negatīvo bezgalību.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolonnu mikro-bači glabā fiksēta platuma kolonnas un izmanto atsevišķu bitu karti, lai reģistrētu nullus.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Saskarne

### Identitāte un atļaujas

- `OrgId`: `u64` organizācijas identifikators; `SYS` ir 0 un rezervēts sistēmas katalogam. `check_user` noraida sistēmas organizāciju.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: četrpakāpju nosaukuma telpas un kataloga objektu identifikatori (`ScopeId` nodrošina vadošo izolāciju Mode A kopīgajiem veidniem; `ColId` kalpo arī kā Fory Tag ID).
- `RoleScope`: lomas administratīvais apjoms — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Tas ir vienīgais definējums visā repozitorijā; `to_u8` / `from_u8` tiek nodrošināti metadatu kodēšanai un dekodēšanai.
- `StorageEpoch`: glabāšanas paaudze. `advance` tiek izmantots O(1) apgriešanai un nostāvējušu uzdevumu izolēšanai.
- `PrivFlag`: atļauju biti `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` un `MAINTAIN`, ar atbalstu bitu līmeņa operācijām un `ALL` kombinācijai.

### Glabāšanas slāņošana

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; karstais ceļš pēc noklusējuma ir `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: slāņošana un rakstīšanas politika priekš `Copy`; `HOT_ONLY` ir bezizmaksu noklusējums; `is_hot_only` un `allows_write` ir `const fn`; `Cold` vai `ReadOnly` abi noraida rakstīšanu.

### Atslēgu diapazoni

- `KeyBound`: trīs galapunktu tipi — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: pusi atvērts intervāls `[begin, end)`; nodrošina `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` un `fingerprint`.
- `strinc`: prefiksa tūlītējais pēctecis; atgriež `None` tukšam prefiksam vai visiem `0xFF` prefiksam.

### Versija un atslēgu telpa

- `Tso`: 64 bitu monotons laika zīmju orākuls, ko piešķir TiKV PD (46 augstākie fiziskā milisekundžu biti + 18 zemākie loģiskā skaitītāja biti); nodrošina `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validē 24 bitu klastera atslēgu telpas ID TiKV API v2 (augšējā robeža `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` izdod 4 baitus `[b'x', b2, b1, b0]`; `api_v2_upper_bound` dod ekskluzīvo augšējo robežu, atgriežot `[b'y']` pēdējai atslēgu telpai, lai atbilstu TiKV netukšā `end_key` noteikumam.
- `KeyPrefix`: fiziskais atslēgas prefikss iekļautajā kaudzē (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); nodrošina `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` un `range`.
- `RootScope`: TiKV klastera līmeņa saknes izolācijas apgabals, kas satur `Default` (`"anydb"`), `Named` (izveidots ar `named`; pārbaudīts, ka nav tukšs un nesatur `'/'`), un `Id(KeyspaceId)`.

### Skaitliskie un tipi

- `PgNumeric`: galīgās decimāldaļas, pievienojot `NaN`, `Infinity`, `-Infinity`; kārtošana atbilst PostgreSQL; atbalsta parsēšanu, formatēšanu un pusnoapaļošanu, attālinot no nulles.
- `SqlType`: PostgreSQL 19 iebūvētie tipi, bez zīmes un plaši paplašinātie tipi (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), kā arī MariaDB un Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` ir divvirzienu, un paplašinātie tipi arī satur uz priekšu un atpakaļ vērstus masīvu OID kartējumus.
- `OidMap`: PostgreSQL iekšējais OID un fiksētais paplašinājuma diapazons `EXT_BASE`.

### Datu modelis

- `Datum<'a>`: aizņem tekstu, baitu virknes un skaitliskās vērtības bez kopiju dekodēšanai; ietver arī `Date` (dienas kopš Unix sākuma), `Time` / `TimeTz` (mikrosekundes), `Interval`, `Vector`, `Oid` un `Jsonb`.
- `OwnedDatum`: īpašumā ir teksts, baitu virknes un vektori; to var atkārtoti aizņemt kā `Datum`.
- `PgInterval`: Trīs komponentu PostgreSQL `interval` attēlojums mēnešos, dienās un mikrosekundēs, kur mēneši un dienas ir kalendāra bāzētie lielumi, nevis fiksētas ilguma vienības.
- `RowSlice<'a>`: Rinda, kas iekļauj 16 vērtības iekš `SmallVec`.
- `BatchChunk`: Fiksēta platuma kolonnu buferis, nullu bitkartīte un `SelVec` aktīvo rindu atlasē; `SelVec` atbalsta visu rindu atlasi un bitmasku.

### Laika limits

- `TimeoutKind`: Pieci laika limits kategorijas — teikuma, tranzakcijas, neaktivitātes tranzakcijā, bloka gaidīšanas un sesijas neaktivitātes. `sqlstate` un `message` atbilst PostgreSQL 19 SQLSTATE un sākotnējā ziņojuma teksta; `is_fatal` atšķir `ERROR` no `FATAL`.
- `TimeoutCeiling`: Cieta augšējā robeža, kas noteikta organizācijas, datu bāzes vai lomas līmenī. `strict_multi_org` nosaka noklusējumu daudzu organizāciju izolācijai; `0` nozīmē, ka šajā līmenī robeža nav ierobežota. `validate_child` noraida bērnlīmeņa iestatījumu, kas ir mazāk stingrs nekā vecāka līmeņa; `validate_explicit_set` noraida gan vērtības ārpus diapazona, gan eksplītu `0`, ja vecāka līmenis nav nulle (lieto `RESET`, lai to vietā mantotu); `clamp_to` darbošanās laikā izspiež esošos iestatījumus līdz vecāka augšējai robežai.
- `TimeoutCfg`: Laika limits vērtība, ko pieprasījusi sesija; `0` nozīmē, ka tā nav pieprasīta, un nevar apiet nekādu nenulles augšējo robežu.
- `EffectiveTimeout`: `resolve` izvēlas mazāko nenulles vērtību starp četriem līmeņiem — sesijas pieprasījums, organizācija, datu bāze un loma; `lock_ttl_cap_ms` nosaka tikai pēdējie trīs līmeņi, bez procesa līmeņa globālās robežas.
- `resolve_conn_limit`: Izvēlas mazāko efektīvo savienojumu robežu starp organizācijas, datu bāzes un lomas līmeņiem; `0` vai negatīva vērtība nozīmē, ka šajā līmenī robeža nav noteikta vai tā tiek mantota. Ja neviena no trim līmeņiem nav noteikusi robežu, atgriež `0`.
- `TimeoutBudget`: Trīs `Instant` beigu termiņu kopas teikumiem, tranzakcijām un blokiem, atklājot `effective_deadline`, `remaining_ms`, `remaining_dur` un `expired_kind`. Neizšķirtā gadījumā bloku laika limits ir prioritāri; tranzakciju laika limits tiek parādīti pirmais, jo tie ir `FATAL`.

### Kļūdas un utilitāres

- `Error`: Kategorizētas kļūdas. `sqlstate` atbilst PostgreSQL SQLSTATE, `is_retryable` apzīmē atkārtojamas konflikta situācijas, un `to_pg_diag` pārvērš par tīkla protola diagnostikas ziņojumu.
- `PgDiag`: Atbilst PostgreSQL v3 `ErrorResponse` laukiem `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`; nodrošina `with_detail`, `with_hint`, `with_position`, `with_object` un konstruktorus visbiežajām kļūdu situācijām.
- `pg_err`: 269 SQLSTATE konstantes un 3 603 kļūdu paziņojumu šabloni, ko no PostgreSQL 19 ģenerējis `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` atrod paziņojumus pēc burtiskiem fragmentiem un atgriež SQLSTATE.
- `Result<T>`: Rezultāta alias, kas vienmēr izmanto `Error`.
- `crc32`, `now_us`: Reģistrē pārbaudes summas un nodrošina rupjas granularitātes pulksteni ar mikrosekundes izšķirtspēju.
