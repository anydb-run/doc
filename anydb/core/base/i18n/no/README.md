# anydb_base

Grunnleggende typer som deles på tvers av alle lag i anydb: org- og objektidentifikatorer, privilegiebiter, nøkkelintervaller, versjonsstemple, PostgreSQL-tall, nullkopierte `Datum`, kolonnebaserte mikrobatcher og enhetlige feil.

Den avhenger bare av `anydb_int` og utfører ingen I/O. Øvre lag bruker den til å beskrive org-isolasjon, nøkkelromsgrenser, nettverkstyper og feilsemantikk.

`OwnedDatum`, `SqlDecimal` og tidsstempeltyper brukes samtidig av SQL-motoren, radkodingen i `core/tuple` og avkodingsstien i `kv/tikv`. Avhengighetene til desimaltall med høy presisjon og tid forblir derfor delte på crate-nivå og deles ikke opp i funksjoner per SQL-dialekt.

## Bruk

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 er reservert for systemkatalogen; forretningsorg må være ulik null.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Halvåpent intervall [prefix, strinc(prefix)); et prefix bestående utelukkende av 0xFF strekker seg til slutten av nøkkelrommet.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-tall støtter NaN og positiv/negativ uendelighet.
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

### Identitet og privilegier

- `OrgId`: en `u64`-identifikator for org; `SYS` er 0 og reservert for systemkatalogen. `check_user` avviser systemorg.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikatorer for firtrinnsnavnerom og katalogobjekter (`ScopeId` gir ledende isolasjon for delte maler i Modus A; `ColId` fungerer også som Fory Tag ID).
- `RoleScope`: den administrative rekkevidden til en rolle — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Dette er den eneste definisjonen i hele arkivet; `to_u8` / `from_u8` er tilgjengelige for koding og avkoding av metadata.
- `StorageEpoch`: lagringsgenerasjonen. `advance` brukes til O(1)-avkortning og for å isolere foreldede oppgaver.
- `PrivFlag`: privilegiebiter for `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` og `MAINTAIN`, med støtte for bitvise operasjoner og kombinasjonen `ALL`.

### Lagringslagdeling

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; den raske stien standardiseres til `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: lagdeling og skrivepolicy for `Copy`; `HOT_ONLY` er standardalternativet uten overhead; `is_hot_only` og `allows_write` er `const fn`; både `Cold` og `ReadOnly` avviser skriveoperasjoner.

### Nøkkelintervall

- `KeyBound`: tre typer endepunkter — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: halvåpent intervall `[begin, end)`; tilbyr `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` og `fingerprint`.
- `strinc`: umiddelbar etterfølger av et prefiks; returnerer `None` for et tomt prefiks eller et prefiks bestående utelukkende av `0xFF`.

### Versjon og nøkkelrom

- `Tso`: en 64-biters monoton Timestamp Oracle som allokeres av TiKV PD (46 bit for høyreordens fysiske millisekunder + 18 bit for lavereordens logisk teller); tilbyr `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validerer den 24-biters klusternøkkelrom-ID-en for TiKV API v2 (øvre grense `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` returnerer 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` gir den eksklusive øvre grensen og returnerer `[b'y']` for det siste nøkkelrommet for å overholde TiKV-regelen om ikke-tom `end_key`.
- `KeyPrefix`: fysisk nøkkelprefiks i en innebygd stabel (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); tilbyr `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` og `range`.
- `RootScope`: isoleringsscope på klusternivå i TiKV, som inneholder `Default` (`"anydb"`), `Named` (opprettet via `named`; valideres for å være ikke-tomt og uten `'/'`) og `Id(KeyspaceId)`.

### Tall og typer

- `PgNumeric`: endelige desimaltall samt `NaN`, `Infinity`, `-Infinity`; sortering følger PostgreSQL; støtter parsing, formatering og avrunding med halvvekt bort fra null.
- `SqlType`: innebygde typer i PostgreSQL 19, usignede og brede utvidede typer (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), samt MariaDB- og Oracle-typer `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` er toveis, og utvidede typer inneholder også kartlegginger fremover og bakover for array-OID-er.
- `OidMap`: PostgreSQL-native OID-er og det faste utvidelsesområdet `EXT_BASE`.

### Datamodell

- `Datum<'a>`: låner tekst, bytestrenger og tallverdier for avkoding uten kopiering; omfatter også `Date` (dager siden Unix-epoken), `Time` / `TimeTz` (mikrosekunder), `Interval`, `Vector`, `Oid` og `Jsonb`.
- `OwnedDatum`: eier tekst, bytestrenger og vektorer, og kan lånes på nytt som `Datum`.
- `PgInterval`: Trekomponentrepresentasjon av PostgreSQLs `interval` i måneder, dager og mikrosekunder, der måneder og dager er kalenderbaserte størrelser snarere enn faste tidsvarigheter.
- `RowSlice<'a>`: En rad som inline-lagrer 16 verdier i en `SmallVec`.
- `BatchChunk`: En fastbredde kolonnebuffer, nullbitkart og `SelVec` for valg av aktive rader; `SelVec` støtter velg alle og bitmaske.

### Tidsavbrudd

- `TimeoutKind`: Fem kategorier for tidsavbrudd – setning, transaksjon, inaktiv i transaksjon, venting på lås og inaktiv økt. `sqlstate` og `message` kartlegges til PostgreSQL 19s SQLSTATE og den opprinnelige meldingsteksten; `is_fatal` skiller mellom `ERROR` og `FATAL`.
- `TimeoutCeiling`: En fast øvre grense som pålegges på organisasjons-, database- eller rollenivå. `strict_multi_org` angir standardverdien for isolering mellom flere organisasjoner; `0` betyr ingen begrensning på det nivået. `validate_child` avviser en innstilling på barnenivå som er løsere enn foreldrenivåets; `validate_explicit_set` avviser både verdier utenfor området og en eksplisitt `0` når foreldrenivået er ulik null (bruk `RESET` for å arve i stedet); `clamp_to` strammer eksisterende innstillinger under kjøring inn til foreldrenivåets øvre grense.
- `TimeoutCfg`: Tidsavbruddsverdien som økten har foreslått; `0` betyr at den ikke er foreslått og kan ikke omgå noen øvre grense som er ulik null.
- `EffectiveTimeout`: `resolve` velger den minste ikke-null-verdien på tvers av de fire nivåene: øktforespørsel, organisasjon, database og rolle; `lock_ttl_cap_ms` bestemmes utelukkende av de tre sistnevnte nivåene, uten noen global grense på prosessnivå.
- `resolve_conn_limit`: Velger den minste effektive begrensningen for tilkoblinger blant organisasjons-, database- og rollenivåene; `0` eller en negativ verdi betyr ingen begrensning eller arving på det nivået. Hvis ingen av de tre nivåene angir en begrensning, returneres `0`.
- `TimeoutBudget`: Tre sett med `Instant`-frister for setninger, transaksjoner og låser, som eksponerer `effective_deadline`, `remaining_ms`, `remaining_dur` og `expired_kind`. Ved likhet prioriteres låsetidsavbrudd; transaksjonstidsavbrudd rapporteres først fordi de er `FATAL`.

### Feil og hjelpemidler

- `Error`: Kategoriserte feil. `sqlstate` kartlegges til PostgreSQLs SQLSTATE, `is_retryable` markerer konflikter som kan forsøkes på nytt, og `to_pg_diag` konverterer til en diagnostikk som sendes over nettverket.
- `PgDiag`: Kartlegger feltene `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` i PostgreSQL v3s `ErrorResponse`; tilbyr `with_detail`, `with_hint`, `with_position`, `with_object` og konstruktorer for vanlige feilsituasjoner.
- `pg_err`: 269 SQLSTATE-konstanter og 3 603 feilmeldingsmaler generert fra PostgreSQL 19 av `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` matcher meldinger med bokstavelige fragmenter og returnerer SQLSTATE-verdien.
- `Result<T>`: Et resultatalias som alltid bruker `Error`.
- `crc32`, `now_us`: Registrerer kontrollsummer og en grovkornet klokke med mikrosekundoppløsning.
