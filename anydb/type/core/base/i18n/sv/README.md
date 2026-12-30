# anydb_base

Grundläggande typer som delas av alla lager i anydb: organisations- och objektsidentifierare, behörighetsflaggor, nyckelintervall, versionstidsstämplar, PostgreSQLs numeriska typer, nollkopierade `Datum`, kolumnbaserade mikropartier samt enhetlig felhantering.

Denna modul är endast beroende av `anydb_int` och utför inga I/O-operationer. Överordnade moduler använder den för att beskriva organisationsisolering, gränser för nyckelutrymmet, nätverkstransporttyper samt felsemantik.

`OwnedDatum`, `SqlDecimal` och tidsstämpeltyper används samtidigt av SQL-motorn, radkodningen i `core/tuple` samt avkodningsvägen i `kv/tikv`. Därför delas beroenden för högupplösta decimaltal och tidsrelaterade typer på crate-nivå och delas inte upp i olika funktioner per SQL-dialekt.

## Mätning av CPU per anrop

`cpu::CpuMeter` läser trådens CPU-klocka vid start och slut av asynkrona uppgifter. Tid som spenderas med att vänta på nätverk eller lås räknas inte. Standardgränsen för CPU-tid per anrop för hanterade tjänsters standardgrupp är 1 sekund.

`UsageSlice` är en fast post på 128 bytes som arbetskärnan överlämnar till insamlaren. `user_id` är en stabil databasanvändar-ID vid autentisering; noll betyder att användaren inte är tilldelad. `cpu_ns` sparar trådens CPU-nanosekunder, som sedan sammanställs per användare och omräknas. Inloggade roller och diagnostiska räknare i mikrosekunder ingår inte i debiteringen.

## Användningsexempel

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organisation 0 är reserverad för systemkataloger; affärsorganisationer måste ha ett värde som inte är noll.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Sluten vänster och öppen höger gräns: [prefix, strinc(prefix)); ett prefix bestående enbart av 0xFF kan utökas till slutet av nyckelutrymmet.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQLs numeriska typer stöder NaN samt positiv och negativ oändlighet.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolumnbaserade mikropartier lagrar kolumner med fast bredd och använder en separat bitmap för att registrera nullvärden.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Gränssnitt

### Identitet och behörighet

- `OrgId`: organisationsidentifierare av typen `u64`; `SYS` motsvarar 0 och är reserverad för systemkataloger. `check_user` nekar åtkomst till systemorganisationen.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifierare för fyranivå-namnrymder och katalogobjekt.
- `RoleScope`: en rolls administrationsomfattning — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Denna definition är unik i hela kodbasen och tillhandahåller metoderna `to_u8` / `from_u8` för kodning och avkodning av metadata.
- `StorageEpoch`: lagringsgeneration. `advance` används för att implementera O(1)-trunkering och isolera föråldrade uppgifter.
- `PrivFlag`: behörighetsflaggor som motsvarar `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` och `MAINTAIN`. Bitvisa operationer samt kombinationen `ALL` stöds.

### Lagringslagerisering

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; standardvärdet för varma vägar är `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: stratifierings- och skrivpolicy för `Copy`; `HOT_ONLY` är standardvärdet utan extra kostnad; `is_hot_only` och `allows_write` är `const fn`; både `Cold` och `ReadOnly` nekar skrivningar.

### Nyckelintervall

- `KeyBound`: tre typer av ändpunkter — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: ett halvöppet intervall `[begin, end)`; tillhandahåller `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` och `fingerprint`.
- `strinc`: den direkta efterföljaren till ett prefix; ett tomt prefix eller ett prefix bestående enbart av `0xFF` returnerar `None`.

### Version och keyspace

- `Tso`: en 64-bitars monotont ökande tidsstämpelgenerator som tilldelas av TiKV PD (46 bitar för fysiska millisekunder högst upp + 18 bitar för en logisk räknare längst ner); tillhandahåller `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: ett 24-bitars kluster-nyckelutrymme-ID för validering av TiKV API v2 (övre gräns `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` returnerar 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` returnerar en exklusiv övre gräns, där det sista nyckelutrymmet returnerar `[b'y']` för att följa TiKV:s regel om att `end_key` inte får vara tom.
- `KeyPrefix`: ett inlinat fysiskt nyckelprefix på stacken (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); tillhandahåller `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` och `range`.
- `RootScope`: en isoleringsscope på klusternivå för TiKV, som inkluderar `Default` (`"anydb"`), `Named` (skapas med `named`; validerar att namnet inte är tomt och inte innehåller `'/'`) samt `Id(KeyspaceId)`.

### Numeriska typer

- `PgNumeric`: ändliga decimaltal samt `NaN`, `Infinity` och `-Infinity`; sorteringen följer PostgreSQL; stöder parsning, formatering och avrundning halvvägs från noll.
- `SqlType`: inbyggda typer i PostgreSQL 19, osignerade och breda utökningstyper (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), samt MariaDBs och Oracles `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` möjliggör ömsesidig omvandling, och utökningstyperna bär även mappningar för framåt- och bakåtriktade array-OID:er.
- `OidMap`: PostgreSQLs ursprungliga OID:n samt det fasta utökade intervallet `EXT_BASE`.

### Datamodell

- `Datum<'a>`: möjliggör nollkopieringsavkodning för text, bytesträngar och numeriska värden; inkluderar även `Date` (antal dagar sedan Unix-eran), `Time` / `TimeTz` (mikrosekunder), `Interval`, `Vector`, `Oid` och `Jsonb`.
- `OwnedDatum`: äger text, bytesträngar och vektorer; kan återanvändas som `Datum`.
- PostgreSQL-typen `interval`, representerad av tre komponenter: månad, dag och mikrosekunder. Månad och dag är tidsmått baserade på en kalender, inte värden motsvarande en fast tidsperiod.
- En radstruktur som direkt inkorporerar 16 värden i en `SmallVec`.
- Innehåller buffertar för kolumner med fast bredd, en nullbitvektor samt `SelVec` för val av aktiva rader; `SelVec` stöder både fullständigt val och bitmasker.

### Timeout

- Fem kategorier av tidsgränser – för anrop, transaktioner, inaktivitet inom transaktioner, låsväntan och sessionsinaktivitet. `sqlstate` och `message` motsvarar SQLSTATE respektive det ursprungliga meddelandetexten i PostgreSQL 19; `is_fatal` används för att skilja mellan `ERROR` och `FATAL`.
- Strikta övre gränser som tillämpas på organisations-, databas- eller rollnivå. `strict_multi_org` tillhandahåller standardvärden för isolering mellan flera organisationer; `0` innebär att ingen gräns gäller på den nivån. `validate_child` avvisar underordnade inställningar som är mindre restriktiva än förälderns; `validate_explicit_set` avvisar värden utanför intervallet samt explicit angivna `0` när förälderns värde inte är noll (använd `RESET` om arv önskas); `clamp_to` skärper en befintlig inställning vid körning så att den överensstämmer med förälderns övre gräns.
- Den tidsgräns som begärts för sessionen; `0` innebär att ingen tidsgräns begärts och att ingen icke-nollgräns kan kringgås.
- `resolve` väljer det minsta icke-nollvärdet bland de fyra nivåerna: sessionsbegäran, organisation, databas och roll; `lock_ttl_cap_ms` bestäms endast av de tre sistnämnda nivåerna och har ingen global gräns på processnivå.
- `resolve_conn_limit`: väljer den minsta giltiga övre gränsen för antal anslutningar bland nivåerna organisation, databas och roll; `0` eller negativa värden innebär att ingen gräns gäller på den nivån eller att den ärvs från en överordnad nivå. Om ingen av de tre nivåerna har en inställd gräns returneras `0`.
- Innehåller tre uppsättningar `Instant`-tidsstämplar för anrop, transaktioner och lås, samt tillhandahåller `effective_deadline`, `remaining_ms`, `remaining_dur` och `expired_kind`. Vid kollision prioriteras låsets tidsgräns; transaktionens tidsgräns utlöses först eftersom den har nivån `FATAL`.

### Fel & Verktyg

- Klassificerad felinformation. `sqlstate` motsvarar PostgreSQLs SQLSTATE, `is_retryable` markerar om en konflikt kan försökas igen, och `to_pg_diag` omvandlar informationen till diagnostikdata för nätverksöverföring.
- Mappar fälten `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` i PostgreSQL v3:s `ErrorResponse`; tillhandahåller `with_detail`, `with_hint`, `with_position`, `with_object` samt konstruktorer för vanliga felscenarier.
- `pg_err`: 269 SQLSTATE-konstanter och 3 603 felmeddelandemallar som genererats från PostgreSQL 19 med `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` matchar meddelanden med hjälp av bokstavliga fragment och returnerar SQLSTATE.
- `Result<T>`: ett alias för ett resultat som alltid använder `Error`.
- `crc32`, `now_us`: registrerar kontrollsummor samt en grov klocka med mikrosekundprecision.
