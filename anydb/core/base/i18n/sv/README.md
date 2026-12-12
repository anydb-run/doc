# anydb_base

Grundläggande typer som delas av alla lager i anydb: tenant- och objektsidentifierare, behörighetsflaggor, nyckelintervall, versionsstämplar, PostgreSQL-tal, nollkopierade `Datum`, kolumnbaserade mikropartier och enhetlig felhantering.

Den är endast beroende av `anydb_int` och utför ingen IO. Överordnade lager använder den för att beskriva tenant-isolering, gränser för nyckelutrymmet

`OwnedDatum`, `SqlDecimal` och tidsstämpeltyper används samtidigt av SQL-motorn, radkodningen i `core/tuple` och avkodningsvägen i `kv/tikv`, så högprecisionsdecimaler och tidsberoenden hålls som delade på crate-nivå, utan att funktionerna delas upp efter SQL-dialekt.

## Användning

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Hyresgäst 0 reserveras för systemkatalogen; affärshyresgäster måste ha ett värde som inte är noll.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Halvöppet intervall [prefix, strinc(prefix)); ett prefix som enbart består av 0xFF sträcker sig till slutet av nyckelrummet.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric stöder NaN samt positiv och negativ oändlighet.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolumnbaserade mikropartier sparar kolumner med fast bredd och använder en separat bitmap för att registrera nullvärden.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Gränssnitt

### Identifierare och behörigheter

- `TenantId`: `u64`-baserad hyresgästanteckning, där `SYS` är 0 och reserveras för systemkatalogen; `check_user` nekar systemhyresgäster.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifierare för fyranivå-namnrymder och katalogobjekt (`ScopeId` används för att isolera inledande delar av delade mallar i Mode A, `ColId` används även som Fory Tag ID).
- `RoleScope`: rollens administrativa räckvidd med `ClusterSuperuser`, `TenantAdmin` och `DatabaseScoped`. Definitionen är unik för hela arkivet, och `to_u8` / `from_u8` används för kodning och avkodning av metadata.
- `StorageEpoch`: Lagergeneration; `advance` används för O(1)-trunkering och isolering av gamla uppgifter.
- `PrivFlag`: Behörighetsbitar för `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` och `MAINTAIN`, med stöd för bitvisa operationer och `ALL`-kombination.

### Lagringshierarki

- `StorageTier`: `Hot`, `Hybrid` och `Cold`; värmepathen använder som standard `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly` och `ReadOnly`.
- `TierPolicy`: Hierarki- och skrivpolicy för `Copy`; `HOT_ONLY` är standardvärdet utan extra kostnad, `is_hot_only` och `allows_write` är `const fn`; både `Cold` och `ReadOnly` nekar skrivningar.

### Nyckelintervall

- `KeyBound`: Tre typer av ändpunkter: `Unbounded`, `Included` och `Excluded`.
- `KeyRange`: Halvöppet intervall `[begin, end)`, tillhandahåller `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` och `fingerprint`.
- `strinc`: Direkt efterföljare till ett prefix; tomt prefix eller prefix bestående enbart av `0xFF` returnerar `None`.

### Versioner och nyckelutrymme

- `Tso`: 64-bitars monoton Timestamp Oracle tilldelad av TiKV PD (de 46 övre bitarna för fysiska ms + de 18 nedre bitarna för logisk räknare), tillhandahåller `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: Validerar 24-bitars kluster-nyckelutrymes-ID för TiKV API v2 (övre gräns `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` returnerar 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` anger en exklusiv övre gräns, sista nyckelutrymet returnerar `[b'y']` för att matcha TiKV:s regel om icke-tom `end_key`.
- `KeyPrefix`: Fysiskt nyckelprefix i inline-stacklagring (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), tillhandahåller `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` och `range`.
- `RootScope`: TiKV-klustrets isoleringsområde på rotnivå, inkluderar `Default` (`"anydb"`), `Named` (konstrueras med `named` och valideras för icke-tomt utan `'/`) och `Id(KeyspaceId)`.

### Numeriska värden och typer

- `PgNumeric`: Begränsade decimaltal plus `NaN`, `Infinity` och `-Infinity`; sorteringen följer PostgreSQL; stöder parsning, formatering och halv avrundning bort från noll.
- `SqlType`: Inbyggda typer i PostgreSQL 19, osignerade och utökade typer med stor bitbredd (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), samt `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` och `clob` från MariaDB och Oracle; `oid` / `from_oid` ger tvåvägs mappning, utökade typer tillhandahåller även direkta och omvända mappningar för array-OID.
- `OidMap`: PostgrexQL:s inbyggda OID och det fasta utökade intervallet `EXT_BASE`.

### Datamodell

- `Datum<'a>`: Lånar text, bytesträngar och numeriska värden för avkodning utan kopiering; även `Date` (dagar sedan Unix-epoken), `Time` / `TimeTz` (mikrosekunder), `Interval`, `Vector`, `Oid` och `Jsonb`.
- `OwnedDatum`: Äger text, bytesträngar och vektorer, kan återlånas som `Datum`.
- `PgInterval`: PostgreSQL `interval`s tredelade representation i månader, dagar och mikrosekunder; månader och dagar är kalenderbaserade storheter snarare än fasta tidsintervall.
- `RowSlice<'a>`: Rad med 16 inlinjade värden i `SmallVec`.
- `BatchChunk`: Kolumnbuffert med fast bredd, nullbitmappning och `SelVec`-val av aktiva rader; `SelVec` stöder allval och bitmask.

### Tidsgräns

- `TimeoutKind`: Fem typer av tidsgräns – fråga, transaktion, inaktiv i transaktion, väntan på lås och sessionsinaktivitet; `sqlstate` och `message` motsvarar respektive SQLSTATE och originaltext i PostgreSQL 19, `is_fatal` skiljer på `ERROR` och `FATAL`.
- `TimeoutCeiling`: Hård övre gräns som tillämpas på valfri nivå – tenant, database eller roll; `strict_multi_tenant` anger standardvärden för isolering i multitenantscenarier; `0` betyder att nivån saknar begränsning. `validate_child` avvisar konfiguration på en barnnivå som är bredare än föräldernivån; `validate_explicit_set` avvisar både värden utanför intervallet och explicit `0` (använd istället `RESET` för att ärv) när föräldernivån är icke-noll; `clamp_to` strammar in befintlig konfiguration vid körning utifrån föräldernivån.
- `TimeoutCfg`: Tidsgränsvärde begärt av sessionen; `0` betyder att ingen tidsgräns begärs och kan inte kringgå någon icke-noll-gräns.
- `EffectiveTimeout`: `resolve` tar det minsta icke-noll-värdet bland sessionens begäran samt nivåerna tenant, database och roll; `lock_ttl_cap_ms` bestäms enbart av de tre senare nivåerna – en processnivå global övre gräns existerar inte.
- `resolve_conn_limit`: Tar den minsta giltiga anslutningsgränsen bland nivåerna tenant, database och roll; `0` och negativa tal betyder att nivån är obegränsad eller arvas, och metoden returnerar `0` när ingen av de tre nivåerna anger en gräns.
- `TimeoutBudget`: Tre uppsättningar av `Instant`-förfallotider för fråga, transaktion och lås; tillhandahåller `effective_deadline`, `remaining_ms`, `remaining_dur` och `expired_kind`. Vid lika värden prioriteras lås, och transaktionstidsgränsens överskridande rapporteras först pga `FATAL`.

### Fel och verktyg

- `Error`: Kategoriserade fel; `sqlstate` mappar till PostgreSQL SQLSTATE, `is_retryable` markerar konfliktfel som kan återskickas och `to_pg_diag` konverterar till tråddiagnostik.
- `PgDiag`: Mappar fälten `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` i PostgreSQL v3 `ErrorResponse`; tillhandahåller `with_detail`, `with_hint`, `with_position`, `with_object` samt konstruktörer för vanliga felmeddelanden.
- `pg_err`: 269 SQLSTATE-konstanter och 3603 felmallar genererade av `tool/pgErrSync.js` från PostgreSQL 19; `lookup_errmsg_sqlstate` matchar meddelanden efter litterala fragment och returnerar SQLSTATE.
- `Result<T>`: Fast resultatalias som använder `Error`.
- `crc32`, `now_us`: Kontrollsumma för poster samt klocka med mikrosekunder som grov upplösning.
