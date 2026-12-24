# anydb_base

Basmestype dat door alle lagen van anydb wordt gedeeld: organisatorische en objectidentificatoren, permissiebits, sleutelbereiken, versietijdstempels, PostgreSQL-getalstypen, zero-copy `Datum`, micro-batches per kolom en een uniforme foutafhandeling.

Deze module heeft alleen `anydb_int` als afhankelijkheid en voert geen I/O-operaties uit. Hogere modules gebruiken het om organisatorische isolatie, grenzen van de sleutelruimte, netwerkovertypen en faalsemantiek te beschrijven.

`OwnedDatum`, `SqlDecimal` en het tijdstempeltype worden concurrent gebruikt door de SQL-engine, de rijcodering in `core/tuple` en het decodeerpad in `kv/tikv`. Daarom blijven afhankelijkheden voor decimale getallen met hoge precisie en tijd op crate-niveau gedeeld; ze worden niet per SQL-dialect in afzonderlijke features opgesplitst.

## CPU-meting per verzoek

`cpu::CpuMeter` leest de CPU-klok van de thread bij het starten en beëindigen van asynchrone taken. Wachttijd voor netwerk- en lock-operaties wordt niet in rekening gebracht. De CPU-limiet per aanroep in de standaardgroep van de beheerde service is 1 seconde.

`UsageSlice` is een vast record van 128 bytes dat de werkcore aan de collector levert. `user_id` is het stabiele databasenummer van de gebruiker bij authenticatie; nul betekent niet-toegewezen. `cpu_ns` bewaart de CPU-nanoseconden van de thread, die per gebruiker worden geaggregeerd en vervolgens omgerekend. Inlogrollen en diagnostische tellingen op microsecondenniveau nemen niet deel aan de facturering.

## Gebruiksvoorbeeld

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organisatie 0 is gereserveerd voor de systeemcatalogus; bedrijfsorganisaties moeten een niet-nulwaarde hebben.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Halfopen interval [prefix, strinc(prefix)); een prefix van uitsluitend 0xFF kan worden uitgebreid tot het einde van de sleutelruimte.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-getalstypen ondersteunen NaN, +Infinity en -Infinity.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Micro-batches per kolom slaan kolommen met vaste breedte op en gebruiken een afzonderlijke bitmap om NULL-waarden te registreren.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interface

### Identiteit en permissies

- `OrgId`: een organisatorische identificator van het type `u64`; `SYS` komt overeen met 0 en is gereserveerd voor de systeemcatalogus. `check_user` weigert de systeemorganisatie.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identificatoren voor vier niveaus van namenruimten en catalogusobjecten.
- `RoleScope`: het beheerbereik van een rol — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Deze definitie is uniek in de gehele codebase; de methoden `to_u8` / `from_u8` dienen voor coderen en decoderen van metadata.
- `StorageEpoch`: een opslagversie. `advance` realiseert O(1)-afkapping en isoleert verlopen taken.
- `PrivFlag`: permissiebits die overeenkomen met `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` en `MAINTAIN`; ondersteunt bitwijze bewerkingen en de `ALL`-combinatie.

### Opslaglagen

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; het hot-pad heeft als standaard `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: het tiering- en schrijfbeleid voor `Copy`; `HOT_ONLY` is de standaardwaarde zonder overhead; `is_hot_only` en `allows_write` zijn `const fn`; zowel `Cold` als `ReadOnly` weigeren schrijfacties.

### Sleutelbereiken

- `KeyBound`: drie soorten eindpunten — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: een halfopen interval `[begin, end)`; biedt `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` en `fingerprint`.
- `strinc`: de directe opvolger van een prefix; een leeg prefix of een prefix van uitsluitend `0xFF` geeft `None` terug.

### Versie en keyspace

- `Tso`: een 64-bits monotoon stijgende tijdstempelgenerator toegewezen door TiKV PD (46 bits fysieke milliseconden + 18 bits logische teller); biedt `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validatie van de 24-bits cluster-sleutelruimte-ID voor TiKV API v2 (bovengrens `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` geeft 4 bytes `[b'x', b2, b1, b0]` terug; `api_v2_upper_bound` geeft een exclusieve bovengrens terug, waarbij de laatste sleutelruimte `[b'y']` retourneert conform de TiKV-regel dat `end_key` niet leeg mag zijn.
- `KeyPrefix`: een inline fysieke sleutelprefix op de stack (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); biedt `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` en `range`.
- `RootScope`: een isolatiebereik op clusterniveau voor TiKV, met `Default` (`"anydb"`), `Named` (geconstrueerd via `named`; validatie op niet-leeg en zonder `'/'`) en `Id(KeyspaceId)`.

### Numerieke waarden en typen

- `PgNumeric`: eindige decimale getallen, `NaN`, `Infinity` en `-Infinity`; de sortering volgt PostgreSQL; ondersteunt parsing, formattering en afronding op een halve unit van nul.
- `SqlType`: ingebouwde typen van PostgreSQL 19, ongetekende en uitgebreide typen (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), evenals `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` en `clob` van MariaDB en Oracle; `oid` / `from_oid` biedt bidirectionale conversie; uitgebreide typen bevatten tevens een mapping van voorwaartse en omgekeerde array-OID's.
- `OidMap`: de oorspronkelijke OID's van PostgreSQL en het vaste extensiebereik `EXT_BASE`.

### Datamodel

- `Datum<'a>`: maakt zero-copy-decodering mogelijk voor geleende tekst, byte-strings en numerieke waarden; omvat ook `Date` (aantal dagen sinds het Unix-tijdperk), `Time` / `TimeTz` (microseconden), `Interval`, `Vector`, `Oid` en `Jsonb`.
- `OwnedDatum`: bezit tekst, byte-strings en vectoren en kan opnieuw worden geleend als `Datum`.
- Het PostgreSQL `interval`-type, uitgedrukt in drie componenten: maand, dag en microseconden, waarbij maand en dag kalendertijdsgebonden grootheden zijn en geen numerieke waarden met een vaste duur.
- Een rijstructuur die 16 waarden direct inline opneemt in één `SmallVec`.
- Bevat buffers voor kolommen met vaste breedte, een null-bitmap en `SelVec` voor de selectie van actieve rijen; `SelVec` ondersteunt alles selecteren en bitmaskers.

### Time-out

- Vijf categorieën voor time-outs: instructie, transactie, inactiviteit binnen een transactie, wachttijd op een vergrendeling en sessie-inactiviteit. `sqlstate` en `message` komen overeen met de SQLSTATE en de oorspronkelijke berichttekst van PostgreSQL 19; `is_fatal` maakt onderscheid tussen `ERROR` en `FATAL`.
- Een harde bovengrens die wordt opgelegd op organisatieniveau, databaseniveau of rollenniveau. `strict_multi_org` levert een standaardwaarde voor isolatie tussen meerdere organisaties; `0` betekent dat er op dat niveau geen limiet geldt. `validate_child` weigert subniveaus die soepeler zijn dan hun ouder; `validate_explicit_set` weigert waarden buiten het toegestane bereik en een expliciet ingestelde `0` wanneer de ouder niet nul is (gebruik `RESET` als overerving gewenst is); `clamp_to` verstrakt tijdens runtime bestaande instellingen zodat ze voldoen aan de bovengrens van de ouder.
- De door de sessie aangevraagde time-outwaarde; `0` betekent dat er geen time-out is aangevraagd en dat geen enkele niet-nul bovengrens kan worden omzeild.
- `resolve` kiest de kleinste niet-nulwaarde uit de vier niveaus sessieaanvraag, organisatie, database en rol; `lock_ttl_cap_ms` wordt uitsluitend bepaald door de laatste drie niveaus en kent geen globale bovengrens op procesniveau.
- `resolve_conn_limit`: kiest de kleinste geldige bovengrens voor het aantal verbindingen uit de niveaus organisatie, database en rol; `0` of een negatieve waarde betekent dat op dat niveau geen limiet geldt of dat de waarde van het bovenliggende niveau wordt overgenomen. Als geen van de drie niveaus een limiet heeft ingesteld, wordt `0` geretourneerd.
- Bevat drie groepen `Instant`-eindtijden voor instructies, transacties en vergrendelingen, en biedt `effective_deadline`, `remaining_ms`, `remaining_dur` en `expired_kind`. Bij een gelijke tijd heeft de time-out van de vergrendeling voorrang; de transactie-time-out treedt als eerste in werking, omdat deze het niveau `FATAL` heeft.

### Fouten & hulpmiddelen

- Een geclassificeerde fout. `sqlstate` komt overeen met de PostgreSQL SQLSTATE, `is_retryable` markeert of een conflict opnieuw kan worden geprobeerd, en `to_pg_diag` zet de fout om in diagnostische informatie voor netwerkoverdracht.
- Mapt de velden `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` in de PostgreSQL v3 `ErrorResponse`; biedt `with_detail`, `with_hint`, `with_position`, `with_object` en constructoren voor veelvoorkomende foutscenario's.
- `pg_err`: 269 SQLSTATE-constanten en 3.603 foutmeldingensjablonen, gegenereerd door `tool/pgErrSync.js` uit PostgreSQL 19; `lookup_errmsg_sqlstate` matcht meldingen op basis van letterlijke fragmenten en retourneert de bijbehorende SQLSTATE.
- `Result<T>`: een alias voor een resultaat dat altijd `Error` gebruikt.
- `crc32`, `now_us`: leggen respectievelijk een controlegetal vast en een grofkorrelige klok met microsecondeprecisie.
