# anydb_base

Zajedničke temeljne vrste za sve slojeve anydb-a: identifikatori najamnika i objekata, zastorice dopuštenja, rasponi ključeva, vremenske oznake verzija, PostgreSQL brojevi, `Datum` bez kopiranja, stupčasti mikrobatchi i jedinstvene pogreške.

Oslanja se samo na `anydb_int` i ne obavlja I/O. Viši slojevi koriste ga za opis izolacije najamnika, granica prostora ključeva, žičanih vrsta i semantike neuspjeha.

`OwnedDatum`, `SqlDecimal` i vrste vremenskih oznaka zajedno koriste SQL mehanizam, kodiranje redaka iz `core/tuple` i putanje dekodiranja iz `kv/tikv`; stoga se ovisnosti o visokopreciznim decimalnim brojevima i vremenu održavaju na razini cratea, a značajke se ne razdvajaju prema SQL dijalektima.

## Korištenje

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Najamnik s ID-jem 0 rezerviran je za sistemski katalog; poslovni najamnici moraju imati ID različit od nule.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Poluotvoreni raspon [prefix, strinc(prefix)); prefiks sastavljen isključivo od 0xFF proteže se do kraja prostora ključeva.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric podržava NaN te pozitivnu i negativnu beskonačnost.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Stupčasti mikrobatchi spremaju stupce stalne širine, a za bilježenje praznih vrijednosti koriste zasebnu bitmap.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Sučelja

### Identifikatori i dopuštenja

- `TenantId`: identifikator najamnika tipa `u64`; `SYS` ima vrijednost 0 i rezerviran je za sistemski katalog; `check_user` odbija sustavne najamnike.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikatori četiri razine prostora imena i katalogskih objekata (`ScopeId` služi za predvođnu izolaciju zajedničkih predložaka u načinu A, a `ColId` se istodobno koristi kao ID oznake Fory).
- `RoleScope`: administrativni domet uloge — `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`; jedinstveno definiran u cijelom spremištu; `to_u8` / `from_u8` služe za kodiranje i dekodiranje metapodataka.
- `StorageEpoch`: generacija pohrane; `advance` koristi se za O(1) skraćivanje i izolaciju starih zadataka.
- `PrivFlag`: zastorice dopuštenja `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` i `MAINTAIN`; podržava bitne operacije i kombinaciju `ALL`.

### Razredi pohrane

- `StorageTier`: `Hot`, `Hybrid` i `Cold`; zadana vrijednost za vruće putanje je `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly` i `ReadOnly`.
- `TierPolicy`: strategija razvrstavanja i pisanja za `Copy`; `HOT_ONLY` je zadana vrijednost bez dodatnih troškova, a `is_hot_only` i `allows_write` su `const fn`; `Cold` i `ReadOnly` odbijaju zapisivanje.

### Rasponi ključeva

- `KeyBound`: tri vrste krajnjih točaka — `Unbounded`, `Included` i `Excluded`.
- `KeyRange`: poluotvoreni raspon `[begin, end)`; pruža `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` i `fingerprint`.
- `strinc`: neposredni sljedbenik prefiksa; prazan prefiks ili prefiks sastavljen isključivo od `0xFF` vraća `None`.

### Verzije i prostor ključeva

- `Tso`: 64-bitni monotoni Timestamp Oracle koji dodjeljuje TiKV PD (visokih 46 bita za fizičke milisekunde + niskih 18 bita za logički brojač); pruža `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: provjerava 24-bitni ID keyspacea klastera za TiKV API v2 (gornja granica `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` ispisuje 4 bajta `[b'x', b2, b1, b0]`; `api_v2_upper_bound` daje isključivu gornju granicu, a posljednji keyspace vraća `[b'y']` radi usklađenosti s TiKV-ovim pravilom da `end_key` ne smije biti prazan.
- `KeyPrefix`: fizički prefiks ključa spremljen u inline-steku (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); pruža `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` i `range`.
- `RootScope`: izolacijski korijenski domen na razini TiKV klastera; obuhvaća `Default` (`"anydb"`), `Named` (konstruira se s `named`, provjerava da nije prazan i da ne sadrži `'/'`) i `Id(KeyspaceId)`.

### Brojevi i vrste

- `PgNumeric`: konačni decimalni brojevi uz `NaN`, `Infinity` i `-Infinity`; redoslijed slijedi PostgreSQL; podržava parsiranje, formatiranje i zaokruživanje na pola dalje od nule.
- `SqlType`: ugrađene vrste PostgreSQLa 19, neoznačene i proširene vrste velike širine (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), kao i MariaDB-ove i Oracleove `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` i `clob`; `oid` / `from_oid` omogućuje obostrano preslikavanje, a proširene vrste pružaju i izravno i obrnuto preslikavanje OID-ova nizova.
- `OidMap`: izvorni OID-ovi PostgreSQLa i fiksni raspon proširenja `EXT_BASE`.

### Model podataka

- `Datum<'a>`: posuđuje tekst, nizove bajtova i brojeve te omogućuje dekodiranje bez kopiranja; tu su i `Date` (broj dana od Unixovog početka), `Time` / `TimeTz` (mikrosekunde), `Interval`, `Vector`, `Oid` i `Jsonb`.
- `OwnedDatum`: posjeduje tekst, nizove bajtova i vektore te se može ponovno posuditi kao `Datum`.
- `PgInterval`: trodijelni prikaz PostgreSQLovog `intervala` s mjesecima, danima i mikrosekundama; mjeseci i dani predstavljaju kalendarske količine, a ne trajanja s fiksnom duljinom.
- `RowSlice<'a>`: redak sa 16 vrijednosti ugrađenih izravno u `SmallVec`.
- `BatchChunk`: međuspremnik stupaca fiksne širine, bitmapa null vrijednosti i `SelVec` za odabir aktivnih redaka; `SelVec` podržava odabir svih redaka i bitmasku.

### Vremenska ograničenja

- `TimeoutKind`: pet vrsta vremenskih ograničenja — za upit, transakciju, neaktivnost unutar transakcije, čekanje zaključavanja i neaktivnost sesije; `sqlstate` i `message` odgovaraju SQLSTATE-u i izvornom tekstu iz PostgreSQLa 19, a `is_fatal` razlikuje `ERROR` od `FATAL`.
- `TimeoutCeiling`: kruta gornja granica koju nameće bilo koja razina — najmoprimac, baza ili uloga; `strict_multi_tenant` daje zadanu vrijednost za izolaciju više najmoprimaca; `0` znači da ta razina nema ograničenja. `validate_child` odbija konfiguracije podrazine koje su blaže od roditeljske razine, `validate_explicit_set` kada roditeljska razina nije nula odbija i vrijednosti izvan granica i eksplicitnu `0` (umjesto toga koristi se `RESET` za nasljeđivanje), a `clamp_to` tijekom izvođenja postojeću konfiguraciju prilagođava strožim ograničenjima roditeljske razine.
- `TimeoutCfg`: vrijednosti vremenskih ograničenja koje zahtijeva sesija; `0` znači da zahtjev nije postavljen i ne može zaobići nijednu gornju granicu različitu od nule.
- `EffectiveTimeout`: `resolve` uzima najmanju vrijednost različitu od nule među zahtjevom sesije i trima razinama — najmoprimcem, bazom i ulogom; `lock_ttl_cap_ms` određuju samo posljednje tri razine i ne postoji globalna gornja granica na razini procesa.
- `resolve_conn_limit`: uzima najmanju valjanu gornju granicu veza među trima razinama — najmoprimcem, bazom i ulogom; `0` i negativne vrijednosti znače da ta razina nema ograničenja ili da se nasljeđuje, a kada nijedna od triju razina ne postavlja ograničenje, vraća se `0`.
- `TimeoutBudget`: tri skupine krajnjih trenutaka `Instant` — za upit, transakciju i zaključavanja; pruža `effective_deadline`, `remaining_ms`, `remaining_dur` i `expired_kind`; u slučaju izjednačenosti prednost imaju zaključavanja, a vremensko ograničenje transakcije prijavljuje se prije zbog `FATAL`.

### Pogreške i alati

- `Error`: kategorizirane pogreške; `sqlstate` preslikava PostgreSQL SQLSTATE, `is_retryable` označava sukobe koji se mogu ponoviti, a `to_pg_diag` pretvara ih u dijagnostiku za produkcijsko okruženje.
- `PgDiag`: preslikava polja `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` iz PostgreSQLovog v3 `ErrorResponse` i pruža `with_detail`, `with_hint`, `with_position`, `with_object` te konstruktore za česte pogreške.
- `pg_err`: 269 SQLSTATE konstanti i 3603 predloška poruka o pogreškama koje je `tool/pgErrSync.js` generirao iz PostgreSQLa 19; `lookup_errmsg_sqlstate` uspoređuje poruke prema fragmentima doslovnog teksta i vraća SQLSTATE.
- `Result<T>`: alias za rezultat koji uvijek koristi `Error`.
- `crc32`, `now_us`: provjera integriteta zapisa i grubi sat na razini mikrosekundi.
