# anydb_base

anydb se oor alle lae gedeelde basistipes: organisasie- en objekidentifiseerders, magtigingsvlaggies, sleutelreekse, weergawetydstempels, PostgreSQL-getaltipes, nul-kopieer-`Datum`, kolomgebaseerde mikro-batches en geunifiseerde foute.

Hierdie module is slegs afhanklik van `anydb_int` en behels geen I/O-bedrywighede nie. Hoërvlakmodules gebruik dit om organisatoriese isolasie, sleutelruimtegrense, netwerkoordragtipes en mislukkingsemantiek te beskryf.

`OwnedDatum`, `SqlDecimal` en tydsteeltipes word gelyktydig deur die SQL-enjin, `core/tuple`-reënkodering en die `kv/tikv`-dekodeerpad gebruik. Daarom bly hoëpresisie-desimale en tydsverwante afhanklikhede op crate-vlak gedeel en word hulle nie volgens SQL-dialek in verskillende funksies opgesplits nie.

## Meet CPU per versoek

`cpu::CpuMeter` lees die draad se CPU-klok by die begin en einde van asinkrone take. Tyd wat met wag vir netwerk of slotte deurgebring word, word nie aangereken nie. Die eenmalige CPU-tydslimiet vir die verstelde groep van die gemanagde diens is 1 sekonde.

`UsageSlice` is 'n vaste 128-greep-rekord wat die werkskern aan die versamelaar oorhandig. `user_id` is die stabiele databasisgebruikernommer by outentikering; nul beteken ontegekom. `cpu_ns` behou die draad se CPU-nanosekondes, wat per gebruiker opgetel en daarna omgeskakel word. Inlogrolle en diagnose-aantalle in mikrosekondes word nie in die berekening ingesluit nie.

## Gebruiksvoorbeeld

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organisasie 0 word vir die stelselkatalogus gereserveer; sake-organisasies moet 'n nie-nulwaarde hê.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Geslote aan die linkerkant, oop aan die regterkant: [prefix, strinc(prefix)); 'n voorvoegsel wat heeltemal uit 0xFF bestaan, kan tot die einde van die sleutelruimte uitgebrei word.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-getaltipes ondersteun NaN sowel as positiewe en negatiewe oneindig.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolomgebaseerde mikro-batches stoor kolomme met vaste breedte en gebruik afsonderlike bitkaarte om ontbrekende waardes aan te dui.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Koppelvlak

### Identiteit en magtiging

- `OrgId`: 'n organisasie-identifiseerder van tipe `u64`; `SYS` stem ooreen met 0 en word vir die stelselkatalogus gereserveer. `check_user` sal stelselorganisasies verwerp.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: vierligse naamruimtes en katalogusobjekidentifiseerders.
- `RoleScope`: die bestuursomvang van 'n rol — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Hierdie definisie is uniek in die hele kodebasis; dit bied `to_u8` / `from_u8`-metodes vir kodering en dekodeer van metadata.
- `StorageEpoch`: die bergingsgenerasie. `advance` word gebruik om O(1)-afsnyping te implementeer en verouderde take te isoleer.
- `PrivFlag`: magtigingsvlaggies wat ooreenstem met `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` en `MAINTAIN`; ondersteun bitgewyse bewerkinge en die `ALL`-kombinasie.

### Bergingslaagindeling

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; die verstelde waarde vir die warm pad is `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: die laagindeling- en skryfbeleid vir `Copy`; `HOT_ONLY` is die nul-oorhead-verstelde waarde; `is_hot_only` en `allows_write` is `const fn`; `Cold` of `ReadOnly` verwerp skryfoperasies.

### Sleutelreekse

- `KeyBound`: drie eindpunttipes — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: 'n halfopen interval `[begin, end)`; bied `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` en `fingerprint`.
- `strinc`: die direkte opvolger van 'n voorvoegsel; 'n leë voorvoegsel of 'n voorvoegsel wat heeltemal uit `0xFF` bestaan, gee `None` terug.

### Weergawe en sleutelruimte

- `Tso`: 'n 64-bis monotonies stygende tydstele-orakel wat deur TiKV PD toegewys word (46 hoëbit fisiese millisekondes + 18 laebit logiese teller); bied `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: verifieer die 24-bis klustersleutelruimte-ID van TiKV API v2 (boongrens `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` lewer 4 grepe `[b'x', b2, b1, b0]`; `api_v2_upper_bound` gee die eksklusiewe boongrens terug, en die laaste sleutelruimte gee `[b'y']` terug om aan TiKV se nie-leë `end_key`-reël te voldoen.
- `KeyPrefix`: 'n op die stak ingeslote fisiese sleutelvoorvoegsel (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); bied `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` en `range`.
- `RootScope`: die TiKV-klustervlak se wortel-isolasieomvang, wat `Default` (`"anydb"`), `Named` (geskep deur `named`; verifieer dat dit nie leeg is nie en geen `'/'` bevat nie) en `Id(KeyspaceId)` insluit.

### Nomina en tipes

- `PgNumeric`: eindige desimale getalle en `NaN`, `Infinity`, `-Infinity`; sortering volg PostgreSQL; ondersteun ontleding, formatering en halwe-afstand-van-nul-afronding.
- `SqlType`: PostgreSQL 19 se ingeboude tipes, ongetekende en wydverpakte tipes (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), asook MariaDB- en Oracle se `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` ondersteun tweerigting-omskakeling, en uitgebreide tipes dra ook voorwaartse/omgekeerde reël-OID-mappings.
- `OidMap`: PostgreSQL se inheemse OID's en die vaste uitgebreide reeks `EXT_BASE`.

### Datamodel

- `Datum<'a>`: Verleen teks, bytestrengs en numeriese waardes vir nul-kopie-ontleding; sluit ook `Date` (dae sedert die Unix-era), `Time` / `TimeTz` (mikrosekondes), `Interval`, `Vector`, `Oid` en `Jsonb` in.
- `OwnedDatum`: Besit teks, bytestrengs en vektore, en kan hulle weer as `Datum` ontleen.
- Die PostgreSQL-`interval`-tipe, voorgestel deur drie komponente—maand, dag en mikrosekondes—waar maand en dag kalendergebaseerde tydsafmetings is, eerder as waardes met 'n vaste duur.
- 'n Rystruktuur wat 16 waardes direk binne 'n `SmallVec` inlyn.
- Bevat buffers vir vaste-breedte kolomme, 'n nulwaarde-bitkaart en `SelVec` vir die seleksie van aktiewe rye; `SelVec` ondersteun volledige seleksie en bitmaskers.

### Tydsluiting

- Vyf oortydkategorieë—aanvraag, transaksie, inaktiwiteit binne 'n transaksie, wag op 'n slot en sessie-inaktiwiteit. `sqlstate` en `message` stem ooreen met PostgreSQL 19 se SQLSTATE en die oorspronklike boodskapteks; `is_fatal` onderskei tussen `ERROR` en `FATAL`.
- 'n Harde maksimum wat op organisasie-, databasis- of rolvlak toegepas word. `strict_multi_org` verskaf die verstekwaarde vir multi-organisasie-isolasie; `0` beteken dat daar geen beperking op daardie vlak is nie. `validate_child` verwerp kindinstellings wat minder streng as die ouer instelling is; `validate_explicit_set` verwerp waardes buite die toegelate reeks, asook 'n eksplisiet ingestelde `0` wanneer die ouer instelling nie nul is nie (gebruik `RESET` indien oorerwing nodig is); `clamp_to` trek bestaande instellings tydens uitvoering aan om aan die ouer maksimum te voldoen.
- Die oortydwert wat deur die sessie aangevra word; `0` beteken dat geen aanvraag gemaak is nie en dat geen nie-nul-maksimum oorskry kan word nie.
- `resolve` kies die kleinste nie-nulwaarde uit die vier vlakke—sessieaanvraag, organisasie, databasis en rol; `lock_ttl_cap_ms` word slegs deur die laaste drie vlakke bepaal en het geen globale prosesvlakmaksimum nie.
- `resolve_conn_limit`: Kies die kleinste geldige maksimum aantal verbindings uit die organisasie-, databasis- en rolvlakke; `0` of 'n negatiewe waarde beteken dat daar geen beperking op daardie vlak is nie of dat die ouer vlak oorgeneem word. Indien geen van die drie vlakke 'n beperking het nie, word `0` teruggegee.
- Bevat drie stelle `Instant`-eindtye vir aansoeke, transaksies en slotte, en verskaf `effective_deadline`, `remaining_ms`, `remaining_dur` en `expired_kind`. Wanneer tydlyne ooreenstem, het die slot-oortyd voorkeur; die transaksie-oortyd tree eerste in werking omdat sy vlak `FATAL` is.

### Foute & Hulpmiddels

- 'n Geklassifiseerde fout. `sqlstate` stem ooreen met PostgreSQL se SQLSTATE, `is_retryable` merk herprobeerbare botsings, en `to_pg_diag` omskep dit in diagnostiese inligting vir netwerkoordrag.
- Kaart die `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`-velde in PostgreSQL v3 se `ErrorResponse`; verskaf `with_detail`, `with_hint`, `with_position`, `with_object` en konstruktore vir algemene foutscenario's.
- `pg_err`: 269 SQLSTATE-konstantes en 3,603 foutboodskaptempleate wat deur `tool/pgErrSync.js` uit PostgreSQL 19 gegenereer is; `lookup_errmsg_sqlstate` pas boodskappe met letterlike fragmente toe en gee SQLSTATE terug.
- `Result<T>`: 'n Alias vir 'n resultaat wat altyd `Error` gebruik.
- `crc32`, `now_us`: Teken die kontrolesom en 'n growwe klok met mikrosekondepresisie aan.
