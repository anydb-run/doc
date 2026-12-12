# anydb_base

Grunntypar felles for alle lag i anydb: identifikatorar for leigetarar og objekt, tillatsbits, nøkkelintervall, versjonstidstempel, PostgreSQL-tal, nullkopierte `Datum`, kolonnebaserte mikropartiar og felles feilhandsaming.

Han er berre avhengig av `anydb_int` og utfører ikkje IO. Overordna lag brukar han til å skildre leigetararisolering, grenser for nøkkelrommet, typar i drift og feilsemantikk.

`OwnedDatum`, `SqlDecimal` og tidstempeltypar blir brukte samstundes av SQL-motoren, radkodinga i `core/tuple` og avkodingsstien i `kv/tikv`. Difor blir høgpresisjonsdesimalar og tidsavhengnader delte på crate-nivå og blir ikkje splitta etter SQL-dialekt.

## Bruk

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Leigetarar med ID 0 er reserverte for systemkatalogen; forretningsleigetarar må ha ein ID som ikkje er null.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Halvopent intervall [prefix, strinc(prefix)); eit prefix beståande berre av 0xFF strekkjer seg til slutten av nøkkelrommet.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric støttar NaN og både positiv og negativ uendeleg.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolonnebaserte mikropartiar lagrar kolonnar med fast breidd og bruker eit eige bitkart for å registrere nullverdier.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Grensesnitt

### Identifikatorar og tillatingar

- `TenantId`: Leigetararidentifikator som `u64`; `SYS` er 0 og er reservert for systemkatalogen; `check_user` avslår systemleigetarar.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: Identifikatorar for fire nivå av namnerom og katalogobjekt (`ScopeId` blir brukt til innleiande isolering av delte maler i Mode A, og `ColId` blir samstundes brukt som Fory Tag ID).
- `RoleScope`: Administrativ rekkjevidd for roller: `ClusterSuperuser`, `TenantAdmin` og `DatabaseScoped`. Definisjonen er unik for heile lageret, og `to_u8` / `from_u8` blir brukte til koding og avkoding av metadata.
- `StorageEpoch`: Lagringsgenerasjon; `advance` blir brukt til å kutte bort og isolere gamle oppgåver på O(1).
- `PrivFlag`: Tillatsbits for `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` og `MAINTAIN`, med støtte for bitvis operasjonar og kombinasjonen `ALL`.

### Lagringshierarki

- `StorageTier`: `Hot`, `Hybrid` og `Cold`; standard for varme stiar er `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly` og `ReadOnly`.
- `TierPolicy`: Hierarki og skrivepolicy for `Copy`; `HOT_ONLY` er standardverdien utan ekstra kostnad, og `is_hot_only` og `allows_write` er `const fn`; både `Cold` og `ReadOnly` avslår skriving.

### Nøkkelintervall

- `KeyBound`: Dei tre endepunkta `Unbounded`, `Included` og `Excluded`.
- `KeyRange`: Halvopent intervall `[begin, end)` med `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` og `fingerprint`.
- `strinc`: Den nærmaste etterfølgjaren til eit prefix; eit tomt prefix eller eit prefix beståande berre av `0xFF` returnerer `None`.

### Versjonar og nøkkelrom

- `Tso`: Eit 64-bitars monotonisk Timestamp Oracle tildelt av TiKV PD (46 bit for fysiske millisekund + 18 bit for logisk teljar), med `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: Validerer det 24-bitars keyspace-ID-en til TiKV API v2 (øvre grense `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` skriv ut dei fire bytea `[b'x', b2, b1, b0]`; `api_v2_upper_bound` gir den eksklusive øvre grensa, og det siste keyspace-området returnerer `[b'y']` for å samsvare med TiKV-regelen om at `end_key` ikkje kan vere tom.
- `KeyPrefix`: Det fysiske nøkkelprefixet som blir lagra i ein inline-stakk (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), med `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` og `range`.
- `RootScope`: Det klusterbaserte rotisolasjonsdomenet til TiKV, som omfattar `Default` (`"anydb"`), `Named` (konstruert med `named` og validert for å vere ikkje tomt og ikkje innehalde `'/'`) og `Id(KeyspaceId)`.

### Tal og typar

- `PgNumeric`: Endelige desimaltal med `NaN`, `Infinity` og `-Infinity`, sorterte i same rekkjefølgje som PostgreSQL; støttar parsing, formatering og avrunding halveint vekk frå null.
- `SqlType`: Innbygde typar i PostgreSQL 19, usigna typar og typar med høg bitbreidd (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), i tillegg til `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` og `clob` frå MariaDB og Oracle; `oid` / `from_oid` gir tovegs kartlegging, og utvida typar har òg direkte og omvendt kartlegging for array-OID-ar.
- `OidMap`: OIDs frå PostgreSQL og det faste utvidingsintervallet `EXT_BASE`.

### Datamodell

- `Datum<'a>`: Lånar tekst, bytestrengar og tal for avkoding utan kopiering; dessutan `Date` (dagar sidan Unix-epoken), `Time` / `TimeTz` (mikrosekund), `Interval`, `Vector`, `Oid` og `Jsonb`.
- `OwnedDatum`: Eig tekst, bytestrengar og vektorar og kan låne dei ut att som `Datum`.
- `PgInterval`: Tredelt representasjon av PostgreSQL `interval` med månader, dagar og mikrosekund; månader og dagar er kalenderstorleikar, ikkje faste tidsvarigheiter.
- `RowSlice<'a>`：ei rad i `SmallVec` som inneheld 16 verdiar inline.
- `BatchChunk`：bufferar for fastbreiddekolonnar, nullbitkart og `SelVec` for val av aktive rekkjer; `SelVec` støttar vel-alle og bitmasker.

### Tidsavbrot

- `TimeoutKind`：fem typar tidsavbrot: setning, transaksjon, inaktivitet i transaksjon, venting på lås og inaktiv sesjon. `sqlstate` og `message` svarar til SQLSTATE og originaltekst i PostgreSQL 19, medan `is_fatal` skil mellom `ERROR` og `FATAL`.
- `TimeoutCeiling`：ein hard øvre grense som kan setjast på eit av nivåa leigetakar, database eller rolle. `strict_multi_tenant` gjev standardverdien for fleirleigetakarskileing; `0` tyder at nivået ikkje har nokon grense. `validate_child` avviser konfigurasjonar for undernivå som er mindre strenge enn overnivået, `validate_explicit_set` avviser både verdiar utanfor grensa og eksplisitt `0` (i staden brukar ein `RESET` for å arve) når overnivået er ikkje-null, og `clamp_to` stramar inn den eksisterande konfigurasjonen etter overnivået under køyring.
- `TimeoutCfg`：tidsavbrotverdien som sesjonen ber om, `0` tyder at det ikkje er bede om, og kan ikkje omgå noka ikkje-null-grense.
- `EffectiveTimeout`：`resolve` tek den minste ikkje-null-verdien blant sesjonsforespurnaden og dei fire nivåa leigetakar, database og rolle; `lock_ttl_cap_ms` blir berre avgjord av dei tre siste nivåa, det finst ingen global grense på prosessnivå.
- `resolve_conn_limit`: tek den minste gyldige øvre grensa for tilkoplingar blant dei tre nivåa leigetakar, database og rolle. `0` og negative tal tyder at nivået ikkje har nokon grense eller arvar frå overnivået. Dersom ingen av dei tre nivåa set ei grense, blir `0` returnert.
- `TimeoutBudget`: tre sett med `Instant`-tidsfristar for setningar, transaksjonar og lås, som gjev `effective_deadline`, `remaining_ms`, `remaining_dur` og `expired_kind`. Ved uavgjord prioriterer lås, medan transaksjonstidsavbrot blir rapportert først på grunn av `FATAL`.

### Feil og verktøy

- `Error`: klassifiserer feil. `sqlstate` kartlegg PostgreSQL SQLSTATE, `is_retryable` markerer om ein konflikt kan prøvast på nytt, og `to_pg_diag` omgjer feilen til nettbasert diagnostikk.
- `PgDiag`: kartlegg felta `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` i PostgreSQL v3 `ErrorResponse`, og tilbyr `with_detail`, `with_hint`, `with_position`, `with_object` samt konstruktørar for hyauste feilmeldingar.
- `pg_err`: 269 SQLSTATE-konstantar og 3603 feilmeldingsskjema genererte av `tool/pgErrSync.js` frå PostgreSQL 19. `lookup_errmsg_sqlstate` matchar meldingar etter bokstavlege fragment og returnerer SQLSTATE.
- `Result<T>`: ein fast resultatalias som alltid bruker `Error`.
- `crc32`, `now_us`: kontrollsum og grovt klokkeslag på mikrosekundnivå.
