# anydb_base

Enige basis tipes wat deur alle lae van anydb gedeel word: huurder- en objekidentifiseerders, magtigingsbitte, sleutelintervalle, weergawetijdstempels, PostgreSQL-getalle, nul-kopieer-`Datum`, gekolomineerde mikro-bate en 'n eenvormige foutmodel.

Dit hang slegs van `anydb_int` af en verrig geen IO nie. Die hoëre laag gebruik dit om tenant-isolasie, keyspace-grense, bedraadde tipes en mislukkingsemantiek te beskryf.

`OwnedDatum`, `SqlDecimal` en tydstempeltipes word gelyktydig deur die SQL-enjin, `core/tuple`-reënkodering en die `kv/tikv`-dekodeerpad gebruik; hoëpresisie-desimale en tydafhanklikhede word daarom op crate-vlak gedeel en nie volgens SQL-dialek opgesplits nie.

## Gebruik

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Tenant 0 word vir die sisteemkatalogus gereserveer; besigheidstenante moet nie-nul wees.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Halfopen interval [prefix, strinc(prefix)); 'n voorvoegsel wat heel uit 0xFF bestaan, strek tot die einde van die keyspace.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric ondersteun NaN en positiewe en negatiewe oneindigheid.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolomgebaseerde mikrobatches bewaar kolomme met vaste breedte en gebruik 'n onafhanklike bitmap om leë waardes op te teken.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Koppelvlak

### Identifikasie en regte

- `TenantId`: 'n `u64`-tenantidentifikator; `SYS` is 0 en word vir die sisteemkatalogus gereserveer; `check_user` weier sisteemtenante.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: viervlak-namieruimte- en katalogusobjek-identifikators (`ScopeId` word in Mode A gebruik om die voorvoegsel van gedeelde sjablone te isoleer; `ColId` dien gelyktydig as Fory Tag ID).
- `RoleScope`: die administratiewe omvang van 'n rol—`ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`; een-en-enigste definisie in die hele repo; `to_u8` / `from_u8` word vir metadata-kodering en -dekodering gebruik.
- `StorageEpoch`: die stoor-generasie; `advance` word vir O(1)-afkap en isolasie van ou taken gebruik.
- `PrivFlag`: regtebitte vir `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` en `MAINTAIN`, met ondersteuning vir bitoperasies en die `ALL`-kombinasie.

### Stoorhiërargie

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; die warmpad gebruik standaard `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: die stoorlaag- en skryfbeleid vir `Copy`; `HOT_ONLY` is die nul-oorkost-standaardwaarde, en `is_hot_only` en `allows_write` is `const fn`; `Cold` of `ReadOnly` weier albei skryf.

### Sleutelintervalle

- `KeyBound`: drie soorte eindpunte—`Unbounded`, `Included`, `Excluded`.
- `KeyRange`: 'n halfopen interval `[begin, end)` wat `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` en `fingerprint` verskaf.
- `strinc`: die onmiddellike opvolger van 'n voorvoegsel; 'n leë voorvoegsel of 'n voorvoegsel wat heel uit `0xFF` bestaan, lewer `None`.

### Weergawes en keyspace

- `Tso`: 'n 64-bits monotone Timestamp Oracle wat deur TiKV PD toegewys word (hoogste 46 bits fisiese millisekondes + laagste 18 bits logiese teller); verskaf `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: valideer die 24-bits kluster-keyspace-ID van TiKV API v2 (bovengrens `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` lewer 4 grepe `[b'x', b2, b1, b0]`; `api_v2_upper_bound` verskaf die eksklusiewe bovengrens, terwyl die laaste keyspace `[b'y']` lewer om met TiKV se nie-leë-`end_key`-reël ooreen te stem.
- `KeyPrefix`: die fisiese sleutelvoorvoegsel wat binne die stasie gestoor word (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); verskaf `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` en `range`.
- `RootScope`: die TiKV-klustervlak se wortel-isolasiedomein, wat `Default` (`"anydb"`), `Named` (gekonstrueer met `named` en gevalideer om nie leeg te wees of `'/'` te bevat nie) en `Id(KeyspaceId)` insluit.

### Getalle en tipes

- `PgNumeric`: eindige desimale plus `NaN`, `Infinity` en `-Infinity`; sortering volg PostgreSQL; ondersteun ontleding, formatering en half-wegbeweeg-van-nul-afronding.
- `SqlType`: PostgreSQL 19 se ingeboude tipes, ongetekende en hoë-breedte-uitbreidingstipes (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), asook MariaDB- en Oracle se `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` verskaf tweerigtings-mappings, en uitbreidingstipes bied gelyktydig positiewe en omgekeerde array-OID-mappings.
- `OidMap`: PostgreSQL se inheemse OID's en die vaste uitbreidingsinterval `EXT_BASE`.

### Datamodel

- `Datum<'a>`: onleen teks, grepe en getalle vir dekodering sonder kopie; sluit ook `Date` (dae sedert die Unix-epog), `Time` / `TimeTz` (mikrosekondes), `Interval`, `Vector`, `Oid` en `Jsonb` in.
- `OwnedDatum`: besit teks, grepe en vektore, en kan dit weer as `Datum` uitleen.
- `PgInterval`: die drie-veld-voorstelling van PostgreSQL se `interval`—maande, dae en mikrosekondes; maande en dae is kalenderhoeveelhede en nie vaste tydure nie.
- `RowSlice<'a>`: 'n ry wat 16 waardes in `SmallVec` inlyn.
- `BatchChunk`: vaste breedte-kolombuffers, nulwaarde-bitkaarte en `SelVec`-aktiewe-rykeuse; `SelVec` ondersteun volledige keuse en bitmaskers.

### Oortyd

- `TimeoutKind`: vyf oortydsoorte—aanwysing, transaksie, leegte binne transaksie, wag vir slot en sessie-leegte; `sqlstate` en `message` stem ooreen met PostgreSQL 19 se SQLSTATE en oorspronklike teks, en `is_fatal` onderskei tussen `ERROR` en `FATAL`.
- `TimeoutCeiling`: 'n harde maksimum wat op enige van tenant, databasis of rolvlak opgelê word; `strict_multi_tenant` verskaf die verstekwaarde vir multi-tenant-isolasie; `0` beteken dat daardie vlak geen beperking het nie. `validate_child` verwerp kindervlakkonfigurasies wat wyer as die ouervlak is; `validate_explicit_set` verwerp, wanneer die ouervlak nie nul is nie, sowel buitensporige waardes as eksplisiete `0` (gebruik eerder `RESET` om te erf); `clamp_to` trek bestaande konfigurasies tydens uitvoering aan volgens die ouervlak.
- `TimeoutCfg`: die oortydwaarde wat deur die sessie aangevra word; `0` beteken dat geen aanvraag gemaak is nie en kan geen nie-nul maksimum omseil nie.
- `EffectiveTimeout`: `resolve` neem die kleinste nie-nulwaarde uit die sessie-aanvraag en die tenant, databasis en rolvlakke; `lock_ttl_cap_ms` word slegs deur die laaste drie vlakke bepaal, en daar bestaan geen prosesvlak-globale maksimum nie.
- `resolve_conn_limit`: neem die kleinste geldige verbindingslimiet uit die tenant, databasis en rolvlakke; `0` en negatiewe waardes beteken dat daardie vlak nie beperk is nie of erf; as geen van die drie vlakke 'n limiet stel nie, word `0` teruggegee.
- `TimeoutBudget`: drie groepe `Instant`-afloopdatums vir aanwysings, transaksies en slotte; bied `effective_deadline`, `remaining_ms`, `remaining_dur` en `expired_kind`; by gelykheid het slotte voorkeur, en transaksie-oortyd word vroeër aangemeld weens `FATAL`-prioriteit.

### Foute en hulpmiddels

- `Error`: geklassifiseerde foute; `sqlstate` beeld PostgreSQL se SQLSTATE uit, `is_retryable` merk herproobaar konflikte, en `to_pg_diag` skakel dit na aanlyn diagnose.
- `PgDiag`: beeld die `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`-velde van PostgreSQL v3 se `ErrorResponse` uit; bied `with_detail`, `with_hint`, `with_position`, `with_object` en konstruktore vir algemeen voorkomende foute.
- `pg_err`: 269 SQLSTATE-konstantes en 3603 foutsjablone wat deur `tool/pgErrSync.js` uit PostgreSQL 19 gegenereer is; `lookup_errmsg_sqlstate` pas boodskappe volgens letterlike fragmente toe en gee SQLSTATE terug.
- `Result<T>`: 'n resultaatalias wat altyd `Error` gebruik.
- `crc32`, `now_us`: kontroleberekeninge en 'n growwe klok op mikrosekondevlak.
