# anydb_base

Osnovni tipovi zajednički za sve slojeve anydb-a: identifikatori zakupaca i objekata, bitovi dozvola, opsezi ključeva, vremenske oznake verzija, PostgreSQL numerički tipovi, `Datum` bez kopiranja, kolonski mikro-bičevi i jedinstvena semantika grešaka.

Zavisi isključivo od `anydb_int` i ne obavlja ulazno-izlazne operacije. Viši slojevi ga koriste za opisivanje izolacije zakupaca, granica prostora ključeva, tipova u radu i semantike neuspeha.

`OwnedDatum`, `SqlDecimal` i tipovi vremenskih žigova koriste ih istovremeno SQL mehanizam, kodiranje redova u `core/tuple` i dekodiranje u `kv/tikv`, pa se visokoprecizni decimalni i vremenske zavisnosti dele na nivou celog crate-a, bez razdvajanja funkcionalnosti prema SQL dijalektima.

## Korišćenje

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // Zakupac sa ID-jem 0 rezervisan je za sistemski direktorijum; poslovni zakupci moraju imati ID različit od nule.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Poluotvoreni interval [prefix, strinc(prefix)); prefiks sastavljen isključivo od 0xFF proteže se do kraja prostora ključeva.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numeric podržava NaN, pozitivnu i negativnu beskonačnost.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Kolonski mikro-bičevi čuvaju kolone konstantne širine i zasebnim bitmapama beleže prazne vrednosti.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfejsi

### Identifikatori i dozvole

- `TenantId`: identifikator zakupca tipa `u64`; `SYS` ima vrednost 0 i rezervisan je za sistemski direktorijum; `check_user` odbija sistemskog zakupca.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikatori objekata u četiri nivoa prostora imena i direktorijuma (`ScopeId` se koristi za izolaciju predmeta zajedničkih šablona u Mode A, dok `ColId` istovremeno služi i kao Fory Tag ID).
- `RoleScope`: administrativni domet uloge — `ClusterSuperuser`, `TenantAdmin` i `DatabaseScoped`; definisan je jedinstveno u celom skladištu, a `to_u8` / `from_u8` služe za kodiranje i dekodiranje metapodataka.
- `StorageEpoch`: generacija skladišta; `advance` se koristi za O(1) skraćivanje i izolaciju starih zadataka.
- `PrivFlag`: bitovi dozvola `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` i `MAINTAIN`, uz podršku za bitovske operacije i kombinaciju `ALL`.

### Hierarhija skladištenja

- `StorageTier`: `Hot`, `Hybrid` i `Cold`; podrazumevana vrednost za vruće putanje je `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly` i `ReadOnly`.
- `TierPolicy`: strategija slojevanja i pisanja za `Copy`; `HOT_ONLY` je podrazumevana vrednost bez dodatnih troškova, dok su `is_hot_only` i `allows_write` `const fn`; `Cold` i `ReadOnly` odbijaju zapisivanje.

### Opsezi ključeva

- `KeyBound`: tri vrste krajnjih tačaka — `Unbounded`, `Included` i `Excluded`.
- `KeyRange`: poluotvoreni interval `[begin, end)` koji pruža `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` i `fingerprint`.
- `strinc`: neposredni sledbenik prefiksa; za prazan prefiks ili prefiks sastavljen isključivo od `0xFF` vraća `None`.

### Verzije i prostor ključeva

- `Tso`: 64-bitni monotoni Timestamp Oracle koji dodeljuje TiKV PD (visokih 46 bita za fizičke milisekunde + niskih 18 bita za logički brojač); pruža `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: proverava 24-bitni ID keyspace-a klastera za TiKV API v2 (maksimalna vrednost `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` vraća 4 bajta `[b'x', b2, b1, b0]`, dok `api_v2_upper_bound` daje ekskluzivnu gornju granicu — keyspace na kraju vraća `[b'y']` kako bi se uskladilo sa TiKV-ovim pravilom da `end_key` ne sme biti prazan.
- `KeyPrefix`: fizički prefiks ključa koji se inline čuva u steku (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); pruža `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` i `range`.
- `RootScope`: izolaciona domena na nivou TiKV klastera, koja obuhvata `Default` (`"anydb"`), `Named` (konstruiše se pomoću `named` i proverava da nije prazan i ne sadrži `'/'`) i `Id(KeyspaceId)`.

### Numerički tipovi i tipovi podataka

- `PgNumeric`: decimalni tip sa konačnom preciznošću, kao i `NaN`, `Infinity` i `-Infinity`; poređenje se zasniva na PostgreSQL pravilima; podržani su parsiranje, formatiranje i zaokruživanje polovine udaljenosti od nule.
- `SqlType`: ugrađeni tipovi PostgreSQL 19, neoznačeni i tipovi sa većom širinom (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), kao i MariaDB-ovi i Oracle-ovi `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` i `clob`; `oid` / `from_oid` obezbeđuju obostrano preslikavanje, dok prošireni tipovi imaju i direktno i obrnuto preslikavanje za OID-ove nizova.
- `OidMap`: preslikavanje između izvornih PostgreSQL OID-ova i fiksnog intervala proširenja `EXT_BASE`.

### Model podataka

- `Datum<'a>`: pozajmljuje tekst, nizove bajtova i numeričke vrednosti radi dekodiranja bez kopiranja; tu su i `Date` (broj dana od Unix epohe), `Time` / `TimeTz` (mikrosekunde), `Interval`, `Vector`, `Oid` i `Jsonb`.
- `OwnedDatum`: poseduje tekst, nizove bajtova i vektore, a može se ponovo pozajmiti kao `Datum`.
- `PgInterval`: trodelna reprezentacija PostgreSQL `interval` tipa, sa mesecima, danima i mikrosekundama; meseci i dani predstavljaju kalendarske količine, a ne trajanja fiksne dužine.
- `RowSlice<'a>`: `SmallVec` koji čuva inline 16 vrednosti po redu.
- `BatchChunk`: bafer kolona fiksne širine, bitmapa za NULL vrednosti i `SelVec` za izbor aktivnih redova; `SelVec` podržava izbor svih redova i bit-maske.

### Vreme isteka

- `TimeoutKind`: pet vrsta isteka vremena: za upit, transakciju, neaktivnost unutar transakcije, čekanje na zaključavanje i neaktivnost sesije; `sqlstate` i `message` odgovaraju SQLSTATE-u i izvornom tekstu iz PostgreSQL 19, a `is_fatal` razlikuje `ERROR` od `FATAL`.
- `TimeoutCeiling`: strog gornji limit koji se može primeniti na nivou zakupca, baze podataka ili uloge; `strict_multi_tenant` daje podrazumevanu vrednost za izolaciju više zakupaca; `0` znači da taj nivo nema limit. `validate_child` odbija konfiguraciju podnivoa širu od roditeljskog nivoa; `validate_explicit_set` kada roditeljski nivo ima vrednost različitu od nule odbija i vrednosti izvan granica i eksplicitni `0` (umesto toga koristi se `RESET` za nasleđivanje); `clamp_to` u radnom režimu stegava postojeću konfiguraciju u skladu sa roditeljskim nivoom.
- `TimeoutCfg`: vrednosti isteka koje sesija zahteva; `0` znači da zahtev nije dat i ne može zaobići nijedan nenul limit.
- `EffectiveTimeout`: `resolve` uzima najmanju nenultu vrednost među četiri: zahtev sesije, zakupac, baza podataka i uloga; `lock_ttl_cap_ms` određuju samo zadnja tri nivoa, ne postoji globalni limit na nivou procesa.
- `resolve_conn_limit`: uzima najmanji važeći gornji limit veza među tri nivoa – zakupac, baza podataka i uloga; `0` i negativne vrednosti znače da taj nivo nema limit ili da nasleđuje vrednost; ako nijedan od tri nivoa ne zada limit, vraća se `0`.
- `TimeoutBudget`: tri grupe vremenskih oznaka `Instant` za istek upita, transakcije i zaključavanja; pruža `effective_deadline`, `remaining_ms`, `remaining_dur` i `expired_kind`; u slučaju izjednačenosti prioritet ima zaključavanje, a istek transakcije prijavljuje se prvo zbog `FATAL`.

### Greške i alati

- `Error`: kategorisana greška; `sqlstate` mapira PostgreSQL SQLSTATE, `is_retryable` označava sukoobe koji se mogu ponoviti, a `to_pg_diag` pretvara u online dijagnostiku.
- `PgDiag`: mapira polja `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` iz PostgreSQL v3 `ErrorResponse` i pruža `with_detail`, `with_hint`, `with_position`, `with_object` kao i konstruktore za često pojavljujuće greške.
- `pg_err`: 269 SQLSTATE konstanti i 3603 šablona poruka o greškama koje je `tool/pgErrSync.js` generisao iz PostgreSQL 19; `lookup_errmsg_sqlstate` traži poruku po fragmentima doslovnog niza i vraća SQLSTATE.
- `Result<T>`: sinonim za rezultat koji uvek koristi `Error`.
- `crc32`, `now_us`: CRC provera i sat grube rezolucije na nivou mikrosekundi.
