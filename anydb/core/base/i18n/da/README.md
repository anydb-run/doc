# anydb_base

Grundlæggende typer, der deles på tværs af alle lag i anydb: org- og objektidentifikatorer, privilegiebit, nøgleintervaller, versionstidsstempler, PostgreSQL-tal, nul-kopi-`Datum`, kolonnebaserede mikrobatcher og ensartede fejl.

Modulen afhænger kun af `anydb_int` og udfører ingen I/O. Overordnede lag bruger den til at beskrive org-isolering, nøgleområders grænser, netværkstyper og fejlsemantik.

`OwnedDatum`, `SqlDecimal` og tidsstempeltyper bruges samtidig af SQL-motoren, `core/tuple`-rækkekodning og `kv/tikv`-afkodningssti. Afhængigheder med høj præcision for decimaltal og tid forbliver derfor delt på crate-niveau og opdeles ikke i funktioner pr. SQL-dialekt.

## Brug

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 er reserveret til systemkataloget; forretningsorg'er skal være forskellig fra nul.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Halvåbent interval [prefix, strinc(prefix)); et prefix bestående udelukkende af 0xFF strækker sig til slutningen af nøgleområdet.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-tal understøtter NaN samt positiv og negativ uendelighed.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolonnebaserede mikrobatcher gemmer kolonner med fast bredde og bruger en separat bitmap til at registrere null-værdier.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Grænseflade

### Identitet og privilegier

- `OrgId`: en `u64`-orgidentifikator; `SYS` er 0 og reserveret til systemkataloget. `check_user` afviser systemorg'en.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikatorer for fire-niveaus namespaces og katalogobjekter (`ScopeId` leverer den indledende isolering for fælles skabeloner i Mode A; `ColId` fungerer desuden som Fory Tag ID).
- `RoleScope`: en rolles administrative rækkevidde — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Det er den eneste definition i hele repositoriet; `to_u8` / `from_u8` stilles til rådighed for kodning og afkodning af metadata.
- `StorageEpoch`: lagergenerationen. `advance` bruges til O(1)-afskæring og til at isolere forældede opgaver.
- `PrivFlag`: privilegiebit for `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` og `MAINTAIN`, med understøttelse af bitvise operationer og kombinationen `ALL`.

### Lagdeling af lageret

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; standardindstillingen for den hurtige sti er `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: lagdeling og skrivningspolitik for `Copy`; `HOT_ONLY` er nul-overhead-standarden; `is_hot_only` og `allows_write` er `const fn`; både `Cold` og `ReadOnly` afviser skrivninger.

### Nøgleintervaller

- `KeyBound`: tre endepunktstyper — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: halvåbent interval `[begin, end)`; tilbyder `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` og `fingerprint`.
- `strinc`: umiddelbar efterfølger af et præfiks; returnerer `None` for et tomt præfiks eller et præfiks, der udelukkende består af `0xFF`.

### Version og nøgleområde

- `Tso`: en 64-bit monoton tidsstempleorakel, allokering af TiKV PD (46 højeste fysiske millisekunder-bits + 18 laveste logiske tæller-bits); tilbyder `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validerer det 24-bit kluster-nøgleområde-ID for TiKV API v2 (øvre grænse `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` udskriver 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` angiver den eksklusive øvre grænse og returnerer `[b'y']` for det sidste nøgleområde for at overholde TiKV's ikke-tomme `end_key`-regel.
- `KeyPrefix`: fysisk nøglepræfiks i en inline-stak (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); tilbyder `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` og `range`.
- `RootScope`: TiKV kluster-levels rodisoleringsområde, som indeholder `Default` (`"anydb"`), `Named` (konstrueret via `named`; valideres for at være ikke-tomt og frit for `'/'`) og `Id(KeyspaceId)`.

### Numeriske typer

- `PgNumeric`: endelige decimaltal samt `NaN`, `Infinity`, `-Infinity`; rangeringen følger PostgreSQL; understøtter fortolkning, formatering og afrunding med halve værdier væk fra nul.
- `SqlType`: PostgreSQL 19-indbyggede typer, unsigned og brede udvidede typer (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), samt MariaDB- og Oracle-typerne `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` er tovejs, og udvidede typer har også fremad- og tilbagegående array-OID-kortlægninger.
- `OidMap`: PostgreSQL-native OID'er og det faste udvidelsesinterval `EXT_BASE`.

### Datamodel

- `Datum<'a>`: Låner tekst, bytestrænger og numeriske værdier til nul-kopi-afkodning; omfatter også `Date` (dage siden Unix-æpoken), `Time` / `TimeTz` (mikrosekunder), `Interval`, `Vector`, `Oid` og `Jsonb`.
- `OwnedDatum`: Ejer tekst, bytestrænger og vektorer og kan genlånes som `Datum`.
- `PgInterval`: Repræsentation i tre komponenter af PostgreSQLs `interval` i måneder, dage og mikrosekunder, hvor måneder og dage er kalenderbaserede mængder frem for faste tidsintervaller.
- `RowSlice<'a>`: En række, der inliner 16 værdier i en `SmallVec`.
- `BatchChunk`: En fastbredde kolonnebuffer, null-bitmap og `SelVec` til udvælgelse af aktive rækker; `SelVec` understøtter vælg-alle og bitmask.

### Tidsgrænser

- `TimeoutKind`: Fem kategorier af tidsgrænser—sætning, transaktion, inaktiv i transaktion, låsevent og session inaktiv. `sqlstate` og `message` kortlægges til PostgreSQL 19's SQLSTATE og oprindelige meddelelsestekst; `is_fatal` skelner mellem `ERROR` og `FATAL`.
- `TimeoutCeiling`: En hard øvre grænse pålagt på organisations-, database- eller rolleniveau. `strict_multi_org` angiver standardværdien for isolering mellem flere organisationer; `0` betyder ingen begrænsning på det pågældende niveau. `validate_child` afviser en indstilling på barnniveau, der er mere lempelig end forælderniveauets; `validate_explicit_set` afviser både værdier uden for intervallet og en eksplicit `0`, når forældreniveauet er forskelligt fra nul (brug `RESET` for at arve i stedet); `clamp_to` strammer eksisterende indstillinger ved kørselstidspunktet til forælderniveauets øvre grænse.
- `TimeoutCfg`: Den tidsgrænseværdi, som sessionen har anmodet om; `0` betyder ikke anmodet og kan ikke omgå nogen ikke-nul øvre grænse.
- `EffectiveTimeout`: `resolve` vælger den mindste ikke-nulværdi blandt de fire niveauer: sessionsanmodning, organisation, database og rolle; `lock_ttl_cap_ms` bestemmes udelukkende af de tre sidstnævnte niveauer, uden en global grænse på procesniveau.
- `resolve_conn_limit`: Vælger den mindste effektive grænse for forbindelser blandt organisations-, database- og rolleniveauerne; `0` eller en negativ værdi betyder ingen grænse eller arv på det pågældende niveau. Hvis ingen af de tre niveauer har angivet en grænse, returneres `0`.
- `TimeoutBudget`: Tre sæt `Instant`-frister for sætninger, transaktioner og låse, der udstiller `effective_deadline`, `remaining_ms`, `remaining_dur` og `expired_kind`. Ved ligevægt prioriteres låsetidsgrænser; transaktionsgrænser vises først, fordi de er `FATAL`.

### Fejl og hjælpefunktioner

- `Error`: Kategoriserede fejl. `sqlstate` kortlægges til PostgreSQL SQLSTATE, `is_retryable` markerer gentagelsesdygtige konflikter, og `to_pg_diag` konverterer til en diagnostiskbesked over netværket.
- `PgDiag`: Kortlægger felterne `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` i PostgreSQL v3's `ErrorResponse`; tilbyder `with_detail`, `with_hint`, `with_position`, `with_object` samt konstruktorer til almindelige fejltilfælde.
- `pg_err`: 269 SQLSTATE-konstanter og 3,603 fejlmeddelelsesskabeloner genereret fra PostgreSQL 19 af `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` matcher meddelelser baseret på bogstavelige fragmenter og returnerer SQLSTATE.
- `Result<T>`: En resultatalias, der altid bruger `Error`.
- `crc32`, `now_us`: Registrer kontrolsummer og et grovkornet ur med mikrosekundopløsning.
