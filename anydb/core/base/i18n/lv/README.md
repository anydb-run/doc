# anydb_base

anydb visiem slāņiem kopīgs pamatveidu tipu katalogs: nomnieku un objektu identifikatori, tiesību biti, atslēgu intervāli, versiju zīmogi, PostgreSQL skaitļi, nulles-kopijas `Datum`, kolonnu mikrosvītras un vienots kļūdu tip.

Izlieto tikai `anydb_int`, neveic I/O. Augstākie slāņi to izmanto, lai aprakstītu nomnieku izolāciju, atslēgu telpas robežas, tiešsaistes tipus un kļūdu semantiku.

`OwnedDatum`, `SqlDecimal` un laika zīmoga tipi vienlaikus tiek izmantoti SQL dzinī, `core/tuple` rindu kodēšanā un `kv/tikv` dekodēšanas ceļos, tāpēc augstas precizitātes decimālie un laika atkarība tiek saglabāti crate līmeņa koplietošanā, nesadalot pēc SQL dialektu īpašībām.

## Lietošana

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // 0. numura nomnieks ir paturēts sistēmas katalogam; biznesa nomniekiem jābūt nenulles.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Pusotvārts intervāls [prefix, strinc(prefix)); pilns 0xFF prefikss izstiepjas līdz atslēgu telpas galam.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric atbalsta NaN un pozitīvo/negatīvo bezgalību.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolonnu mikrosvītras saglabā fiksa platuma kolonnas un ar neatkarīgu bitu karti reģistrē tukšās vērtības.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfeiss

### Identifikatori un tiesības

- `TenantId`: `u64` nomnieka identifikators; `SYS` ir 0 un paturēts sistēmas katalogam; `check_user` noraida sistēmas nomniekus.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: četrā līmeņa nosaukuma telpa un kataloga objektu identifikatori (`ScopeId` tiek izmantots Mode A kopīgas šablona prefiksa izolācijai, `ColId` vienlaikus tiek izmantots kā Fory Tag ID).
- `RoleScope`: loma administratīvā joma – `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`; vienīgā definīcija visā repozitorijā, `to_u8` / `from_u8` metadatu kodēšanai/dekodēšanai.
- `StorageEpoch`: krājuma paaudze; `advance` lieto O(1) nogriešanai un veco uzdevumu izolācijai.
- `PrivFlag`: `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` tiesību biti; atbalsta bitu aritmētiku un `ALL` kombināciju.

### Krājuma slāņošana

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; karstā ceļā noklusējums ir `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: `Copy` slāņošana un rakstīšanas politika; `HOT_ONLY` ir nulles izmaksu noklusējums, `is_hot_only` un `allows_write` ir `const fn`; `Cold` vai `ReadOnly` abi noraida rakstīšanu.

### Atslēgu intervāli

- `KeyBound`: trīs galapunkti – `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: pusotvārts intervāls `[begin, end)`; piedāvā `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` un `fingerprint`.
- `strinc`: prefiksa tuvojākais nākamais; tukšs prefikss vai pilns `0xFF` prefikss atgriež `None`.

### Versijas un atslēgu telpa

- `Tso`: TiKV PD piešķirta 64 bitu monotona laika zīmoga orakle (augstākie 46 biti – fiziskie milisekundes + zemākie 18 biti – loģiskais skaitītājs); piedāvā `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: TiKV API v2 24-bitu klastera atslēgu telpas ID pārbaude (augšējā robeža `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` izdala 4 bajtus `[b'x', b2, b1, b0]`; `api_v2_upper_bound` dod izslēdzošu augšējo robežu, pēdējā atslēgu telpa atgriež `[b'y']`, lai atbilstu TiKV netukšā `end_key` noteikumam.
- `KeyPrefix`: fizisko atslēgu prefikss ar iekļautu kaudes atmiņu (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); piedāvā `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` un `range`.
- `RootScope`: TiKV klastera līmeņa saknes izolācijas apgabals; ietver `Default` (`"anydb"`), `Named` (konstruēts ar `named`, pārbaudīts, ka nav tukšs un nesatur `'/'`) un `Id(KeyspaceId)`.

### Skaitļi un tipi

- `PgNumeric`: ierobežots decimālais kopā ar `NaN`, `Infinity`, `-Infinity`; kārtošana seko PostgreSQL; atbalsta izpārskatīšanu, formēšanu un pusnoapaļošanu attālināšanu no nullas.
- `SqlType`: PostgreSQL 19 iebūvētie tipi, bezziņu un liela plašuma paplašinātie tipi (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), kā arī MariaDB un Oracle `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` divvirzienu karte, paplašinātie tipi vienlaikus piedāvā masīva OID tiešās un apgrieztās kartes.
- `OidMap`: PostgreSQL natīvās OID un fiksā paplašinātā intervāla `EXT_BASE`.

### Datu modelis

- `Datum<'a>`: aizņēmums teksta, bajtu virknei un skaitļiem, nulles kopijas dekodēšana; turklāt `Date` (dienas kopš Unix epoch), `Time` / `TimeTz` (mikrosekundes), `Interval`, `Vector`, `Oid` un `Jsonb`.
- `OwnedDatum`: īpašnieka teksts, bajtu virkne un vektors; var tikt atkal aizdoti kā `Datum`.
- `PgInterval`: PostgreSQL `interval` triju komponentu attēlojums – mēneši, dienas un mikrosekundes; mēneši un dienas ir kalendāra lielumi, nevis fiksēts ilgums.
- `RowSlice<'a>`: rinda, kurā `SmallVec` iekļauj 16 vērtības.
- `BatchChunk`: fiksēta platuma kolonnu buferis, nullu bitu attēls un `SelVec` aktīvo rindu atlase; `SelVec` atbalsta visu izvēli un bitu maskas.

### Laiklimiti

- `TimeoutKind`: pieci laiklimitu veidi — apstrādes, darījuma, darījuma iekšējā bezdarbības, bloķēšanas gaidīšanas un sesijas bezdarbības; `sqlstate` un `message` atbilst PostgreSQL 19 SQLSTATE un oriģinālajam tekstam, bet `is_fatal` nošķir `ERROR` no `FATAL`.
- `TimeoutCeiling`: stingrais augšējais limits, ko var noteikt īpašnieka, datubāzes vai lomas līmenī; `strict_multi_tenant` norāda noklusējuma vērtību daudzu īpašnieku izolācijai; `0` nozīmē, ka attiecīgajā līmenī limits nav noteikts. `validate_child` noraida apakšlīmeņa konfigurāciju, kas ir mazāk stingra par vecāklīmeni, `validate_explicit_set` vecāklīmeņa nenulles gadījumā noraida gan robežu pārsniegušas vērtības, gan tieši norādītu `0` (lietojot `RESET` iedzimšanu), `clamp_to` izpildlaikā savelk esošo konfigurāciju atbilstoši vecāklīmenim.
- `TimeoutCfg`: sesijas pieprasītais laiklimits; `0` nozīmē, ka tas nav pieprasīts, un to nevar apiet, ja pastāv jebkāds nenulles augšējais limits.
- `EffectiveTimeout`: `resolve` izvēlas mazāko nenulles vērtību starp sesijas pieprasījumu un četriem līmeņiem — īpašnieks, datubāze, loma; `lock_ttl_cap_ms` nosaka tikai pēdējie trīs līmeņi, un procesa līmeņa globāla augšējā robeža nepastāv.
- `resolve_conn_limit`: izvēlas mazāko derīgo savienojumu augšējo limitu starp trim līmeņiem — īpašnieks, datubāze, loma; `0` un negatīvas vērtības nozīmē, ka attiecīgajā līmenī limits nav noteikts vai tiek mantots; ja neviens no trim līmeņiem nav iestatījis limitu, tiek atgriezts `0`.
- `TimeoutBudget`: trīs `Instant` beigu termiņu grupas apstrādei, darījumam un bloķēšanai; nodrošina `effective_deadline`, `remaining_ms`, `remaining_dur` un `expired_kind`; izlīdzinājuma gadījumā bloķēšana ir prioritārā, bet darījuma laiklimita pārsniegšana tiek ziņota pirmā, jo `FATAL`.

### Kļūdas un rīki

- `Error`: klasificēta kļūda; `sqlstate` atbilst PostgreSQL SQLSTATE, `is_retryable` norāda, ka konfliktu var atkārtot, `to_pg_diag` pārveido tiešsaistes diagnostikas formātā.
- `PgDiag`: atbilst PostgreSQL v3 `ErrorResponse` laukiem `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`; nodrošina `with_detail`, `with_hint`, `with_position`, `with_object` un konstruktorus biežāk sastopamajām kļūdām.
- `pg_err`: 269 SQLSTATE konstantes un 3603 kļūdu veidnes, ko `tool/pgErrSync.js` ģenerēja no PostgreSQL 19; `lookup_errmsg_sqlstate` atrod ziņojumu pēc burtiska fragmenta un atgriež SQLSTATE.
- `Result<T>`: rezultāta alias, kurā vienmēr tiek izmantots `Error`.
- `crc32`, `now_us`: kontrolsummas pārbaude un rupjas granularitātes pulkstenis mikrosekunžu precizitātē.
