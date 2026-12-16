# anydb_base

Grunnleggjande typar som blir delte på tvers av alle lag i anydb: org- og objektidentifikatorar, privilegiebitar, nøkkelintervall, versjonsstemplar, PostgreSQL-tal, nullkopierte `Datum`, kolonnebaserte mikrobatchar og einsarta feil.

Det er berre avhengig av `anydb_int` og utfører ikkje noko I/O. Øvre lag nyttar det til å beskrive org-isolering, grenser for nøkkelrom, nettverkstypar og feilsemantikk.

`OwnedDatum`, `SqlDecimal` og tidsstempeltypar blir brukte samstundes av SQL-motoren, radkoderinga i `core/tuple` og avkodingsstien `kv/tikv`. Avhengnadane til desimaltal med høg presisjon og tid blir difor delte på crate-nivå og blir ikkje delte opp i funksjonar for kvar SQL-dialekt.

## Bruk

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Org 0 er reservert for systemkatalogen; forretningsorgar må vere ulik null.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Halvopent intervall [prefix, strinc(prefix)); eit prefix berre med 0xFF strekkjer seg til slutten av nøkkelrommet.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-tal støttar NaN og positiv og negativ uendeleg.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolonnebaserte mikrobatchar lagrar kolonnar med fast breidd og nyttar ein separat bitmap til å registrere nullverdiar.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Grensesnitt

### Identitet og privilegie

- `OrgId`: ein `u64`-identifikator for org; `SYS` er 0 og reservert for systemkatalogen. `check_user` avviser systemorg.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikatorar for firenivå-namnrom og katalogobjekt (`ScopeId` gir leiande isolering for delte modellar i Mode A; `ColId` fungerer òg som Fory Tag ID).
- `RoleScope`: den administrative rekkjevidda til ein rolle — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Det er den einaste definisjonen i heile arkivet; `to_u8` / `from_u8` er tilgjengelege for koding og dekoding av metadata.
- `StorageEpoch`: lagringsgenerasjonen. `advance` blir brukt til O(1)-trunkering og til å isolere forelda oppgåver.
- `PrivFlag`: privilegiebitar for `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` og `MAINTAIN`, med støtte for bitvise operasjonar og kombinasjonen `ALL`.

### Lagdeling av lagring

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; den varme bana bruker `Hot` som standard.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: lagdeling og skrivepolicy for `Copy`; `HOT_ONLY` er standardalternativet utan overkop; `is_hot_only` og `allows_write` er `const fn`; både `Cold` og `ReadOnly` avviser skriving.

### Nøkkelintervall

- `KeyBound`: tre typar endepunkt — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: halvopent intervall `[begin, end)`; tilbyr `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` og `fingerprint`.
- `strinc`: den direkte etterfølgjaren til eit prefiks; returnerer `None` for eit tomt prefiks eller eit prefiks berre med `0xFF`.

### Versjon og nøkkelrom

- `Tso`: ein 64-bit monoton tidsstempel-orakel som blir tildelt av TiKV PD (46 fysiske millisekund-bitar i den øvre delen + 18 logiske teljarbitar i den nedre delen); tilbyr `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validerer den 24-bitars nøkkelrom-ID-en for klasteret i TiKV API v2 (øvre grense `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` skriv ut 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` gir den eksklusive øvre grensa og returnerer `[b'y']` for det siste nøkkelrommet for å fylgje TiKV-regelen om ein ikkje-tom `end_key`.
- `KeyPrefix`: fysisk nøkkelprefiks i ein inline-stabel (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); tilbyr `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` og `range`.
- `RootScope`: isoleringsscope på klasternivå i TiKV, som omfattar `Default` (`"anydb"`), `Named` (oppretta via `named`; validerer at det ikkje er tomt og ikkje inneheld `'/'`) og `Id(KeyspaceId)`.

### Tal og typar

- `PgNumeric`: endelege desimaltal pluss `NaN`, `Infinity`, `-Infinity`; rekkjefølgja følgjer PostgreSQL; støttar parsing, formatering og halv-avrunding bort frå null.
- `SqlType`: dei innebygde typane i PostgreSQL 19, usigna og breie utvida typar (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), i tillegg til MariaDB- og Oracle-typane `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` er tovegs, og dei utvida typane inneber òg kartleggingar framover og bakover mellom array-OID-ar.
- `OidMap`: opphavleg PostgreSQL-OID og fast utvidingsområde `EXT_BASE`.

### Datamodell

- `Datum<'a>`: lånar tekst, bytestrengar og talsverdiar for avkoding utan kopiering; omfattar òg `Date` (dagar sidan Unix-epoken), `Time` / `TimeTz` (mikrosekund), `Interval`, `Vector`, `Oid` og `Jsonb`.
- `OwnedDatum`: eiger tekst, bytestrengar og vektorar, og kan lånast på nytt som `Datum`.
- Representering med tre komponentar av PostgreSQL-`interval` i månader, dagar og mikrosekund, der månader og dagar er kalenderbaserte storleikar i staden for faste tidsvarigheiter.
- Ei rad som innebyggar 16 verdiar i ein `SmallVec`.
- Ei kolonnebuffer med fast breidd, eit nullbitkart og ein `SelVec` for val av aktive rekker; `SelVec` støttar vel-alle og bitmaskar.

### Tidsavgrensing

- Fem kategoriar for tidsavgrensingar – setning, transaksjon, inaktiv i transaksjon, venting på lås og inaktiv økt. `sqlstate` og `message` svarar til SQLSTATE og den opphavlege meldingsteksten i PostgreSQL 19; `is_fatal` skil mellom `ERROR` og `FATAL`.
- Ein fast øvre grense fastsett på organisasjons-, database- eller rollenivå. `strict_multi_org` oppgjev standardverdien for isolering mellom fleire organisasjonar; `0` tyder at det ikkje finst nokon grense på det nivået. `validate_child` avviser ei innstilling på barnenivå som er mindre streng enn foreldrenivået; `validate_explicit_set` avviser både verdiar utanfor intervallet og ein eksplisitt `0` når foreldrenivået er ulik null (bruk `RESET` to inherit instead); `clamp_to` skjerpar eksisterande innstillingar under køyring til foreldrenivåets øvre grense.
- Tidsavgrensningsverdien som økta har bede om; `0` tyder at det ikkje er bede om noka tidsavgrensing og kan ikkje omgå noko øvre grense som er ulik null.
- `resolve` vel den minste ikkje-null-verdien på dei fire nivåa: økt, organisasjon, database og rolle; `lock_ttl_cap_ms` blir utelukkande fastsett av dei tre sistnemnde nivåa, utan noka global grense på prosessnivå.
- `resolve_conn_limit` vel den minste effektive grensa for tilkoplingar blant organisasjons-, database- og rollenivåa; `0` eller ein negativ verdi tyder at det ikkje finst nokon grense, eller at grensa skal arvast på det nivået. Dersom ingen av dei tre nivåa har sett ei grense, blir `0` returnert.
- Tre sett med `Instant`-fristar for setningar, transaksjonar og låsar, som gjev tilgang til `effective_deadline`, `remaining_ms`, `remaining_dur` og `expired_kind`. Ved likstilling har låsetidsavgrensingar prioritet; transaksjonstidsavgrensingar blir viste først fordi dei er `FATAL`.

### Feil og hjelpemiddel

- Kategoriserte feil. `sqlstate` svarar til PostgreSQL SQLSTATE, `is_retryable` markerer konfliktar som kan prøvast på nytt, og `to_pg_diag` konverterer til ein diagnostikkmelding for overføring over nettverket.
- Kartlegg `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d`-felta i PostgreSQL v3 `ErrorResponse`; tilbyr `with_detail`, `with_hint`, `with_position`, `with_object` og konstruktørar for vanlege feilsituasjonar.
- `pg_err`: 269 SQLSTATE-konstantar og 3 603 mal for feilmeldingar genererte frå PostgreSQL 19 av `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` samsvarar meldingar med bokstavlege fragment og returnerer SQLSTATE.
- `Result<T>`: Ein resultatalias som alltid nyttar `Error`.
- `crc32`, `now_us`: Registrer kontrollsummer og eit grovt klokkemål med mikrosekundoppløysing.
