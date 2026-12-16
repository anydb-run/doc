# anydb_base

Temeljne vrste zajedničke svim slojevima anydb-a: identifikatori organizacija i objekata, bitovi ovlasti, rasponi ključeva, vremenske oznake inačica, PostgreSQL numerički tipovi, `Datum` bez kopiranja, stupčani mikro-batchevi i objedinjene pogreške.

Ovisi samo o `anydb_int` i ne obavlja nikakav ulazno-izlazni rad. Viši slojevi koriste ga za opis izolacije organizacija, granica prostora ključeva, tipova prijenosa i semantike neuspjeha.

`OwnedDatum`, `SqlDecimal` i tipovi vremenskih oznaka istodobno se koriste u SQL mehanizmu, kodiranju redaka `core/tuple` i putu dekodiranja `kv/tikv`. Stoga ovisnosti o visokopreciznim decimalnim i vremenskim tipovima ostaju dijeljene na razini krate i ne dijele se na značajke po SQL dijalektu.

## Upotreba

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizacija 0 rezervirana je za sistemski katalog; poslovne organizacije moraju biti različite od nule.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Poluotvoreni interval [prefix, strinc(prefix)); prefiks sastavljen isključivo od 0xFF proteže se do kraja prostora ključeva.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numerički tip podržava NaN te pozitivnu i negativnu beskonačnost.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Stupčani mikro-batchevi pohranjuju stupce fiksne širine i koriste zaseban bitmap za bilježenje null vrijednosti.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Sučelje

### Identitet i ovlasti

- `OrgId`: identifikator organizacije tipa `u64`; `SYS` je 0 i rezerviran je za sistemski katalog. `check_user` odbija sistemsku organizaciju.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikatori objekata u četverorazinskom prostoru imena i katalogu (`ScopeId` osigurava vodeću izolaciju za zajedničke predloške Mode A; `ColId` također služi kao ID oznake Fory).
- `RoleScope`: administrativni domet uloge — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. To je jedinstvena definicija u cijelom spremištu; `to_u8` / `from_u8` dostupni su za kodiranje i dekodiranje metapodataka.
- `StorageEpoch`: generacija pohrane. `advance` koristi se za O(1) skraćivanje i izolaciju zastarjelih zadataka.
- `PrivFlag`: bitovi ovlasti za `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` i `MAINTAIN`, uz podršku za bitovne operacije i kombinaciju `ALL`.

### Slojevanje pohrane

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; vrući put zadano je `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: slojevanje i politika pisanja za `Copy`; `HOT_ONLY` je zadano bez dodatnog opterećenja; `is_hot_only` i `allows_write` su `const fn`; `Cold` ili `ReadOnly` odbijaju pisanje.

### Rasponi ključeva

- `KeyBound`: tri vrste krajnjih točaka — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: poluotvoreni interval `[begin, end)`; pruža `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` i `fingerprint`.
- `strinc`: neposredni sljedbenik prefiksa; vraća `None` za prazan prefiks ili prefiks sastavljen isključivo od `0xFF`.

### Verzija i prostor ključeva

- `Tso`: 64-bitni monotoni orakl vremenskih oznaka koji dodjeljuje TiKV PD (46 visokorednih bitova fizičkih milisekundi + 18 niskorednih bitova logičkog brojača); pruža `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: provjerava 24-bitni ID klastera prostora ključeva za TiKV API v2 (gornja granica `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` ispisuje 4 bajta `[b'x', b2, b1, b0]`; `api_v2_upper_bound` daje isključivu gornju granicu, vraćajući `[b'y']` za posljednji prostor ključeva radi usklađenosti s TiKV-ovim pravilom neupražnjenog `end_key`.
- `KeyPrefix`: fizički prefiks ključa u inline-steku (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); pruža `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` i `range`.
- `RootScope`: izolacijski opseg na razini klastera TiKV, koji sadržava `Default` (`"anydb"`), `Named` (konstruiran putem `named`; provjerava se da nije prazan i ne sadržava `'/'`) i `Id(KeyspaceId)`.

### Brojevi i tipovi

- `PgNumeric`: konačni decimalni brojevi te `NaN`, `Infinity`, `-Infinity`; poredak slijedi PostgreSQL; podržava parsiranje, formatiranje i zaokruživanje napola od nule.
- `SqlType`: ugrađeni tipovi PostgreSQLa 19, bezpredznani i prošireni tipovi širokog opsega (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), kao i MariaDB-ovi i Oracleovi `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob`; `oid` / `from_oid` dvosmjerno su povezani, a prošireni tipovi također nose preslikavanja unaprijed i unazad za OID-ove nizova.
- `OidMap`: izvorni OID PostgreSQLa i fiksni raspon proširenja `EXT_BASE`.

### Model podataka

- `Datum<'a>`: posuđuje tekst, nizove bajtova i brojčane vrijednosti radi dekodiranja bez kopiranja; također uključuje `Date` (broj dana od Unixove epohe), `Time` / `TimeTz` (mikrosekunde), `Interval`, `Vector`, `Oid` i `Jsonb`.
- `OwnedDatum`: posjeduje tekst, nizove bajtova i vektore te se može ponovno posuditi kao `Datum`.
- `PgInterval`: Prikaz u tri komponente PostgreSQLovog `interval`a u mjesecima, danima i mikrosekundama, pri čemu su mjeseci i dani kalendarske veličine, a ne fiksna trajanja.
- `RowSlice<'a>`: Redak koji unutar `SmallVec` u sebi drži 16 vrijednosti.
- `BatchChunk`: Puferski spremnik stupca fiksne širine, bitmapa nula i `SelVec` za odabir aktivnih redaka; `SelVec` podržava odabir svih elemenata i masku bitova.

### Vrijeme čekanja

- `TimeoutKind`: Pet kategorija vremena čekanja — instrukcija, transakcija, neaktivnost unutar transakcije, čekanje zaključavanja i neaktivnost sesije. `sqlstate` i `message` preslikavaju se na SQLSTATE i izvorni tekst poruke iz PostgreSQLa 19; `is_fatal` razlikuje `ERROR` od `FATAL`.
- `TimeoutCeiling`: Stroga gornja granica postavljena na razini organizacije, baze podataka ili uloge. `strict_multi_org` zadaje zadanu vrijednost za izolaciju više organizacija; `0` znači da na toj razini nema ograničenja. `validate_child` odbija postavku na razini djeteta koja je popustljivija od postavke roditelja; `validate_explicit_set` odbija i vrijednosti izvan dopuštenog raspona i eksplicitno `0` kada roditelj ima vrijednost različitu od nule (umjesto toga upotrijebite `RESET` za nasljeđivanje); `clamp_to` u stvarnom vremenu pooštrava postojeće postavke na gornju granicu roditelja.
- `TimeoutCfg`: Vrijednost vremena čekanja koju je sesija zatražila; `0` znači da nije zatraženo i ne može zaobići bilo koju gornju granicu koja nije nula.
- `EffectiveTimeout`: `resolve` odabire najmanju vrijednost različitu od nule među četirima razinama — zahtjevom sesije, organizacijom, bazom podataka i ulogom; `lock_ttl_cap_ms` određuju isključivo posljednje tri razine, bez globalne granice na razini procesa.
- `resolve_conn_limit`: Odabire najmanju učinkovitu gornju granicu veza među razinama organizacije, baze podataka i uloge; `0` ili negativna vrijednost znači da na toj razini nema ograničenja ili da se ono nasljeđuje. Ako nijedna od triju razina ne postavlja ograničenje, vraća `0`.
- `TimeoutBudget`: Tri skupa rokova `Instant` za instrukcije, transakcije i zaključavanja, koji izlažu `effective_deadline`, `remaining_ms`, `remaining_dur` i `expired_kind`. U slučaju izjednačenja prednost imaju rokovi za zaključavanje; rokovi za transakcije prijavljuju se prvi jer su `FATAL`.

### Pogreške i pomoćne funkcije

- `Error`: Kategorizirane pogreške. `sqlstate` preslikava se na PostgreSQLov SQLSTATE, `is_retryable` označava sukobe koji se mogu ponoviti, a `to_pg_diag` pretvara ih u dijagnostički zapis za prijenos.
- `PgDiag`: Preslikava polja `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` iz PostgreSQLovog v3 `ErrorResponse`; pruža `with_detail`, `with_hint`, `with_position`, `with_object` te konstruktore za uobičajene slučajeve pogrešaka.
- `pg_err`: 269 SQLSTATE konstanti i 3.603 predloška poruka o pogreškama generiranih iz PostgreSQL-a 19 pomoću `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` uparuje poruke prema doslovnim fragmentima i vraća SQLSTATE.
- `Result<T>`: Alias rezultata koji uvijek koristi `Error`.
- `crc32`, `now_us`: Bilježe kontrolne zbrojeve zapisa i grubi sat s mikrosekundnom razlučivošću.
