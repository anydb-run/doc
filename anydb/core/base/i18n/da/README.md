# anydb_base

De fælles grundlæggende typer for alle anydb-lag: tenant- og objektidentifikatorer, tilladelsesbit, nøgleintervaller, versionsstempler, PostgreSQL-tal, nul-kopi `Datum`, kolonnebaserede mikrobatches og fælles fejl.

Det afhænger kun af `anydb_int` og udfører ingen IO. Overliggende lag bruger det til at beskrive tenant-isolation, grænser for nøgleområdet, wire-typer og fejlsemantik.

`OwnedDatum`, `SqlDecimal` og tidsstempeltyper bruges samtidig af SQL-motoren, rækkekodningen i `core/tuple` og afkodningsstien i `kv/tikv`. Derfor holdes højpræcisionsdecimaler og tidsafhængigheder delt på crate-niveau, uden at funktionerne opdeles efter SQL-dialekt.

## Brug

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Tenant 0 er reserveret til systemkataloger; forretningstenants skal være ikke-nul.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Halvåbent interval [prefix, strinc(prefix)); et helt 0xFF-præfiks strækker sig til slutningen af nøgleområdet.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric understøtter NaN samt positiv og negativ uendelig.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolonnebaserede mikrobatches gemmer kolonner med fast bredde og registrerer null-værdier med et separat bitmap.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Grænseflader

### Identifikatorer og tilladelser

- `TenantId`: `u64`-tenant-id; `SYS` er 0 og reserveret til systemkataloger; `check_user` afviser systemtenants.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikatorer for fire niveauer af navnerum og katalogobjekter (`ScopeId` bruges til præfiks-isolation af delte skabeloner i Mode A, og `ColId` bruges også som Fory Tag ID).
- `RoleScope`: rollens administrative rækkevidde, `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`, defineret entydigt i hele repositoryet; `to_u8` / `from_u8` bruges til metadata-kodning/-afkodning.
- `StorageEpoch`: lagringsgeneration; `advance` bruges til O(1)-trunkering og isolering af gamle opgaver.
- `PrivFlag`: tilladelsesbitene `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`, som understøtter bitvise operationer og `ALL`-kombination.

### Lagringsniveauer

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; den varme sti bruger som standard `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: lagdeling og skrivepolitik for `Copy`; `HOT_ONLY` er standardværdien uden overhead, og `is_hot_only` samt `allows_write` er `const fn`; både `Cold` og `ReadOnly` afviser skrivning.

### Nøgleintervaller

- `KeyBound`: tre slags endepunkter: `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: et halvåbent interval `[begin, end)` med `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` og `fingerprint`.
- `strinc`: den umiddelbare efterfølger til et præfiks; et tomt præfiks eller et helt `0xFF`-præfiks returnerer `None`.

### Versioner og nøgleområder

- `Tso`: en 64-bit monoton Timestamp Oracle tildelt af TiKV PD (de øverste 46 bit er fysiske millisekunder + de nederste 18 bit er en logisk tæller); tilbyder `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validerer 24-bit cluster-keyspace-ID for TiKV API v2 (øvre grænse `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` udsender 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` angiver den eksklusive øvre grænse, og for det sidste keyspace returneres `[b'y']` for at matche TiKVs regel om ikke-tom `end_key`.
- `KeyPrefix`: fysisk nøglepræfiks lagret på inline-stak (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); tilbyder `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` og `range`.
- `RootScope`: rodisolationsdomæne på TiKV-klyngeniveau, omfatter `Default` (`"anydb"`), `Named` (`named` konstruerer og validerer, at den er ikke-tom og ikke indeholder `'/'`) og `Id(KeyspaceId)`.

### Tal og typer

- `PgNumeric`: endelige decimaltal plus `NaN`, `Infinity`, `-Infinity`; sorteringen følger PostgreSQL; understøtter parsing, formatering og afrunding halvt væk fra nul.
- `SqlType`: indbyggede typer i PostgreSQL 19, usignerede typer og udvidede typer med høj bitbredde (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`) samt MariaDB- og Oracle-typerne `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` giver tovejsmapping, og udvidede typer tilbyder samtidig både frem- og tilbagemapping af array-OID'er.
- `OidMap`: PostgreSQLs native OID'er og det faste udvidelsesinterval `EXT_BASE`.

### Datamodel

- `Datum<'a>`: låner tekst, bytestrenge og numeriske værdier til nul-kopiafkodning; har desuden `Date` (dage siden Unix-epoken), `Time` / `TimeTz` (mikrosekunder), `Interval`, `Vector`, `Oid` og `Jsonb`.
- `OwnedDatum`: ejer tekst, bytestrenge og vektorer og kan genlånes som `Datum`.
- `PgInterval`: PostgreSQLs `interval` repræsenteret i tre dele: måneder, dage og mikrosekunder; måneder og dage er kalendariske størrelser og ikke faste varigheder.
- `RowSlice<'a>`: En række, der inline-lagrer 16 værdier i `SmallVec`.
- `BatchChunk`: Buffer til kolonner med fast bredde, null-bitmap og `SelVec` til valg af aktive rækker; `SelVec` understøtter både vælg-alle og bitmasker.

### Tidsgrænser

- `TimeoutKind`: Fem typer tidsgrænser: sætning, transaktion, inaktivitet i transaktion, låsevent og sessionsinaktivitet. `sqlstate` og `message` svarer til henholdsvis SQLSTATE og originalteksten i PostgreSQL 19, mens `is_fatal` skelner mellem `ERROR` og `FATAL`.
- `TimeoutCeiling`: En fast øvre grænse, der kan pålægges på tenant-, database- eller rolleniveau. `strict_multi_tenant` angiver standardværdien for isolation mellem flere tenants; `0` betyder, at der ikke er nogen grænse på det pågældende niveau. `validate_child` afviser konfigurationer i underlag, der er mindre restriktive end overlaget. `validate_explicit_set` afviser både værdier, der overskrider grænsen, og eksplicitte `0`-værdier, når overlagets værdi ikke er nul (i stedet bruges `RESET` til arv). `clamp_to` skærper en eksisterende konfiguration til overlagets grænse under kørsel.
- `TimeoutCfg`: Den tidsgrænse, som sessionen anmoder om. `0` betyder, at der ikke er anmodet om nogen tidsgrænse, og værdien kan ikke omgå nogen ikke-nulgrænse.
- `EffectiveTimeout`: `resolve` vælger den mindste ikke-nulværdi blandt sessionens anmodning samt tenant-, database- og rolleniveauet. `lock_ttl_cap_ms` bestemmes udelukkende af de tre sidstnævnte niveauer; der findes ingen global grænse på procesniveau.
- `resolve_conn_limit`: Vælger den mindste gyldige øvre grænse for forbindelser blandt tenant-, database- og rolleniveauet. `0` og negative tal betyder, at det pågældende niveau er ubegrænset eller arver værdien. Hvis ingen af de tre niveauer angiver en grænse, returneres `0`.
- `TimeoutBudget`: Tre sæt `Instant`-fristtider for sætninger, transaktioner og låse. Tilbyder `effective_deadline`, `remaining_ms`, `remaining_dur` og `expired_kind`. Ved lighed prioriteres låse, og transaktionsgrænser rapporteres først, fordi de er `FATAL`.

### Fejl og værktøjer

- `Error`: Klassificerede fejl. `sqlstate` kortlægger til PostgreSQL SQLSTATE, `is_retryable` markerer genoptagelige konflikter, og `to_pg_diag` konverterer til en online-diagnose.
- `PgDiag`: Kortlægger felterne `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` i PostgreSQL v3 `ErrorResponse`. Tilbyder `with_detail`, `with_hint`, `with_position`, `with_object` samt konstruktorer til hyppigt forekommende fejl.
- `pg_err`: 269 SQLSTATE-konstanter og 3603 fejltemplater genereret fra PostgreSQL 19 af `tool/pgErrSync.js`. `lookup_errmsg_sqlstate` matcher meddelelser efter tekstfragmenter og returnerer SQLSTATE.
- `Result<T>`: Et resultat-alias, der konsekvent bruger `Error`.
- `crc32`, `now_us`: Checksum-verifikation samt et grovkornet ur med mikrosekundpræcision.
