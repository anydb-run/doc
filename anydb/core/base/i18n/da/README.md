# anydb_base

Grundtyper delagt af alle lag i anydb: organisations- og objektkendere, tilladelsesbit, nøgleintervaller, versionstidsstempler, PostgreSQL-taltyper, nulkopierede `Datum`, kolonnebaserede mikrobatches samt enhedlige fejl.

Dette modul afhænger kun af `anydb_int` og udfører ingen I/O-operationer. Overordnede moduler bruger det til at beskrive organisatorisk isolation, grænser for nøgleområdet, netværkstransmissionstyper samt fejlsemantik.

`OwnedDatum`, `SqlDecimal` og tidsstempeltyper bruges samtidig af SQL-motoren, rækkekodningen i `core/tuple` samt afkodningsstien i `kv/tikv`. Derfor holdes højpræcisions-decimaltyper og tidsrelaterede afhængigheder delte på crate-niveau og opdeles ikke i forskellige funktioner efter SQL-dialekt.

## Mål CPU-forbrug pr. anmodning

`cpu::CpuMeter` aflæser trådens CPU-klokke, når en asynkron opgave starter og afsluttes. Ventetid på netværk og låse medregnes ikke. Den standardgrupperede CPU-begrænsning i managed services er 1 sekund pr. kørsel.

`UsageSlice` er en fast 128-byte-post, som arbejdskernen afleverer til indsamleren. `user_id` er den stabile databasbrugers identifikator fra godkendelsen; nul betyder, at den ikke er tilknyttet. `cpu_ns` gemmer trådens CPU-nanosekunder, som først summeres pr. bruger og derefter omregnes. Login-roller og diagnostiske tællere i mikrosekunder medregnes ikke i forbruget.

## Eksempel på brug

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organisation 0 er reserveret til systemkataloger; forretningsorganisationer skal have en værdi ulig nul.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Intervallet er lukket til venstre og åbent til højre: [prefix, strinc(prefix)); et prefix bestående udelukkende af 0xFF kan udvides til slutningen af nøgleområdet.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-taltyper understøtter NaN samt positiv og negativ uendelighed.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolonnebaserede mikrobatches lagrer kolonner med fast bredde og bruger separate bitmaps til at registrere nuller.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Grænseflade

### Identitet og tilladelser

- `OrgId`: organisationskender af typen `u64`; `SYS` svarer til 0 og er reserveret til systemkataloger. `check_user` afviser systemorganisationen.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：Identifikatorer for fire niveauer af navnerum samt katalogobjekter.
- `RoleScope`: rollens administrationsområde — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Denne definition er unik i hele kodebasen; metoderne `to_u8` / `from_u8` understøtter kodning og afkodning af metadata.
- `StorageEpoch`: lagringsgeneration. `advance` bruges til at implementere O(1)-afkortning og isolere udløbne opgaver.
- `PrivFlag`: tilladelsesbit, der svarer til `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` og `MAINTAIN`. Bitvise operationer samt kombinationen `ALL` understøttes.

### Lagdeling af lageret

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; standardlaget for varme stier er `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: kopierings- og skrivestrategi for lagdeling; `HOT_ONLY` er standardværdien uden omkostninger; `is_hot_only` og `allows_write` er `const fn`; både `Cold` og `ReadOnly` afviser skrivning.

### Nøgleintervaller

- `KeyBound`: tre typer endepunkter — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: et halvåbent interval `[begin, end)`; tilbyder `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` og `fingerprint`.
- `strinc`: den umiddelbare efterfølger af et prefix; et tomt prefix eller et prefix bestående udelukkende af `0xFF` returnerer `None`.

### Version og nøgleområde

- `Tso`: en 64-bit monoton voksende tidsstempelgenerator tildelt af TiKV PD (46 bit for fysiske millisekunder + 18 bit for en logisk tæller); tilbyder `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validerer det 24-bit cluster-nøgleområde-ID i TiKV API v2 (øvre grænse `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` returnerer 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` returnerer en eksklusiv øvre grænse, og det sidste nøgleområde returnerer `[b'y']` for at overholde TiKV-reglen om en ikke-tom `end_key`.
- `KeyPrefix`: et inline-lagret fysisk nøgleprefix (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); tilbyder `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` og `range`.
- `RootScope`: isoleringsscope på TiKV-cluster-niveau, som omfatter `Default` (`"anydb"`), `Named` (oprettes med `named`; validerer, at værdien ikke er tom og ikke indeholder `'/'`) samt `Id(KeyspaceId)`.

### Numeriske typer

- `PgNumeric`: endelige decimaltal samt `NaN`, `Infinity`, `-Infinity`; sorteringen følger PostgreSQL; understøtter fortolkning, formatering og afrunding med halvt væk fra nul.
- `SqlType`: indbyggede typer i PostgreSQL 19, usignede og bredt udvidede typer (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`) samt MariaDB- og Oracle-typerne `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` understøtter gensidig konvertering, og udvidede typer medfører desuden en fremadgående og omvendt mapning af array-OID'er.
- `OidMap`: de oprindelige OID'er i PostgreSQL samt det faste udvidede interval `EXT_BASE`.

### Datamodel

- `Datum<'a>`: Låner tekst, byte-strømme og numeriske værdier til nul-kopi-dekodning; omfatter desuden `Date` (dage siden Unix-epoken), `Time` / `TimeTz` (mikrosekunder), `Interval`, `Vector`, `Oid` og `Jsonb`
- `OwnedDatum`: Besidder tekst, byte-strømme og vektorer, og kan genlånas som `Datum`
- En PostgreSQL `interval`-type, der består af tre komponenter – måneder, dage og mikrosekunder; måneder og dage er kalenderbaserede tidsmængder, ikke værdier med fast varighed
- En rækkestuktur, der inline-lagrer op til 16 værdier direkte i en `SmallVec`
- Omfatter buffere til fastbredde-kolonner, et null-bitfelt samt en `SelVec` til valg af aktive rækker; `SelVec` understøtter både vælg-alle og bitmasker

### Tidsgrænser

- Fem kategorier af tidsgrænser – sætning, transaktion, inaktivitet inden for transaktion, ventetid på lås og inaktiv session. `sqlstate` og `message` svarer til henholdsvis SQLSTATE og den oprindelige meddelelsestekst i PostgreSQL 19; `is_fatal` bruges til at skelne mellem `ERROR` og `FATAL`.
- Strenge øvre grænser, der pålægges på organisations-, database- eller rolleniveau. `strict_multi_org` angiver standardværdien for isolering mellem flere organisationer; `0` betyder, at der ikke er nogen begrænsning på dette niveau. `validate_child` afviser underordnede indstillinger, der er mere lempelige end forældreniveauets; `validate_explicit_set` afviser værdier uden for det tilladte interval samt eksplicit angivne `0`, når forældreniveauet ikke er nul (brug `RESET`, hvis arving ønskes); `clamp_to` skærper en eksisterende indstilling under kørsel, så den overholder forældreniveauets øvre grænse.
- Den tidsgrænse, som sessionen anmoder om; `0` betyder, at der ikke er anmodet om nogen tidsgrænse, og at ingen ikke-nul-grænser kan omgås.
- `resolve` vælger den mindste ikke-nul-værdi blandt sessionens anmodning samt organisations-, database- og rolleniveauet; `lock_ttl_cap_ms` bestemmes udelukkende af de tre sidstnævnte niveauer og har ingen global procesgrænse.
- `resolve_conn_limit`: Vælger den mindste gyldige øvre grænse for antallet af forbindelser blandt organisations-, database- og rolleniveauet; `0` eller negative værdier betyder, at der ikke er nogen begrænsning på dette niveau, eller at den arves fra overordnet niveau. Hvis ingen af de tre niveauer har en begrænsning, returneres `0`.
- Indeholder tre grupper af `Instant`-fristpunkter for sætninger, transaktioner og låse og tilbyder `effective_deadline`, `remaining_ms`, `remaining_dur` og `expired_kind`. Ved sammenfald prioriteres låsets tidsgrænse; transaktionens tidsgrænse udløbes først, fordi den har niveauet `FATAL`.

### Fejl og hjælpefunktioner

- Klassificeringsfejl. `sqlstate` svarer til PostgreSQLs SQLSTATE, `is_retryable` markerer genfortsættelige konflikter, og `to_pg_diag` konverterer dem til diagnostiske oplysninger til netværkskommunikation.
- Mapper felterne `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` i PostgreSQL v3 `ErrorResponse`; tilvejebringer konstruktorer for `with_detail`, `with_hint`, `with_position`, `with_object` samt almindelige fejlscenarier.
- `pg_err`: 269 SQLSTATE-konstanter og 3.603 fejlmeddelelsesskabeloner genereret af `tool/pgErrSync.js` fra PostgreSQL 19; `lookup_errmsg_sqlstate` matcher meddelelser via bogstavelige fragmenter og returnerer SQLSTATE.
- `Result<T>`: Et resultat-alias, der altid bruger `Error`.
- `crc32`, `now_us`: Registrering af kontrolsummer samt et grovkornet ur med mikrosekundpræcision.
