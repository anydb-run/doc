# anydb_base

Osnovni tipovi zajednički svim slojevima anydb-a: organizacijski i objektni identifikatori, bitovi ovlasti, rasponi ključeva, vremenske oznake verzija, PostgreSQL numerički tipovi, nultokopirajući `Datum`, stupčani mikro-batchevi te uniformne greške.

Ovaj modul ovisi isključivo o `anydb_int` i ne uključuje nikakve I/O operacije. Gornji moduli koriste ga za opisivanje organizacijske izolacije, granica ključnog prostora, tipova mrežnog prijenosa i semantike neuspjeha.

`OwnedDatum`, `SqlDecimal` i vremenske oznake tipovi konkuriraju se u SQL jezgri, kodiranju redaka u `core/tuple` te dekodirajućim putanjama u `kv/tikv`. Stoga su ovisnosti o visokopreciznom decimalnom računu i vremenu na razini crate-a zadržane zajedničke, a ne dijele se na različite funkcije po SQL dijalektima.

## Mjerenje CPU po zahtjevu

`cpu::CpuMeter` čita sat CPU niti pri pokretanju i završetku asinkronih zadataka. Vrijeme suspenzije na mreži i zaključavanjima ne naplaćuje se. Ograničenje CPU za pojedinačni poziv u podrazumljenoj grupi upravljanja iznosi 1 sekund.

`UsageSlice` je fiksna zapisa od 128 bajtova koju radno jezgro predaje sakupljaču. `user_id` je stabilni broj korisnika baze podataka izdani pri autentikaciji; nula označava nepridruženo. `cpu_ns` zadržava nanosekunde CPU niti; agregacija po korisniku vrši se nakon zbrojavanja. Uloga prijavljenog korisnika i dijagnostički brojači u mikrosekundama ne sudjeluju u naplati.

## Primjer korištenja

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // Organizacija 0 rezervirana je za sustavski direktorij; poslovne organizacije moraju imati vrijednost različitu od nule.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Lijevo zatvoreni, desno otvoreni interval [prefix, strinc(prefix)); prefiks od 0xFF može se proširiti do kraja ključnog prostora.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // PostgreSQL numerički tip podržava NaN te pozitivnu i negativnu beskonačnost.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Stupčani mikro-batch pohranjuje stupce fiksne širine i koristi nezavisnu bitmap za bilježenje praznih vrijednosti.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Sučelje

### Identitet i ovlasti

- `OrgId`: organizacijski identifikator tipa `u64`; `SYS` odgovara 0, rezerviran za sustavski direktorij. `check_user` odbija sustavsku organizaciju.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identifikatori objekata u četiri razine prostora imena i kataloga.
- `RoleScope`: opseg upravljanja uloge — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Ova definicija jedinstvena je u cijelom kodu; pruža metode `to_u8` / `from_u8` za kodiranje i dekodiranje metapodataka.
- `StorageEpoch`: generacija pohrane. `advance` služi za implementaciju O(1) odrezivanja i izolaciju isteklih zadataka.
- `PrivFlag`: bitovi ovlasti za `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` i `MAINTAIN`; podržava bitne operacije te kombinaciju `ALL`.

### Slojevanje pohrane

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; vrući put podrazumijevano je `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: politika slojevanja i pisanja za `Copy`; `HOT_ONLY` je podrazumljena vrijednost bez troška; `is_hot_only` i `allows_write` su `const fn`; `Cold` ili `ReadOnly` odbacuju upis.

### Raspon ključeva

- `KeyBound`: tri tipa granica — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: poluotvoreni interval `[begin, end)`; pruža `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` i `fingerprint`.
- `strinc`: neposredni nastavak prefiksa; prazan prefiks ili potpuni `0xFF` prefiks vraća `None`.

### Verzija i prostor ključeva

- `Tso`: 64-bitni monotono rastući orakul vremenskih oznaka koji dodjeljuje TiKV PD (gornjih 46 bitova fizičkih milisekundi + donjih 18 bitova logičkog brojača); pruža `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: validira 24-bitni ID ključnog prostora klastera TiKV API v2 (gornja granica `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` izlaže 4 bajta `[b'x', b2, b1, b0]`; `api_v2_upper_bound` vraća ekskluzivnu gornju granicu, posljednji ključni prostor vraća `[b'y']` u skladu s pravilom TiKV-a da `end_key` ne smije biti prazan.
- `KeyPrefix`: u stacku inline pohranjeni fizički prefiks ključa (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); pruža `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` i `range`.
- `RootScope`: klaster-raspon korijenske izolacije TiKV-a, sadrži `Default` (`"anydb"`), `Named` (konstruirano putem `named`; validira da nije prazno i ne sadrži `'/'`) te `Id(KeyspaceId)`.

### Brojevi i tipovi

- `PgNumeric`: konačni decimalni brojevi te `NaN`, `Infinity`, `-Infinity`; sortiranje prati PostgreSQL; podržava parsiranje, formatiranje i poluzaokruživanje dalje od nule.
- `SqlType`: 19 ugrađenih tipova PostgreSQL-a, bezpredznačni i širi prošireni tipovi (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`) te `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` iz MariaDB-a i Oraclea; `oid` / `from_oid` za dvosmjernu konverziju, prošireni tipovi također nose direktno i obrnuto preslikavanje OID-ova nizova.
- `OidMap`: izvorni OID PostgreSQL-a te fiksni prošireni raspon `EXT_BASE`.

### Model podataka

- `Datum<'a>`: omogućuje dekodiranje bez kopiranja teksta, nizova bajtova i numeričkih vrijednosti; obuhvaća i `Date` (broj dana od Unix epohe), `Time` / `TimeTz` (mikrosekunde), `Interval`, `Vector`, `Oid` i `Jsonb`.
- `OwnedDatum`: posjeduje tekst, nizove bajtova i vektore, a može se ponovno posuditi kao `Datum`.
- PostgreSQL tip `interval` predstavljen s tri komponente — mjesec, dan i mikrosekunde — pri čemu su mjesec i dan vremenske veličine zasnovane na kalendaru, a ne vrijednosti s fiksnim trajanjem.
- Struktura retka koja izravno ugrađuje 16 vrijednosti u `SmallVec`.
- Sadrži međuspremnik stupaca fiksne širine, bitovnu mapu praznih vrijednosti i `SelVec` za odabir aktivnih retaka; `SelVec` podržava odabir svih i bitovne maske.

### Vrijeme čekanja

- Pet kategorija vremenskih ograničenja — instrukcija, transakcija, neaktivnost unutar transakcije, čekanje zaključavanja i neaktivnost sesije. `sqlstate` i `message` odgovaraju SQLSTATE-u i izvornom tekstu poruke iz PostgreSQLa 19; `is_fatal` služi za razlikovanje `ERROR` i `FATAL`.
- Stroga gornja granica primijenjena na razini organizacije, baze podataka ili uloge. `strict_multi_org` daje zadane vrijednosti za izolaciju više organizacija; `0` označava da ta razina nema ograničenja. `validate_child` odbacuje postavke podrazine manje stroge od nadređene; `validate_explicit_set` odbacuje vrijednosti izvan dopuštenog raspona te eksplicitno postavljenu vrijednost `0` kada nadređena razina nije nula (za nasljeđivanje upotrijebite `RESET`); `clamp_to` u runtimeu pooštrava postojeće postavke da bi ih uskladila s gornjom granicom nadređene razine.
- Vrijednost vremenskog ograničenja koju zahtijeva sesija; `0` označava da nije zatraženo i da se nijedna nenulta gornja granica ne može zaobići.
- `resolve` odabire najmanju nenultu vrijednost među četiri razine — zahtjevom sesije, organizacijom, bazom podataka i ulogom; `lock_ttl_cap_ms` određuju samo zadane tri razine i ne postoji globalna gornja granica na razini procesa.
- `resolve_conn_limit`: odabire najmanji valjani gornji broj veza među razinama organizacije, baze podataka i uloge; `0` ili negativna vrijednost označava da ta razina nema ograničenja ili nasljeđuje iznad sebe. Ako nijedna od triju razina nema postavljeno ograničenje, vraća se `0`.
- Sadrži tri skupine krajnjih rokova tipa `Instant` — za instrukcije, transakcije i zaključavanja — te pruža `effective_deadline`, `remaining_ms`, `remaining_dur` i `expired_kind`. Kod podudaranja prioritet ima vremensko ograničenje zaključavanja; vremensko ograničenje transakcije istječe prvo jer ima razinu `FATAL`.

### Pogreške i pomoćne funkcije

- Kategorizirana pogreška. `sqlstate` odgovara PostgreSQL SQLSTATE-u, `is_retryable` označava sukob koji se može ponoviti, a `to_pg_diag` pretvara je u dijagnostičke podatke za mrežni prijenos.
- Preslikava polja `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` iz PostgreSQL v3 `ErrorResponse`; pruža `with_detail`, `with_hint`, `with_position`, `with_object` te konstruktore za uobičajene scenarije pogrešaka.
- `pg_err`: 269 konstanti SQLSTATE i 3.603 predloška poruka o pogreškama koje je `tool/pgErrSync.js` generirao iz PostgreSQLa 19; `lookup_errmsg_sqlstate` pronalazi odgovarajući SQLSTATE podudaranjem doslovnih fragmenata u poruci.
- `Result<T>`: sinonim za rezultat koji uvijek koristi `Error`.
- `crc32`, `now_us`: bilježe kontrolni zbroj te grubo zrnati sat s preciznošću do mikrosekundi.
