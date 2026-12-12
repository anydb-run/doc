# anydb_base

Felles basertyper som deles mellom alle lag i anydb: identifikatorer for leietakere og objekter, tillatelsesbiter, nøkkelintervaller, versjonstidsstempel, PostgreSQL-tallverdier, nullkopierte `Datum`, kolonnebaserte mikrobatcher og enhetlig feilhåndtering.

Den avhenger bare av `anydb_int` og utfører ikke IO. Overordnede lag bruker den til å beskrive leietakerisolasjon, grenser for nøkkelrommet, online-typer og feilsemantikk.

`OwnedDatum`, `SqlDecimal` og tidsstempeltyper brukes samtidig av SQL-motoren, radkodingen i `core/tuple` og avkodingsstien i `kv/tikv`. Derfor holdes høypresisjonsdesimaler og tidsavhengigheter delt på crate-nivå, uten at funksjonene splittes etter SQL-dialekt.

## Bruk

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Leietaker 0 er reservert for systemkatalogen; forretningsleietakere må ha en verdi ulik null.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Halvåpent intervall [prefix, strinc(prefix)); et prefix bestående utelukkende av 0xFF strekker seg til slutten av nøkkelrommet.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric støtter NaN samt positiv og negativ uendelig.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolonnebaserte mikrobatcher lagrer kolonner med fast bredde og bruker en separat bitmap for å registrere nullverdier.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Grensesnitt

### Identifikatorer og tillatelser

- `TenantId`: `u64`-identifikator for leietakere, der `SYS` er 0 og reservert for systemkatalogen; `check_user` avslår systemleietakere.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikatorer for fire nivåer av navnerom og katalogobjekter (`ScopeId` brukes til å isolere innledende deler av delte maler i Mode A, og `ColId` brukes også som Fory Tag ID).
- `RoleScope`: administrativ rekkevidde for roller, med `ClusterSuperuser`, `TenantAdmin` og `DatabaseScoped`. Defineres unikt i hele lageret; `to_u8` / `from_u8` brukes til kodning og avkoding av metadata.
- `StorageEpoch`: lagringsgenerasjon; `advance` brukes til O(1)-avskjæring og isolering av gamle oppgaver.
- `PrivFlag`: tillatelsesbitene `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` og `MAINTAIN`, med støtte for bitvise operasjoner og kombinasjonen `ALL`.

### Lagdelt lagring

- `StorageTier`: `Hot`, `Hybrid` og `Cold`; varmestien bruker som standard `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly` og `ReadOnly`.
- `TierPolicy`: lagdeling og skrivepolicy for `Copy`; `HOT_ONLY` er standardverdien uten ekstra kostnader, og `is_hot_only` og `allows_write` er `const fn`; både `Cold` og `ReadOnly` avslår skriveroperasjoner.

### Nøkkelintervaller

- `KeyBound`: tre typer endepunkter – `Unbounded`, `Included` og `Excluded`.
- `KeyRange`: halvåpent intervall `[begin, end)` med `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` og `fingerprint`.
- `strinc`: den umiddelbare etterfølgeren til et prefix; et tomt prefix eller et prefix bestående utelukkende av `0xFF` returnerer `None`.

### Versjoner og nøkkelrom

- `Tso`: en 64-biters monoton Timestamp Oracle tildelt av TiKV PD (de øvre 46 bitene representerer fysiske millisekunder, og de nedre 18 bitene en logisk teller). Tilbyr `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validerer den 24-biters keyspace-ID-en for TiKV API v2 (øvre grense `MAX_KEYSPACE_ID = 0x00FF_FFFF`). `api_v2_prefix` returnerer 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` angir en eksklusiv øvre grense, og en keyspace med siste bit satt returnerer `[b'y']` for å samsvare med TiKV-regelen om at `end_key` ikke må være tom.
- `KeyPrefix`: det fysiske nøkkelprefixet som lagres i en inline-stabel (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`). Tilbyr `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` og `range`.
- `RootScope`: det klusterbaserte rotisolationsområdet for TiKV, som omfatter `Default` (`"anydb"`), `Named` (konstruert med `named` og validert for å være ikke-tomt og ikke inneholde `'/'`) og `Id(KeyspaceId)`.

### Tallverdier og typer

- `PgNumeric`: endelig presisjonstall med `NaN`, `Infinity` og `-Infinity`; sorteringen følger PostgreSQL. Støtter parsing, formatering og avrunding med halve enheter bort fra null.
- `SqlType`: innebygde typer i PostgreSQL 19, usignerte typer og utvidelser med høy bitbredde (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), samt `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob` fra MariaDB og Oracle. `oid` / `from_oid` gir toveis kartlegging, og utvidede typer tilbyr også direkte kartlegging av tilhørende array-OID-er.
- `OidMap`: nativ PostgreSQL-OID og det faste utvidelsesintervallet `EXT_BASE`.

### Datamodell

- `Datum<'a>`: låner tekst, bytestrømmer og tallverdier for nullkopiert avkoding. Omfatter også `Date` (dager siden Unix-epoken), `Time` / `TimeTz` (mikrosekunder), `Interval`, `Vector`, `Oid` og `Jsonb`.
- `OwnedDatum`: eier tekst, bytestrømmer og vektorer og kan låne dem ut igjen som `Datum`.
- `PgInterval`: PostgreSQLs `interval` representert med tre deler – måneder, dager og mikrosekunder. Måneder og dager er kalenderbaserte størrelser, ikke faste tidsvarianter.
- `RowSlice<'a>`: Rad med 16 inline-verdier i `SmallVec`.
- `BatchChunk`: Fastbredde-kolonpuffer, nullverdi-bitmap og aktiv radvelg med `SelVec`; `SelVec` støtter fullvalg og bitmaske.

### Tidsgrenser

- `TimeoutKind`: Fem tidsgrenstyper: statement, transaksjon, inaktivitet i transaksjon, låsevent og inaktivitet i sesjon; `sqlstate` og `message` samsvarer med SQLSTATE og originaltekst i PostgreSQL 19, `is_fatal` skiller mellom `ERROR` og `FATAL`.
- `TimeoutCeiling`: Hardt tak pålagt av ethvert nivå: tenant, database eller rolle; `strict_multi_tenant` gir standardverdier for multi-tenant-isolasjon; `0` betyr at nivået har intet tak. `validate_child` forkaster barnnivå-konfigurasjoner bredere enn forelder, `validate_explicit_set` forkaster både verdier utover grensen og eksplisitt `0` når forelder er ulik null (bruk `RESET` for arv), `clamp_to` strammer eksisterende konfigurasjon ved kjørstid i henhold til forelder.
- `TimeoutCfg`: Tidsgrenseverdi requestet av sesjonen; `0` betyr ikke requestet, kan ikke omgå noe ikke-null tak.
- `EffectiveTimeout`: `resolve` henter den laveste ikke-null-verdien blant sesjonsforespørsel, tenant, database og rolle (fire nivåer); `lock_ttl_cap_ms` bestemmes kun av de tre siste nivåene, det finnes ingen prosessnivå global tak.
- `resolve_conn_limit`: Henter laveste gyldige tilkoblingstak blant tenant, database og rolle; `0` og negative tall betyr at nivået er ubegrenset eller arves, returnerer `0` hvis ingen av de tre nivåene har tak.
- `TimeoutBudget`: Tre sett med `Instant` frister for statement, transaksjon og lås; tilbyr `effective_deadline`, `remaining_ms`, `remaining_dur` og `expired_kind`; ved uavgjort lås prioriteres, transaksjonstidsgrrense rapporteres først pga. `FATAL`.

### Feil og verktøy

- `Error`: Klassifisert feil, `sqlstate` kartlegges til PostgreSQL SQLSTATE, `is_retryable` markerer gjenntagen konflikt, `to_pg_diag` konverteres til online diagnostikk.
- `PgDiag`: Kartlegger feltene `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` fra PostgreSQL v3 `ErrorResponse`, tilbyr `with_detail`, `with_hint`, `with_position`, `with_object` samt konstruktører for vanlige feilmeldinger.
- `pg_err`: 269 SQLSTATE-konstanter og 3603 feilmeldingsmal generert fra PostgreSQL 19 av `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` samsvarer meldinger med bokstavelige fragmenter og returnerer SQLSTATE.
- `Result<T>`: Resultatalias som alltid bruker `Error`.
- `crc32`, `now_us`: Sjekksumkontroll og mikrosekund-nøyaktig grovkornet klokk.
