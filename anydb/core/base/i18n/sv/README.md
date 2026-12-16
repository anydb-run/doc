# anydb_base

Grundläggande typer som delas av alla lager i anydb: org- och objektidentifierare, behörighetsbitar, nyckelintervall, tidsstämplar, PostgreSQL-numeric, nollkopierade `Datum`, kolumnvisa mikropartier och enhetliga fel.

Den är endast beroende av `anydb_int` och utför ingen I/O. Övre lager använder den för att beskriva org-isolering, nyckelrymdens gränser, trådtyper och felsemantik.

`OwnedDatum`, `SqlDecimal` och tidsstämpeltyper används samtidigt av SQL-motorn, radkodningen i `core/tuple` och avkodningsvägen i `kv/tikv`. Beroenden för decimaler med hög precision och tidsdata förblir därför delade på crate-nivå och delas inte upp i funktioner per SQL-dialekt.

## Användning

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 är reserverad för systemkatalogen; affärsorg måste ha ett värde som inte är noll.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Halvöppet intervall [prefix, strinc(prefix)); ett prefix med enbart 0xFF sträcker sig till slutet av nyckelrymden.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric stöder NaN samt positiv och negativ oändlighet.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolumnvisa mikropartier lagrar kolumner med fast bredd och använder en separat bitmap för att registrera nullvärden.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Gränssnitt

### Identitet och behörigheter

- `OrgId`: en `u64`-identifierare för en org; `SYS` är 0 och reserverad för systemkatalogen. `check_user` avvisar systemorgen.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifierare för fyranivåns namnrymd och katalogobjekt (`ScopeId` tillhandahåller den inledande isoleringen för delade mallar i Mode A; `ColId` fungerar även som Fory Tag ID).
- `RoleScope`: en rolls administrativa räckvidd — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Det är den enda definitionen i hela arkivet; `to_u8` / `from_u8` tillhandahålls för kodning och avkodning av metadata.
- `StorageEpoch`: lagringens generation. `advance` används för O(1)-beskärning och för att isolera föråldrade uppgifter.
- `PrivFlag`: behörighetsbitar för `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` och `MAINTAIN`, med stöd för bitvisa operationer och kombinationen `ALL`.

### Lagringslagerisering

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; den heta sökvägen har som standard `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: lagerstruktur och skrivpolicy för `Copy`; `HOT_ONLY` är standardinställningen med noll overhead; `is_hot_only` och `allows_write` är `const fn`; både `Cold` och `ReadOnly` avvisar skrivingar.

### Nyckelintervall

- `KeyBound`: tre ändpunktstyper — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: halvöppet intervall `[begin, end)`; tillhandahåller `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` och `fingerprint`.
- `strinc`: det omedelbara efterföljande värdet efter ett prefix; returnerar `None` för ett tomt prefix eller ett prefix som enbart består av `0xFF`.

### Version och keyspace

- `Tso`: en 64-bitars monoton tidsstämpel-Oracle som tilldelas av TiKV PD (46 högreordinarie fysiska millisekundbitar + 18 lägreordinarie logiska räknarbitar); tillhandahåller `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validerar det 24-bitars klusterkeyspace-ID för TiKV API v2 (övre gränsen `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` ger 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` ger den exklusive övre gränsen och returnerar `[b'y']` för det sista keyspace:t för att matcha TiKVs regel om icke-tomt `end_key`.
- `KeyPrefix`: fysiskt nyckelprefix i en inlinad stack (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); tillhandahåller `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` och `range`.
- `RootScope`: TiKVs kluster-nivå rotisolationsscope, innehåller `Default` (`"anydb"`), `Named` (skapas via `named`; validerad som icke-tom och fri från `'/'`) samt `Id(KeyspaceId)`.

### Numeriska typer

- `PgNumeric`: ändliga decimaltal samt `NaN`, `Infinity`, `-Infinity`; ordningsföljden följer PostgreSQL; stöder parsning, formatering och avrundning halvt bort från noll.
- `SqlType`: PostgreSQL 19:s inbyggda typer, unsigned och breda utökade typer (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), samt MariaDB- och Oracle-typerna `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` är bidirektionella, och utökade typer har även direkt/invers array-OID-mappningar.
- `OidMap`: PostgreSQL:s inbyggda OID-område och fasta utökningsområdet `EXT_BASE`.

### Datamodell

- `Datum<'a>`: Lånar text, bytesträngar och numeriska värden för nulkopieringsavkodning; inkluderar även `Date` (dagar sedan Unix epoch), `Time` / `TimeTz` (mikrosekunder), `Interval`, `Vector`, `Oid` och `Jsonb`.
- `OwnedDatum`: Äger text, bytesträngar och vektorer och kan åter
- `PgInterval`: Trekomponentsrepresentation av PostgreSQL `interval` i månader, dagar och mikrosekunder, där månader och dagar är kalenderbaserade kvantiteter snarare än fasta tidsperioder.
- `RowSlice<'a>`: En rad som inlinear 16 värden i en `SmallVec`.
- `BatchChunk`: En fastbreddad kolumnbuffert, en null-bitmask och en `SelVec` för val av aktiva rader; `SelVec` stöder "välj alla" och bitmasker.

### Timeout

- `TimeoutKind`: Fem timeoutkategorier – anvisning, transaktion, inaktiv i transaktion, låsväntan och inaktiv session. `sqlstate` och `message` mappar till PostgreSQL 19:s SQLSTATE respektive ursprungliga meddelandetext; `is_fatal` skiljer mellan `ERROR` och `FATAL`.
- `TimeoutCeiling`: En hard övre gräns som införs på organisations-, databas- eller rollnivå. `strict_multi_org` anger standardvärdet för isolering mellan flera organisationer; `0` innebär ingen begränsning på den nivån. `validate_child` avvisar en inställning på barnnivå som är lösare än förälderns; `validate_explicit_set` avvisar både värden utanför intervallet och ett explicit `0` när förälderns värde är nollskilt (använd `RESET` för att istället ärva); `clamp_to` skärper befintliga inställningar vid körning till förälderns övre gräns.
- `TimeoutCfg`: Det timeoutvärde som sessionen begärt; `0` innebär att inget värde begärts och att det inte kan kringgå någon nollskild övre gräns.
- `EffectiveTimeout`: `resolve` väljer det minsta nollskilda värdet över de fyra nivåerna: sessionsbegäran, organisation, databas och roll; `lock_ttl_cap_ms` bestäms enbart av de tre sistnämnda nivåerna, utan någon global gräns på processnivå.
- `resolve_conn_limit`: Väljer den minsta effektiva anslutningsgränsen bland organisations-, databas- och rollnivåerna; `0` eller ett negativt värde innebär ingen gräns eller ärver på den nivån. Om ingen av de tre nivåerna har ställt in en gräns returneras `0`.
- `TimeoutBudget`: Tre uppsättningar `Instant`-tidsfrister för anvisningar, transaktioner och lås, som exponerar `effective_deadline`, `remaining_ms`, `remaining_dur` och `expired_kind`. Vid oavgjord prioritet ges lås-timeouts företräde; transaktions-timeouts rapporteras först eftersom de är `FATAL`.

### Fel & Verktyg

- `Error`: Kategoriserade fel. `sqlstate` mappar till PostgreSQLs SQLSTATE, `is_retryable` flaggar för återförsökbara konflikter, och `to_pg_diag` konverterar till en diagnostik som skickas över nätverket.
- `PgDiag`: Mappar fälten `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` i PostgreSQL v3:s `ErrorResponse`; tillhandahåller `with_detail`, `with_hint`, `with_position`, `with_object` samt konstruktörer för vanliga felscenarier.
- `pg_err`: 269 SQLSTATE-konstanter och 3 603 felmeddelandemallar genererade från PostgreSQL 19 av `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` matchar meddelanden med bokstavliga fragment och returnerar SQLSTATE:t.
- `Result<T>`: En resultatalias som alltid använder `Error`.
- `crc32`, `now_us`: Registrera kontrollsummor samt en grovt upplöst klocka med mikrosekundupplösning.
