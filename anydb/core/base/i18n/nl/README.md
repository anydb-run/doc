# anydb_base

De basis-typen die door alle lagen van anydb worden gedeeld: tenant- en objectidentificatie, permissiebits, sleutelintervallen, versie-stempels, PostgreSQL-getallen, zero-copy `Datum`, kolomgebaseerde minibatches en een uniforme foutafhandeling.

Het is alleen afhankelijk van `anydb_int` en voert geen IO uit. Hogere lagen gebruiken het om tenant-isolatie, grenzen van de sleutelruimte, online typen en foutsemantiek te beschrijven.

`OwnedDatum`, `SqlDecimal` en de timestamp-typen worden tegelijkertijd gebruikt door de SQL-engine, de rijcodering in `core/tuple` en het decodeerpad in `kv/tikv`. Daarom worden hoge-precisie decimalen en tijdafhankelijkheden gedeeld op crate-niveau en niet per SQL-dialect opgesplitst.

## Gebruik

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Tenant 0 is gereserveerd voor de systeemcatalogus; applicatie-tenants moeten een niet-nulwaarde hebben.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Halfopen interval [prefix, strinc(prefix)); een prefix van uitsluitend 0xFF strekt zich uit tot het einde van de sleutelruimte.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric ondersteunt NaN, plus oneindig en min oneindig.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolomgebaseerde minibatches slaan kolommen met vaste breedte op en gebruiken een afzonderlijke bitmap om NULL-waarden bij te houden.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfaces

### Identificatie en permissies

- `TenantId`: een `u64`-tenantidentificatie; `SYS` is 0 en gereserveerd voor de systeemcatalogus; `check_user` weigert de systeemtenant.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identificaties voor een vierniveau-namensruimte en catalogusobjecten (`ScopeId` wordt in Mode A gebruikt voor isolatie van de leidende delen van gedeelde templates; `ColId` fungeert tevens als Fory Tag ID).
- `RoleScope`: de administratieve reikwijdte van een rol: `ClusterSuperuser`, `TenantAdmin` en `DatabaseScoped`. Eenmalig gedefinieerd in het hele repository; `to_u8` / `from_u8` worden gebruikt voor het coderen en decoderen van metadata.
- `StorageEpoch`: de opslaggeneratie; `advance` wordt gebruikt voor O(1)-afkapping en isolatie van verouderde taken.
- `PrivFlag`: permissiebits voor `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` en `MAINTAIN`. Bitwise bewerkingen en de combinatie `ALL` worden ondersteund.

### Gelaagde opslag

- `StorageTier`: `Hot`, `Hybrid` en `Cold`; de hotpath is standaard `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly` en `ReadOnly`.
- `TierPolicy`: de gelaagdheid en schrijfstrategie voor `Copy`; `HOT_ONLY` is de standaardwaarde zonder extra kosten, en `is_hot_only` en `allows_write` zijn `const fn`. `Cold` en `ReadOnly` weigeren beide schrijfoperaties.

### Sleutelintervallen

- `KeyBound`: drie soorten eindpunten: `Unbounded`, `Included` en `Excluded`.
- `KeyRange`: een halfopen interval `[begin, end)` met `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` en `fingerprint`.
- `strinc`: de direct volgende sleutel na een prefix; voor een leeg prefix of een prefix van uitsluitend `0xFF` wordt `None` geretourneerd.

### Versie en sleutelruimte

- `Tso`: een door TiKV PD toegewezen 64-bits monotone Timestamp Oracle (bovenste 46 bits fysieke milliseconden + onderste 18 bits logische teller). Biedt `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: valideert de 24-bits cluster-keyspace-ID van TiKV API v2 (maximaal `MAX_KEYSPACE_ID = 0x00FF_FFFF`). `api_v2_prefix` geeft 4 bytes `[b'x', b2, b1, b0]` terug; `api_v2_upper_bound` geeft de exclusieve bovengrens, waarbij de laatste keyspace `[b'y']` retourneert om te voldoen aan TiKV's regel dat `end_key` niet leeg mag zijn.
- `KeyPrefix`: fysieke sleutelprefix met inline-stackopslag (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`). Biedt `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` en `range`.
- `RootScope`: het op clusterniveau liggende isolatiedomein van TiKV, met `Default` (`"anydb"`), `Named` (geconstrueerd via `named` en gevalideerd op niet-leeg en zonder `'/'`) en `Id(KeyspaceId)`.

### Getallen en typen

- `PgNumeric`: eindige decimale representatie met `NaN`, `Infinity` en `-Infinity`; sorteervolgorde conform PostgreSQL. Ondersteunt parsen, formatteren en afronding half van nul af.
- `SqlType`: ingebouwde typen van PostgreSQL 19, ongetekende en uitgebreide typen met hogere bitbreedte (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), en de MariaDB- en Oracle-typen `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` en `clob`. `oid` / `from_oid` bieden bidirectionale mappen; voor uitgebreide typen worden tevens directe en omgekeerde mappen voor array-OID's geleverd.
- `OidMap`: de native OID's van PostgreSQL en het vaste uitbreidingsbereik `EXT_BASE`.

### Datamodel

- `Datum<'a>`: leent tekst, byte-strings en getallen voor zero-copy-decodering. Daarnaast zijn er `Date` (aantal dagen sinds de Unix-epoch), `Time` / `TimeTz` (microseconden), `Interval`, `Vector`, `Oid` en `Jsonb`.
- `OwnedDatum`: bezit tekst, byte-strings en vectoren en kan deze opnieuw uitlenen als `Datum`.
- `PgInterval`: de driesegmentrepresentatie van PostgreSQL `interval` met maanden, dagen en microseconden; maanden en dagen zijn kalendergrootheden en geen vaste tijdsduur.
- `RowSlice<'a>`: een rij waarin `SmallVec` 16 waarden inline opslaat.
- `BatchChunk`: een buffer voor kolommen met vaste breedte, een null-bitmap en een `SelVec` voor de selectie van actieve rijen; `SelVec` ondersteunt het selecteren van alles en bitmasks.

### Time-out

- `TimeoutKind`: vijf soorten time-out: statement, transactie, inactiviteit binnen transactie, vergrendelingswachttijd en sessie-inactiviteit. `sqlstate` en `message` komen overeen met respectievelijk SQLSTATE en de oorspronkelijke tekst in PostgreSQL 19; `is_fatal` onderscheidt `ERROR` van `FATAL`.
- `TimeoutCeiling`: een harde bovengrens die op het niveau van een tenant, database of rol kan worden opgelegd. `strict_multi_tenant` geeft de standaardwaarde voor isolatie bij multi-tenancy; `0` betekent dat op dat niveau geen limiet geldt. `validate_child` weigert een subniveauconfiguratie die soepeler is dan de bovenliggende laag. `validate_explicit_set` weigert bij een niet-nul bovenliggend niveau zowel waarden buiten de limiet als een expliciet `0` (gebruik in plaats daarvan `RESET` om over te nemen). `clamp_to` verstrakt de bestaande configuratie op basis van het bovenliggende niveau tijdens runtime.
- `TimeoutCfg`: de time-outwaarde die door een sessie wordt aangevraagd. `0` betekent dat er geen aanvraag is en dat geen enkele niet-nul bovengrens kan worden omzeild.
- `EffectiveTimeout`: `resolve` neemt de kleinste niet-nulwaarde uit de sessieaanvraag en de vier lagen tenant, database en rol. `lock_ttl_cap_ms` wordt uitsluitend bepaald door de laatste drie lagen; er is geen globale limiet op procesniveau.
- `resolve_conn_limit`: neemt de kleinste geldige verbindingenlimiet uit de drie lagen tenant, database en rol. `0` en negatieve waarden betekenen dat op die laag geen limiet geldt of dat de waarde wordt overgenomen. Als geen van de drie lagen een limiet instelt, wordt `0` geretourneerd.
- `TimeoutBudget`: drie groepen `Instant`-eindtijden voor statement, transactie en vergrendeling, met `effective_deadline`, `remaining_ms`, `remaining_dur` en `expired_kind`. Bij een gelijkspel heeft vergrendeling voorrang; een transactietime-out wordt wegens `FATAL` met voorrang gerapporteerd.

### Fouten en hulpmiddelen

- `Error`: een geclassificeerde fout. `sqlstate` mapt naar PostgreSQL SQLSTATE, `is_retryable` markeert herhaalbare conflicten en `to_pg_diag` zet de fout om naar een online diagnosticering.
- `PgDiag`: mapt de `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`-velden van de PostgreSQL v3 `ErrorResponse` en biedt `with_detail`, `with_hint`, `with_position`, `with_object` en constructoren voor veelvoorkomende fouten.
- `pg_err`: 269 SQLSTATE-constanten en 3603 fouttemplates die door `tool/pgErrSync.js` zijn gegenereerd op basis van PostgreSQL 19. `lookup_errmsg_sqlstate` matcht berichten op letterlijke fragmenten en retourneert de bijbehorende SQLSTATE.
- `Result<T>`: een resultaatalias die altijd `Error` gebruikt.
- `crc32`, `now_us`: registratieverificatie en een grofkorrelige klok met microseconden-resolutie.
