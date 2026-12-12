# anydb

`anydb` je ugrađena pogonska crate za anydb: u okviru jednog procesa sastavlja „jedno Infra/CDC/GC jezgro + N SQL radnih jezgara” te izravno poziva katalog, izvršavač i TiKV klijent, preskačući kodiranje i dekodiranje protokola PostgreSQL Wire.

Rješava dvije vrste problema:

- aplikacija ili testiranje zahtijevaju pokretanje pravog višestambenog SQL motora u istom procesu, bez dodatnog mrežnog i protokolnog opterećenja;
- prateći proces `anydbd` treba ponovno upotrebljivu izvršnu osnovu: odabir jezgara, njihovo vezivanje, razglas neispravnosti između jezgara, zbrajanje naplate i uredno gašenje centralizirani su upravo ondje.

## Brzi početak

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // dodaj još jedno Infra jezgro, ukupno 3 jezgra
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ima samo jedan utor za instancu u trenutačnom toku. Ponovno stvaranje vraća `Error::DuplicateInstance`, a nakon uništenja prve instance može se stvoriti nova.

## Ključne vrste

- `AnyDbInstance`: posjeduje Infra jezgro i `worker_core_cnt` radnih jezgara; zadužena je za odabir jezgara, uređeno razglas CDC neispravnosti, naplatu i kontrolne redove.
- `SessionHandle`: `!Send` SQL ručka za ugrađenu uporabu, vezana uz trenutačni reactor. Upiti se izvršavaju putem `anydb_parser -> anydb_plan -> anydb_exec`, virtualne tablice sintetizira `anydb_sysview`, a `EXPLAIN` renderira `anydb_gen`; podržani su JOIN više tablica, `WHERE`, agregacije, prozorske funkcije, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplicitne transakcije i parametri proširenih protokola.
- `PgTenantAuth`: analiza prijave i odobravanje veza temeljeni na `TenantPlane`, s rutiranjem redoslijedom TLS SNI, parametra `tenant`, `user@tenant` i zadane tenante, te provođenjem gornje granice broja veza na razinama tenante, baze i uloge putem `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementira `SqlSessionSpi` kako bi `pg/server` mogao izravno upravljati vezom PG Wire.
- `EmbedReplBackend`: implementira `ReplBackend` iz `pg/repl`; utori i vodostaj snimaka atomski se ažuriraju optimističnim Percolator transakcijama putem compare-and-put, a tok promjena potječe iz CDC-a istog keyspacea.
- `UsageFlushMsg`: komad podataka za naplatu `Copy`-a koji se putem `hio::chan` šalje s radnog jezgra na Infra jezgro.

## Kontrola značajki

Značajka `pg` uključuje cjelovit lanac izvršavanja SQL-a, Tier-2, pretraživanje teksta i mogućnosti particioniranja te povlači ovisnosti poput `sql/*`, `anydb_fts` i `anydb_partition`; `mariadb`, `oracle` i `valkey` trenutačno registriraju samo vlastite deskriptore `EngineModuleSpi` i ne uvode SQL hrpu.

Ako su potrebni samo motori koji nisu PostgreSQL, može se upotrijebiti `--no-default-features --features valkey` (ili `mariadb` odnosno `oracle`): ugrađeni sloj tada izlaže samo konfiguraciju, deskriptore modula, metrike rada i komade podataka za naplatu, dok se SQL vrste poput `AnyDbInstance` i `EmbedSqlSession` ne uključuju u kompilaciju.

## Konfiguracija

`AnyDbConfig` nadopisuje keyspace, odabir jezgara, work_mem, prilagodbe TiKV 9, gRPC kompresiju, predmemoriranje AutoID-a, TLS, ispis podataka za naplatu i oznake hladnog sloja. Ako je `pd_endpoint_li` prazan, upotrebljava se deterministički mock klastera unutar procesa; ako nije prazan, povezuje se s PD-om, analizira ili stvara keyspace, pronalazi storeove i uspostavlja stvarnog TiKV klijenta.

`tls_mode_explicit` bilježi je li način rada eksplicitno zadao operater: samo se izvedeni način rada, uz ispravne certifikate, podiže na `allow`, dok se eksplicitno zadani `disabled` ne mijenja. `auto_create_keyspace` određuje treba li keyspace stvoriti ako ne postoji.

Ključna ograničenja:

- `default_tenant_timeout` predstavlja samo predložak za razdoblje izrade `CREATE TENANT`; zadana vrijednost `0` znači da nema ograničenja, a tijekom rada ne postoji nikakva globalna stroga gornja granica vremenskog ograničenja.
- Vremensko ograničenje sesije uzima najmanju nenultu vrijednost među četirima razinama — tenantom, bazom, ulogom i sesijom; ni `SET ... = 0` ni goleme vrijednosti ne mogu prijeći nenultu gornju granicu višeg sloja.
- Zadane vrijednosti za `autoid` su `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` i `max_step_i32 = 4096`.
- `cold_store` zadano je `None`.

## Semantika izvršavanja upita

- Jedan `SimpleQuery` može sadržavati više upita: `execute_simple` izvršava ih jedan po jedan prema granicama upita koje je odredio parser, vraća izlaz svakog upita i zaustavlja se pri prvoj pogrešci. Pogreška unutar eksplicitne transakcije povlači rollback trenutačne transakcije i prelazi u stanje `Failed`. `SAVEPOINT`, `RELEASE SAVEPOINT` i `ROLLBACK TO SAVEPOINT` održavaju dubinu točaka spremanja unutar trenutačne transakcije, dok se izvan transakcije vraća `25P01`; `BEGIN ISOLATION LEVEL ...` pokreće transakciju s traženom razinom izolacije, a iskrivljenost pisanja serializiranih transakcija odbija se pri commitu provjerom predikata i vraća `40001`.
- Obješen Portal pri prvom `Execute` materijalizira sve retke i sprema ih u predmemoriju; naknadni `Execute` samo izdvaja presjeke prema pomaku i ne ponavlja DML. Vremensko ograničenje provjerava se prije vezivanja.
- CTE koji mijenjaju podatke najprije izvršavaju `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materijaliziraju vraćene retke kao relaciju `VALUES` i zatim izvršavaju glavni upit; CTE koji mijenjaju podatke bez `RETURNING` nisu podržani. U implicitnoj transakciji cijeli se upit commita unutar iste transakcije.
- SQL kursori se materijaliziraju unutar transakcije pomoću `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` podržava `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` i `BACKWARD`; `CLOSE` zatvara pojedinačni ili sve kursori; pri commitu ili rollbacku zatvaraju se kursori koji nisu u vlasništvu transakcije, a `WITH HOLD` vraća `0A000`.
- Vrijeme izraza poput `now()` i `current_timestamp` ostaje konzistentno među svim retkima i izrazima unutar iste instrukcije.
- DML koji ne sadrži `RETURNING` i dalje generira `INSERT 0 N`, `UPDATE N` i `DELETE N` prema stvarnom broju zahvaćenih redaka.
- `ON CONFLICT DO UPDATE` polazi od konfliktnog retka i nadopisuje samo stupce navedene u `SET`; `EXCLUDED` i stupci ciljne tablice mogu se istodobno koristiti u izrazima. Kada je omogućena `anydb.on_conflict_defer_autoid`, najprije se provjeravaju sukobi primarnog ključa i jedinstvenih indeksa, a zatim se dodjeljuje AutoID; neuspjeh upisa vraća posljednju dodjelu. Drugi pogodak istog cilja sukoba unutar iste naredbe vraća `21000`, dok `DO UPDATE`, `DO SELECT` i `MERGE` nose vlastite izvorne poruke PostgreSQLa.

## Sposobnosti razine Tier-2

`SessionHandle` prije planera obrađuje skup proširenih instrukcija:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` i `SELECT func()` bez parametara kompiliraju se i izvršavaju pomoću `anydb_plpgsql`. Trenutačni host izvršava samo kontrolne strukture, dodjele vrijednosti, `RAISE` i izraze; SQL ugrađen u tijelo funkcije vraća `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` registrira deskriptore `anydb_trigger`; prije i nakon `INSERT`/`UPDATE`/`DELETE` jednom se po događaju pokreću instrukcijski `BEFORE`/`AFTER` okidači. Jednostavni i prošireni upiti slijede isti put okidača, dok okidači na razini retka i prijelazne tablice i dalje zahtijevaju cjevovod izvršavanja na razini retka.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` stvara direktorij `anydb_partition`, a `partition_for(table, key)` vraća pogođenu fizičku particiju.
- `to_tsvector(...) @@ to_tsquery(...)` izravno evaluira `anydb_fts`; argumenti se dijele po zarezima na najvišoj razini, dok zarezima unutar niza ne razdvajaju se. `LISTEN`/`UNLISTEN`/`NOTIFY` distribuiraju se putem tablice praćenja sesija unutar mehanizma, a `take_notification_li()` preuzima i dostavlja ih. `NOTIFY` se dostavlja samo pri commitu transakcije; pri rollbacku ili neuspjehu instrukcije privremeni se stavci odbacuju. `rls_visible(table, cmd, ...)` pomoću `RlsPolicy`/`RlsPlan` određuje vidljivost retaka.

## Topologija i gašenje

`new()` bira jezgru putem `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; ako je `pin_cpu_li` različit od nule, koristi se `Placement::PinList`. Ako ograničeni kontejner odbija vezu na CPU, odabrana se jezgra zadržava i bilježi se jedno izričito upozorenje.

`run_topology()` pokreće stvarnih `N + 1` vezanih niti pomoću `hio::run_each`: svaka nit unutar sebe poziva `pin_verify`, jezgra Infra prikuplja `CoreState` svih radnih jezgri, primateljske krajnje točke izdvojene iz `ChangeWatcher` dodjeljuje odgovarajućim radnim jezgrama, finalizira rezanje naplate te na stvarnom klasteru napreduje do sigurnih točaka GC-a. Svaka radna jezgra zasebno uspostavlja mehanizam i pokreće radnu petlju koju pruža pozivatelj.

Jezgra Infra ekskluzivno upravlja uređenim CDC cjevovodom kataloga, koordinacijom GC-a i finalizacijom naplate; radne jezgre međusobno ne dijele upisivljivo poslovno stanje. `CdcPipeline` već odobrene promjene projicira u kompaktne `InvalidationKey`, a `ChangeWatcher` ih redoslijedom odobrenja dostavlja procesorima nevaljanosti kataloga, najamnika, AutoID-a i particija na svakoj radnoj jezgri. Kada se kružni red radne jezgre napuni, događaji se spajaju u jednu cjelokupnu nevaljanost, a nakon obnove dostavljaju se ponovno, bez nečujnog odbacivanja paketa. Ugrađena jednostručna konfiguracija i `run_topology` koriste isti skup krajnjih točaka `ChangeWatcher`.

Slot jedinice predstavlja atomsku oznaku na razini procesa: drugi primjerak unutar istog procesa vraća `Error::DuplicateInstance`, a nakon uništenja prvog primjerka oznaka se oslobađa. `shutdown()` zaustavlja primanje poslova i oslobađa tu oznaku; ne ostavlja preostale rukohvate.
