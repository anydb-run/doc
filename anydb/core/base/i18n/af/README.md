# anydb_base

Grondlêgetipes wat oor alle lae van anydb gedeel word: org- en objekidentifiseerders, voorregbitte, sleutelreekse, weergawestempels, PostgreSQL-getalle, nul-kopie-`Datum`, kolom-mikrobakke en eenvormige foute.

Dit hang slegs van `anydb_int` af en voer geen I/O uit nie. Bogenoemde lae gebruik dit om org-isolasie, sleutelruimtegrense, draadtype en mislukkingsemantiek te beskryf.

`OwnedDatum`, `SqlDecimal` en tydstempeltype word gelyktydig gebruik deur die SQL-enjin, `core/tuple`-reeksenkodering en die `kv/tikv`-dekodeerpad. Hoëpresisie-afhangighede vir desimale getalle en tyd bly dus op kratvlak gedeel en word nie per SQL-dialek in funksies verdeel nie.

## Gebruik

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 is vir die stelselkatalogus gereserveer; sake-orgs moet nie-nul wees.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Halfopen interval [voorvoegsel, strinc(voorvoegsel)); 'n voorvoegsel van uitsluitlik 0xFF strek tot die einde van die sleutelruimte.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-numeries ondersteun NaN en positiewe/negatiewe oneindigheid.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolom-mikrobakke stoor kolomme met vaste breedte en gebruik 'n afsonderlike bitmap om nulls aan te teken.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Koppelvlak

### Identiteit en voorregte

- `OrgId`: 'n `u64`-orgidentifiseerder; `SYS` is 0 en vir die stelselkatalogus gereserveer. `check_user` verwerp die stelselorg.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: viervlak-ruimtenaam- en katalogusobjekidentifiseerders (`ScopeId` verskaf voorafgaande isolasie vir Modus A-gedeelde sjablone; `ColId` dien ook as die Fory-tag-ID).
- `RoleScope`: die administratiewe omvang van 'n rol — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Dit is die enkele definisie oor die hele repozitory; `to_u8` / `from_u8` word verskaf vir metadata-enkodering en -dekodeer.
- `StorageEpoch`: die bergingsgenerasie. `advance` word gebruik vir O(1)-afkap en om verouderde take te isoleer.
- `PrivFlag`: voorregbitte vir `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` en `MAINTAIN`, met ondersteuning vir bitgewyse bewerkinge en die `ALL`-kombinasie.

### Bergingslaagindeling

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; die hot-pad se standaardwaarde is `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: laagindeling en skryfbeleid vir `Copy`; `HOT_ONLY` is die nul-oorkop-standaardwaarde; `is_hot_only` en `allows_write` is `const fn`; `Cold` of `ReadOnly` verwerp albei skryfoperasies.

### Sleutelreekse

- `KeyBound`: drie eindpunttipes — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: halwoop interval `[begin, end)`; bied `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` en `fingerprint`.
- `strinc`: die onmiddellike opvolger van 'n voorvoegsel; gee `None` vir 'n leë voorvoegsel of 'n voorvoegsel wat geheel en al uit `0xFF` bestaan.

### Weergawe en sleutelruimte

- `Tso`: 'n 64-bis monotone Tydstempel-Oracle toegewys deur TiKV PD (46 hoë-orde fisiese-millisekondebite + 18 lae-orde logiese-tellerbite); bied `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: valideer die 24-bis kluster-sleutelruimte-ID vir TiKV API v2 (boonste grens `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` lewer 4 grepe `[b'x', b2, b1, b0]`; `api_v2_upper_bound` gee die eksklusiewe boonste grens en lewer `[b'y']` vir die laaste sleutelruimte om aan TiKV se nie-leë `end_key`-reël te voldoen.
- `KeyPrefix`: fisiese sleutelvoorvoegsel in 'n ingeboude stapel (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); bied `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` en `range`.
- `RootScope`: TiKV-klustervlak se wortel-isolasieomvang, wat `Default` (`"anydb"`), `Named` (geskep deur `named`; gevalideer dat dit nie leeg is nie en geen `'/'` bevat nie) en `Id(KeyspaceId)` insluit.

### Nomina en tipes

- `PgNumeric`: eindige desimale getalle plus `NaN`, `Infinity`, `-Infinity`; rangskikking volg PostgreSQL; ondersteun ontleding, formatering en half-weg-van-nul-afronding.
- `SqlType`: PostgreSQL 19 se ingeboude tipes, ongetekende en wyd-uitgebreide tipes (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), asook MariaDB en Oracle se `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` is tweerigting, en uitgebreide tipes dra ook voorwaartse/omgekeerde skikkings-OID-toewysings.
- `OidMap`: PostgreSQL se ingeboude OID en vaste uitbreidingsreeks `EXT_BASE`.

### Datamodel

- `Datum<'a>`: leen teks, greepstringe en numeriese waardes vir nul-kopie-ontleding; sluit ook `Date` (dae sedert die Unix-epog), `Time` / `TimeTz` (mikrosekondes), `Interval`, `Vector`, `Oid` en `Jsonb` in.
- `OwnedDatum`: besit teks, greepstringe en vektore, en kan weer as `Datum` geleen word.
- `PgInterval`: Driekomponent-voorstelling van PostgreSQL se `interval` in maande, dae en mikrosekondes, waar maande en dae kalendergebaseerde hoeveelhede eerder as vaste tydure is.
- `RowSlice<'a>`: 'n Ry wat 16 waardes binne 'n `SmallVec` inkorporeer.
- `BatchChunk`: 'n Buffervir 'n kolom met vaste breedte, 'n nul-bitmap en 'n `SelVec` vir die seleksie van aktiewe rye; `SelVec` ondersteun selekteer-alles en maskers.

### Tydsluiting

- `TimeoutKind`: Vyf tydsluitingskategorieë—aanvraag, transaksie, inaktief binne 'n transaksie, wag op 'n slot en sessie-inaktiwiteit. `sqlstate` en `message` stem ooreen met PostgreSQL 19 se SQLSTATE en oorspronklike boodskaptekst; `is_fatal` onderskei `ERROR` van `FATAL`.
- `TimeoutCeiling`: 'n Vaste maksimum wat op organisasie-, databasis- of rolnvlak afgedwing word. `strict_multi_org` verskaf die verstek vir multi-organisasie-isolasie; `0` beteken geen beperking op daardie vlak nie. `validate_child` verwerp 'n instelling op kindervlak wat swakker as dié van sy ouer is; `validate_explicit_set` verwerp sowel waardes buite die reeks as 'n eksplisiete `0` wanneer die ouer nie nul is nie (gebruik `RESET` om eerder te erf); `clamp_to` verstrak bestaande instellings tydens uitvoering tot die ouer se maksimum.
- `TimeoutCfg`: Die tydsluitingswaarde wat deur die sessie aangevra is; `0` beteken dat dit nie aangevra is nie en kan geen nie-nul-maksimum oorskry nie.
- `EffectiveTimeout`: `resolve` kies die kleinste nie-nulwaarde oor die vier vlakke—sessieaanvraag, organisasie, databasis en rol; `lock_ttl_cap_ms` word uitsluitlik deur laasgenoemde drie vlakke bepaal, sonder 'n globale prosesvlakmaksimum.
- `resolve_conn_limit`: Kies die kleinste effektiewe verbindingsmaksimum onder die organisasie-, databasis- en rolvlakke; `0` of 'n negatiewe waarde beteken geen beperking of dat dit op daardie vlak geërf word nie. Indien geen van die drie vlakke 'n beperking stel nie, word `0` teruggegee.
- `TimeoutBudget`: Drie stelle `Instant`-uiterste datums vir aanvrae, transaksies en slote, wat `effective_deadline`, `remaining_ms`, `remaining_dur` en `expired_kind` beskikbaar stel. By 'n gelykstand het slottydsluitings voorkeur; transaksie-tydsluitings word eerste bekend gemaak omdat dit `FATAL` is.

### Foute & Hulpmiddels

- `Error`: Gekategoriseerde foute. `sqlstate` stem ooreen met PostgreSQL se SQLSTATE, `is_retryable` merk herprobeerbare konflikte aan, en `to_pg_diag` omskep dit na 'n diagnostiese boodskap vir oordrag.
- `PgDiag`: Kaart die `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`-velde van PostgreSQL v3 se `ErrorResponse`; bied `with_detail`, `with_hint`, `with_position`, `with_object` en konstruktore vir algemene foutgevalle.
- `pg_err`: 269 SQLSTATE-konstante en 3,603 foutboodskapsjablone wat deur `tool/pgErrSync.js` uit PostgreSQL 19 gegenereer is; `lookup_errmsg_sqlstate` pas boodskappe op letterlike fragmente af en gee die SQLSTATE terug.
- `Result<T>`: 'n Resultaatalias wat altyd `Error` gebruik.
- `crc32`, `now_us`: Registreer kontrolesomme en 'n grofkorrelige klok met mikrosekonde-resolusie.
