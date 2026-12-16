# anydb_base

Fundamentele types die in alle lagen van anydb worden gedeeld: org- en objectidentificatoren, privilege-bits, sleutelbereiken, versiegels, PostgreSQL-numerieke waarden, zero-copy `Datum`, kolomgerichte micro-batches en uniforme fouten.

Het is uitsluitend afhankelijk van `anydb_int` en voert geen I/O uit. Hogere lagen gebruiken dit om org-isolatie, keyspace-grenzen, draadtypes en foutsemantiek te beschrijven.

`OwnedDatum`, `SqlDecimal` en timestamptypes worden gelijktijdig gebruikt door de SQL-engine, de rijcodering in `core/tuple` en het decodeerpad in `kv/tikv`. Afhankelijkheden voor decimalen en tijd met hoge precisie blijven daarom gedeeld op crate-niveau en worden niet per SQL-dialect in features opgesplitst.

## Gebruik

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 is gereserveerd voor de systeemcatalogus; bedrijfs-org's moeten niet nul zijn.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Halfopen interval [prefix, strinc(prefix)); een prefix van alle 0xFF breidt zich uit tot het einde van de keyspace.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-numerieke waarden ondersteunen NaN en positieve/negatieve oneindigheid.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolomgerichte micro-batches slaan kolommen met vaste breedte op en gebruiken een aparte bitmap om nulls vast te leggen.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interface

### Identiteit en privileges

- `OrgId`: een `u64`-orgidentificator; `SYS` is 0 en gereserveerd voor de systeemcatalogus. `check_user` wijst de systeem-org af.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: vier-niveau namespace- en catalogusobjectidentificatoren (`ScopeId` biedt leidende isolatie voor gedeelde templates in Mode A; `ColId` fungeert tevens als Fory Tag ID).
- `RoleScope`: de administratieve reikwijdte van een rol — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Dit is de enige definitie in de gehele repository; `to_u8` / `from_u8` worden aangeboden voor het coderen en decoderen van metadata.
- `StorageEpoch`: de opslaggeneratie. `advance` wordt gebruikt voor O(1)-afkapping en om verouderde taken te isoleren.
- `PrivFlag`: privilege-bits voor `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` en `MAINTAIN`, met ondersteuning voor bit-wise bewerkingen en de `ALL`-combinatie.

### Opslaglagen

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; het hot-pad gebruikt standaard `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: gelaagdheid en schrijfbeleid voor `Copy`; `HOT_ONLY` is de standaard zonder overhead; `is_hot_only` en `allows_write` zijn `const fn`; zowel `Cold` als `ReadOnly` wijzen schrijfacties af.

### Sleutelbereiken

- `KeyBound`: drie eindpunttypen — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: halfopen interval `[begin, end)`; biedt `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` en `fingerprint`.
- `strinc`: directe opvolger van een prefix; geeft `None` voor een leeg prefix of een prefix dat volledig uit `0xFF` bestaat.

### Versie en keyspace

- `Tso`: een 64-bit monotoon Timestamp Oracle toegewezen door TiKV PD (46 hogere bits voor fysieke milliseconden + 18 lagere bits voor de logische teller); biedt `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: valideert de 24-bit cluster-keyspace-ID voor TiKV API v2 (bovengrens `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` geeft 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` geeft de exclusieve bovengrens en retourneert `[b'y']` voor de laatste keyspace om te voldoen aan TiKV's regel voor een niet-lege `end_key`.
- `KeyPrefix`: fysieke sleutel-prefix in een inline-stack (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); biedt `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` en `range`.
- `RootScope`: isolatiebereik op clusterniveau voor TiKV, met `Default` (`"anydb"`), `Named` (gemaakt via `named`; gevalideerd op niet-leeg zijn en afwezigheid van `'/'`) en `Id(KeyspaceId)`.

### Numerieke waarden en typen

- `PgNumeric`: eindige decimalen plus `NaN`, `Infinity`, `-Infinity`; de ordening volgt PostgreSQL; ondersteunt parsen, formatteren en afronding van halve afstanden van nul.
- `SqlType`: ingebouwde typen van PostgreSQL 19, ongetekende en brede uitgebreide typen (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), plus MariaDB- en Oracle-typen `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` zijn bidirectioneel, en uitgebreide typen bevatten ook voorwaartse/omgekeerde array-OID-mappingen.
- `OidMap`: PostgreSQL-native OID en vast extensiebereik `EXT_BASE`.

### Datamodel

- `Datum<'a>`: Leent tekst, byte-strings en numerieke waarden voor zero-copy-decodering; omvat ook `Date` (dagen sinds Unix-epoch), `Time` / `TimeTz` (microseconden), `Interval`, `Vector`, `Oid` en `Jsonb`.
- `OwnedDatum`: Bezit tekst, byte-strings en vectoren, en kan opnieuw worden geleend als `Datum`.
- `PgInterval`: Drie-onderdelenrepresentatie van PostgreSQL `interval` in maanden, dagen en microseconden, waarbij maanden en dagen kalendergebaseerde grootheden zijn in plaats van vaste duurwaarden.
- `RowSlice<'a>`: Een rij die 16 waarden inline opneemt binnen een `SmallVec`.
- `BatchChunk`: Een kolombuffer met vaste breedte, een null-bitmap en een `SelVec` voor de selectie van actieve rijen; `SelVec` ondersteurt 'alles selecteren' en bitmaskering.

### Time-out

- `TimeoutKind`: Vijf time-outcategorieën—instructie, transactie, inactief binnen transactie, wachttijd op vergrendeling en sessie-inactiviteit. `sqlstate` en `message` komen overeen met SQLSTATE en de oorspronkelijke berichttekst van PostgreSQL 19; `is_fatal` maakt onderscheid tussen `ERROR` en `FATAL`.
- `TimeoutCeiling`: Een harde bovengrens die wordt opgelegd op org-, database- of rolniveau. `strict_multi_org` levert de standaardwaarde voor multi-org-isolatie; `0` betekent geen limiet op dat niveau. `validate_child` wijst een instelling op kindniveau af die soepeler is dan die van de ouder; `validate_explicit_set` wijst zowel waarden buiten het bereik als een expliciete `0` af wanneer de ouder niet nul is (gebruik `RESET` om in plaats daarvan over te nemen); `clamp_to` verstrakt bestaande instellingen tijdens runtime tot de bovengrens van de ouder.
- `TimeoutCfg`: De door de sessie aangevraagde time-outwaarde; `0` betekent niet aangevraagd en kan geen enkele niet-nul bovengrens omzeilen.
- `EffectiveTimeout`: `resolve` kiest de kleinste niet-nulwaarde over de vier niveaus van sessieaanvraag, org, database en rol; `lock_ttl_cap_ms` wordt uitsluitend bepaald door de laatste drie niveaus, zonder een globale limiet op procesniveau.
- `resolve_conn_limit`: Kiest de kleinste effectieve connectielimiet tussen de org-, database- en rolniveaus; `0` of een negatieve waarde betekent geen limiet of overname op dat niveau. Als geen van de drie niveaus een limiet instelt, wordt `0` geretourneerd.
- `TimeoutBudget`: Drie sets `Instant`-deadlines voor instructies, transacties en vergrendelingen, die `effective_deadline`, `remaining_ms`, `remaining_dur` en `expired_kind` blootstellen. Bij een gelijkspel hebben vergrendelingstime-outs voorrang; transactie-time-outs worden eerst gepresenteerd omdat ze `FATAL` zijn.

### Fouten & hulpmiddelen

- `Error`: Gecategoriseerde fouten. `sqlstate` komt overeen met PostgreSQL SQLSTATE, `is_retryable` markeert herhaalbare conflicten, en `to_pg_diag` converteert naar een diagnostisch bericht voor overdracht.
- `PgDiag`: Kaart de `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`-velden van PostgreSQL v3 `ErrorResponse`; biedt `with_detail`, `with_hint`, `with_position`, `with_object` en constructoren voor veelvoorkomende foutgevallen.
- `pg_err`: 269 SQLSTATE-constanten en 3.603 foutmeldingssjablonen, gegenereerd uit PostgreSQL 19 door `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` matcht meldingen op letterlijke fragmenten en geeft de SQLSTATE terug.
- `Result<T>`: Een resultaat-alias die altijd `Error` gebruikt.
- `crc32`, `now_us`: registreert checksums en een grofkorrelige klok met microsecondenresolutie.
