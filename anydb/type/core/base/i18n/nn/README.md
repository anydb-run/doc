# anydb_base

Grunnleggjande typar som er felles for alle lag i anydb: organisasjons- og objektkjenneteikn, tillatsbits, nøkkelintervall, versjonstidsstempel, PostgreSQL-taltypar, nullkopierte `Datum`, kolonnebaserte mikropartiar og samla feil.

Denne modulen er berre avhengig av `anydb_int` og inneheld ingen I/O-operasjonar. Overordna modular nyttar han til å skildre organisatorisk isolering, grenser for nøkkelrommet, typar for nettverksoverføring og feilsemantikk.

`OwnedDatum`, `SqlDecimal` og tidsstempeltypar blir samstundes nytta av SQL-motoren, radkodinga i `core/tuple` og avkodingsstien i `kv/tikv`. Difor er avhengigheitene for høg nøyaktig desimalar og tidsrelaterte typar delte på crate-nivå og blir ikkje delte opp i ulike funksjonar etter SQL-dialekt.

## Måling av CPU etter førespurnad

`cpu::CpuMeter` les trådens CPU-klokke når ein asynkron oppgåve startar og sluttar. Tid brukt på å vere i kvile medan ein ventar på nettverk eller lås, blir ikkje rekna med. Tidsfristen for éin enkelt CPU-måling i standardgruppa for vertstjenester er 1 sekund.

`UsageSlice` er ein fast post på 128 byte som arbeidskjernene leverer til samlaren. `user_id` er eit stabilt databrukar-ID ved autentisering; null tyder at brukaren ikkje er tilordna. `cpu_ns` lagrar trådens CPU-tid i nanosekund, som blir samla per brukar og deretter omrekna. Innlogga roller og diagnostiske teljarar i mikrosekund inngår ikkje i målinga.

## Døme på bruk

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organisasjon 0 er reservert for systemkatalogar; forretningsorganisasjonar må ha ein verdi som ikkje er null.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Intervallet er lukka til venstre og ope til høgre: [prefix, strinc(prefix)); eit prefix berre med 0xFF kan utvidast heilt til slutten av nøkkelrommet.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-taltypar støttar NaN samt positiv og negativ uendeleg verdi.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolonnebaserte mikropartiar lagrar kolonnar med fast breidd og nyttar separate bitkart for å registrere nullverdier.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Grensesnitt

### Identitet og tillatingar

- `OrgId`: ein organisasjonsidentifikator av typen `u64`; `SYS` svarar til 0 og er reservert for systemkatalogar. `check_user` avslår systemorganisasjonen.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikatorar for namnerom på fire nivå og katalogobjekt.
- `RoleScope`: forvaltingsområdet til ei rolle — `ClusterSuperuser`, `OrgAdmin` og `DatabaseScoped`. Denne definisjonen er unik i heile kodebasen og tilbyr metodane `to_u8` / `from_u8` for koding og avkoding av metadata.
- `StorageEpoch`: lagringsgenerasjon. `advance` nyttast til å gjennomføre O(1)-avkorting og isolere utdaterte oppgåver.
- `PrivFlag`: tillatsbits som svarar til `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` og `MAINTAIN`. Dei støttar bitvise operasjonar og kombinasjonen `ALL`.

### Lagdeling av lagring

- `StorageTier`: `Hot`, `Hybrid` og `Cold`; standardverdien for den varme stien er `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: lagringsdelings- og skrivepolicyen til `Copy`; `HOT_ONLY` er standardverden utan ekstra kostnad; `is_hot_only` og `allows_write` er `const fn`; både `Cold` og `ReadOnly` avslår skriving.

### Nøkkelintervall

- `KeyBound`: tre typar endepunkt — `Unbounded`, `Included` og `Excluded`.
- `KeyRange`: eit halvopent intervall `[begin, end)`; tilbyr `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` og `fingerprint`.
- `strinc`: den direkte etterfølgjaren til eit prefix; eit tomt prefix eller eit prefix berre med `0xFF` returnerer `None`.

### Versjon og nøkkelrom

- `Tso`: ein 64-bit monoton aukande tidsstempelgenerator tildelt av TiKV PD (46 bit høgste fysiske millisekund + 18 bit lågaste logiske teljar); tilbyr `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validerer den 24-bit klusternøkkelrom-ID-en for TiKV API v2 (øvre grense `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` skriv ut 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` returnerer den eksklusive øvre grensa, og det siste nøkkelrommet returnerer `[b'y']` for å følgje TiKV-regelen om at `end_key` ikkje kan vere tom.
- `KeyPrefix`: ein fysisk nøkkelprefix som ligg direkte på stabelen (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); tilbyr `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` og `range`.
- `RootScope`: eit isoleringsscope på klusternivå i TiKV, som inneheld `Default` (`"anydb"`), `Named` (opretta med `named`; validerer at namnet ikkje er tomt og ikkje inneheld `'/'`) og `Id(KeyspaceId)`.

### Tal og typar

- `PgNumeric`: endelege desimaltal samt `NaN`, `Infinity` og `-Infinity`; sorteringa følgjer PostgreSQL; støttar fortolking, formatering og avrunding med halvfrå-null-regel.
- `SqlType`: innebygde typar i PostgreSQL 19, ulåste og breiare utvida typar (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), i tillegg til `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob` frå MariaDB og Oracle; `oid` / `from_oid` gjer tovegs konvertering, og utvida typar inneheld òg ei kartlegging mellom OID-ar for framover- og bakoverretta arrayar.
- `OidMap`: opphavlege PostgreSQL-OID-ar og det faste utvidingsområdet `EXT_BASE`.

### Datamodell

- `Datum<'a>`: Lån tekst, bytestrimar og numeriske verdiar for nullkopiert dekoding; omfattar òg `Date` (dagar sidan Unix-epoken), `Time` / `TimeTz` (mikrosekund), `Interval`, `Vector`, `Oid` og `Jsonb`.
- `OwnedDatum`: Eig tekst, bytestrimar og vektorar, og kan låne dei ut på nytt som `Datum`.
- PostgreSQL-typen `interval`, representert ved dei tre komponentane månad, dag og mikrosekund; månad og dag er tidsmengder baserte på kalenderen, ikkje numeriske verdiar med fast varigheit.
- Ein radstruktur som lagrar 16 verdiar direkte inline i ein `SmallVec`.
- Inneheld bufferar for kolonnar med fast breidd, ein nullverdi-bitmap og `SelVec` for val av aktive rekkjer; `SelVec` støttar val av alle og bitmasker.

### Tidsavgrensing

- Fem kategoriar for timeoutar – setning, transaksjon, inaktivitet i transaksjon, låsventing og inaktiv sesjon. `sqlstate` og `message` svarar til SQLSTATE og den opphavlege meldingsteksten i PostgreSQL 19; `is_fatal` skil mellom `ERROR` og `FATAL`.
- Strenge øvre grenser pålagde på organisasjons-, database- eller rollenivå. `strict_multi_org` gjev standardverdien for isolering mellom fleire organisasjonar; `0` tyder at nivået ikkje har nokon avgrensing. `validate_child` avslår underordna innstillingar som er mindre strenge enn foreldernivået; `validate_explicit_set` avslår verdiar utanfor området og eksplisitt sette `0` når foreldernivået ikkje er null (bruk `RESET` dersom arving er ønskt); `clamp_to` stramar den gjeldande innstillinga inn under køyring til foreldernivåets øvre grense.
- Timeoutverdien som sesjonen ber om; `0` tyder at ingen timeout er bede om, og at ingen ikkje-null øvre grense kan omgåast.
- `resolve` vel den minste ikkje-null verdien mellom dei fire nivåa for sesjonsforespurnad, organisasjon, database og rolle; `lock_ttl_cap_ms` blir berre avgjord av dei tre sistnemnde nivåa og har ingen global øvre grense på prosessnivå.
- `resolve_conn_limit`: Vel den minste gyldige øvre grensa for tilkoplingar blant organisasjons-, database- og rollenivåa; `0` eller ein negativ verdi tyder at nivået ikkje har nokon avgrensing eller arvar frå foreldernivået. Dersom ingen av dei tre nivåa har ei avgrensing, blir `0` returnert.
- Inneheld tre sett med `Instant`-fristidspunkt for setningar, transaksjonar og låsar, og tilbyr `effective_deadline`, `remaining_ms`, `remaining_dur` og `expired_kind`. Ved samtidige fristar har låsetimeouten prioritet; transaksjonstimeouten utløysast først, fordi han har nivået `FATAL`.

### Feil og hjelpemiddel

- Feilklassifisering. `sqlstate` svarar til PostgreSQL SQLSTATE, `is_retryable` markerer konflikter som kan prøvast på nytt, og `to_pg_diag` konverterer feila til diagnostisk informasjon for nettverksoverføring.
- Mappar felta `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` i PostgreSQL v3 `ErrorResponse`; tilbyr `with_detail`, `with_hint`, `with_position`, `with_object` og konstruktørar for vanlege feilsituasjonar.
- `pg_err`: 269 SQLSTATE-konstantar og 3 603 feilmeldingsskjema genererte av `tool/pgErrSync.js` frå PostgreSQL 19; `lookup_errmsg_sqlstate` finn SQLSTATE ved å matche meldinga mot tekstragment.
- `Result<T>`: Eit alias for eit resultat som alltid bruker `Error`.
- `crc32`, `now_us`: Registrerer kontrollsummer og eit grovt klokkeslag med mikrosekundnøyaktigheit.
