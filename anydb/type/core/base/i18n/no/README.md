# anydb_base

Felles basetyper for alle lag i anydb: organisasjons- og objektkjennetegn, tillatelsesbiter, nøkkelspenner, versjonstidsstempel, PostgreSQL-talltyper, nullkopierte `Datum`, kolonnebaserte mikropartier og enhetlige feiltyper.

Modulen avhenger bare av `anydb_int` og utfører ingen I/O-operasjoner. Overordnede moduler bruker den til å beskrive organisasjonsisolasjon, grenser for nøkkelrom, nettverksoverføringstyper og feilsemantikk.

`OwnedDatum`, `SqlDecimal` og tidsstempeltyper brukes samtidig av SQL-motoren, radkodingen i `core/tuple` og avkodingsstien i `kv/tikv`. Derfor holdes avhengighetene for desimaltall med høy presisjon og tidsrelaterte data delte på crate-nivå og deles ikke opp i ulike funksjoner etter SQL-dialekt.

## Måling av CPU per forespørsel

`cpu::CpuMeter` leser trådens CPU-klokke når asynkrone oppgaver starter og avsluttes. Ventetid på nettverk og låser blir ikke belastet. Standardtidsfristen for en enkelt CPU-operasjon i den forvaltede tjenestegruppen er 1 sekund.

`UsageSlice` er en fast 128-bytespost som arbeidskjernen leverer til samleren. `user_id` er det stabile databruker-ID-et ved autentisering; null betyr at brukeren ikke er tilordnet. `cpu_ns` lagrer trådens CPU-nanosekunder, som summeres per bruker før omregning. Innloggede roller og diagnostiske tellere i mikrosekunder inngår ikke i belastningen.

## Bruksempel

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organisasjon 0 er reservert for systemkataloger; forretningsorganisasjoner må ha en ikke-null-verdi.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Lukket intervall til venstre, åpent til høyre: [prefix, strinc(prefix)); et prefix bestående utelukkende av 0xFF kan utvides til slutten av nøkkelrommet.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL-talltyper støtter NaN samt positiv og negativ uendelig.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolonnebaserte mikropartier lagrer kolonner med fast bredde og bruker separate bitkart til å registrere nullverdier.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Grensesnitt

### Identitet og tillatelser

- `OrgId`: organisasjonskjennetegn av typen `u64`; `SYS` tilsvarer 0 og er reservert for systemkataloger. `check_user` avslår systemorganisasjonen.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：Identifikatorer for firtrinnsnavnerom og katalogobjekter.
- `RoleScope`: rollens administrasjonsområde — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Denne definisjonen er unik i hele kodebasen; den tilbyr metodene `to_u8` / `from_u8` for koding og avkoding av metadata.
- `StorageEpoch`: lagringsgenerasjon. `advance` brukes til å implementere O(1)-avkortning og isolere utgåtte oppgaver.
- `PrivFlag`: tillatelsesbiter som tilsvarer `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` og `MAINTAIN`; støtter bitvise operasjoner og kombinasjonen `ALL`.

### Lagringslagdeling

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; standard for den varme stien er `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: lagringsdelings- og skrivepolicy for `Copy`; `HOT_ONLY` er standardverdien uten ekstra kostnad; `is_hot_only` og `allows_write` er `const fn`; både `Cold` og `ReadOnly` avslår skriving.

### Nøkkelrom

- `KeyBound`: tre typer endepunkter — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: et halvåpent intervall `[begin, end)`; tilbyr `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` og `fingerprint`.
- `strinc`: den direkte etterfølgeren til et prefix; et tomt prefix eller et prefix bestående utelukkende av `0xFF` returnerer `None`.

### Versjon og nøkkelrom

- `Tso`: en 64-biters monotont økende tidsstempelgenerator tildelt av TiKV PD (46 biters øvre del for fysiske millisekunder + 18 biters nedre del for en logisk teller); tilbyr `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validerer den 24-biters kluster-Nøkkelrom-ID-en for TiKV API v2 (øvre grense `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` returnerer 4 byte `[b'x', b2, b1, b0]`; `api_v2_upper_bound` returnerer en eksklusiv øvre grense, og det siste nøkkelrommet returnerer `[b'y']` for å følge TiKV-regelen om at `end_key` ikke må være tom.
- `KeyPrefix`: et fysisk nøkkelprefix som lagres inline på stabelen (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); tilbyr `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` og `range`.
- `RootScope`: et isolasjonsområde på klusternivå for TiKV, som omfatter `Default` (`"anydb"`), `Named` (opprettet via `named`; validerer at verdien ikke er tom og ikke inneholder `'/'`) og `Id(KeyspaceId)`.

### Tall og typer

- `PgNumeric`: endelige desimaltall samt `NaN`, `Infinity` og `-Infinity`; sorteringen følger PostgreSQL; støtter parsing, formatering og avrunding med halve enheter bort fra null.
- `SqlType`: innebygde typer i PostgreSQL 19, usignerte og brede utvidelsestyper (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), samt `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob` fra MariaDB og Oracle; `oid` / `from_oid` støtter gjensidig konvertering, og utvidelsestypene inneholder også OID-kartlegginger for tabeller i begge retninger.
- `OidMap`: opprinnelige PostgreSQL-OID-er og det faste utvidelsesområdet `EXT_BASE`.

### Datamodell

- `Datum<'a>`: Lår tekst, bytekrager og numeriske verdiar for nullkopieringsdekoding; omfattar òg `Date` (dagar sidan Unix-epoken), `Time` / `TimeTz` (mikrosekund), `Interval`, `Vector`, `Oid` og `Jsonb`.
- `OwnedDatum`: Eier tekst, bytekrager og vektorar, og kan låne dei ut på nytt som `Datum`.
- PostgreSQL-typen `interval`, representert ved dei tre komponentane månad, dag og mikrosekund; månad og dag er kalenderbaserte tidsmengder, ikkje numeriske verdiar med fast varigheit.
- Ein radstruktur som lagrar 16 verdiar direkte inline i ein `SmallVec`.
- Inneheld bufferar for kolonner med fast breidd, eit nullverdi-bitkart og `SelVec` for val av aktive rader; `SelVec` støttar både val av alle og bitmasker.

### Tidsavbrudd

- Fem timeoutkategoriar – setning, transaksjon, inaktivitet i transaksjonen, låsventing og inaktiv sesjon. `sqlstate` og `message` svarar til SQLSTATE og den opphavlege meldingsteksten i PostgreSQL 19; `is_fatal` skil mellom `ERROR` og `FATAL`.
- Ein streng øvre grense på organisasjons-, database- eller rollenivå. `strict_multi_org` gjev ein standardverdi for fleirorganisasjonsisolering; `0` tyder at nivået ikkje har nokon grense. `validate_child` avviser underordna innstillingar som er mindre strenge enn foreldernivået; `validate_explicit_set` avviser verdiar utanfor området og eksplisitt oppsette `0` når foreldernivået ikkje er null (bruk `RESET` dersom arving er ønskt); `clamp_to` stramar den gjeldande innstillinga under køyring slik at ho samsvarar med foreldernivåets øvre grense.
- Timeoutverdien som sesjonen ber om; `0` tyder at ingen timeout er bede om, og at ikkje-null-grenser ikkje kan omgås.
- `resolve` vel den minste ikkje-null-verdien blant dei fire nivåa – sesjonsforespurnad, organisasjon, database og rolle; `lock_ttl_cap_ms` blir berre avgjord av dei tre sistnemnde nivåa og har ingen global grense på prosessnivå.
- `resolve_conn_limit`: Vel den minste gyldige øvre grensa for tilkoplingar blant organisasjons-, database- og rollenivåa; `0` eller ein negativ verdi tyder at nivået ikkje har nokon grense eller arvar frå foreldernivået. Dersom ingen av dei tre nivåa har ei grense, blir `0` returnert.
- Inneheld tre sett med `Instant`-fristed for setning, transaksjon og lås, og tilbyr `effective_deadline`, `remaining_ms`, `remaining_dur` og `expired_kind`. Ved like fristedar har låsetimeouten prioritet; transaksjonstimeouten utløysast først fordi han har nivået `FATAL`.

### Feil og hjelpemidler

- Klassifisert feil. `sqlstate` svarar til PostgreSQL SQLSTATE, `is_retryable` markerer om konflikten kan prøvast på nytt, og `to_pg_diag` konverterer feilen til diagnostisk informasjon for nettverksoverføring.
- Kartlegg felta `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` i PostgreSQL v3 `ErrorResponse`; tilbyr `with_detail`, `with_hint`, `with_position`, `with_object` og konstruktørar for vanlege feilsituasjonar.
- `pg_err`: 269 SQLSTATE-konstantar og 3 603 feilmeldingsskjema genererte frå PostgreSQL 19 av `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` finn SQLSTATE ved å matche meldinga mot bokstavlege fragment.
- `Result<T>`: Ein alias for eit resultat som alltid bruker `Error`.
- `crc32`, `now_us`: Registrerer kontrollsummer og eit grovt klokkeslag med mikrosekundnøyaktigheit.
