# anydb

`anydb` je ugrađena pogonska crate za anydb: u okviru procesa sastavlja „jedno Infra/CDC/GC jezgro + N SQL radnih jezgara“, izravno poziva direktorij, izvršavač i TiKV klijent te zaobilazi kodiranje/dekodiranje PostgreSQL Wire protokola.

Rješava dvije kategorije problema:

- Primjena ili testiranje zahtijeva pokretanje stvarnog višestambenog SQL motora u istom procesu, bez troškova mreže ili protokola;
- Daemon `anydbd` zahtijeva ponovno upotrebljivu temeljnu platformu za radno vrijeme: odabir jezgara, vezanje, širenje nevaženja među jezgrama, agregacija naplate i uredno gašenje – sve je centralizirano upravo ovdje.

## Brzi početak

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // dodaje 1 Infra jezgro, ukupno 3 jezgre
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ima samo jedno utor za instancu po vlaknu. Ponovno stvaranje vraća `Error::DuplicateInstance`; instancu je moguće stvoriti ponovno tek nakon oslobađanja prve.

## Osnovni tipovi

- `AnyDbInstance`: posjeduje Infra jezgro i `worker_core_cnt` radnih jezgara; zadužena je za odabir jezgara, uređeno širenje CDC nevaženja, naplatu i upravljanje redovima.
- `SessionHandle`: `!Send` ugrađeni SQL rukohvat vezan uz trenutačni Reactor. Upiti se izvršavaju putem `anydb_parser -> anydb_plan -> anydb_exec`; virtualne tablice sintetizira `anydb_sysview`, a `EXPLAIN` renderira `anydb_gen`. Podržani su JOIN više tablica, `WHERE`, agregacije, prozorske funkcije, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplicitne transakcije i parametri proširenog protokola.
- `PgOrgAuth`: analiza prijave i odobravanje veza temeljena na `OrgPlane`, s rutiranjem redoslijedom TLS SNI, parametra `org`, `user@org` i zadane stambene jedinice, te strogo provođenje ograničenja veza na razini stambene jedinice/baze podataka/uloge putem `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementira `SqlSessionSpi`, omogućujući da `pg/server` izravno pokreće pogon putem PG Wire veze.
- `EmbedReplBackend`: implementira `ReplBackend` iz `pg/repl`; utori i vodostaj snimaka koriste optimistične Percolator transakcije za atomsku usporedbu i zamjenu (CAS), a tok promjena potječe iz CDC-a istog prostora ključeva.
- `UsageFlushMsg`: komad naplate za `Copy` koji radna jezgra šalju Infra jezgru putem `hio::chan`.

## Prekidači značajki

Značajka `pg` omogućuje cjelovit lanac izvršavanja SQL-a, Tier-2, pretraživanje punog teksta i particioniranje te uvodi ovisnosti poput `sql/*`, `anydb_fts` i `anydb_partition`; `mariadb`, `oracle` i `valkey` trenutačno registriraju isključivo vlastite deskriptore `EngineModuleSpi` i ne uvode SQL hrpu.

Ako su potrebni samo motori koji nisu PostgreSQL, upotrijebite `--no-default-features --features valkey` (ili `mariadb`, `oracle`): tada ugrađeni sloj izlaže samo konfiguracije, deskriptore modula, radne metrike i komade naplate, dok se SQL tipovi poput `AnyDbInstance` i `EmbedSqlSession` ne uključuju u kompilaciju.

## Postavke

`AnyDbConfig` obuhvaća prostor ključeva, odabir jezgara, radnu memoriju, prilagodbe za TiKV 9, gRPC kompresiju, predmemorije AutoID-a, TLS, ispis naplate i držače mjesta za hladnu pohranu. Ako je `pd_endpoint_li` prazan, upotrijebit će se deterministički simulirani klaster u procesu; ako nije prazan, povezat će se s PD-om, analizirati ili stvoriti prostor ključeva, pronaći čvorove pohrane i uspostaviti stvarni TiKV klijent.

`tls_mode_explicit` bilježi je li taj način eksplicitno zadao operater: kada su certifikati dostupni, samo se izvedeni način podiže na `allow`, dok se eksplicitno zadani `disabled` ostaje nepromijenjen. `auto_create_keyspace` određuje hoće li se prostor ključeva automatski stvoriti ako nedostaje.

Ograničenja ključeva:

- `default_org_timeout` služi isključivo kao predložak pri stvaranju putem `CREATE ORG`; zadana vrijednost `0` znači da nema ograničenja. U radnom vremenu ne postoji globalni strogi gornji prag za prekid po vremenu.
- Vrijeme čekanja sesije određuje najmanja nenulta vrijednost među razinama organizacije, baze podataka, uloge i sesije; `SET ... = 0` ili previsoka vrijednost ne mogu nadjačati nenulta ograničenja viših razina.
- Zadane vrijednosti `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` zadano je `None`.

## Semantika izvršavanja izjava

- `SimpleQuery` može sadržavati više upita: `execute_simple` izvršava ih jedan po jedan prema granicama koje odredi parser, vraća izlaz svakog upita i zaustavlja se pri prvom neuspjehu. Neuspjeh unutar eksplicitne transakcije vraća je i prelazi u stanje `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` održavaju dubinu točaka očuvanja unutar trenutačne transakcije; njihova uporaba izvan transakcije vraća `25P01`. `BEGIN ISOLATION LEVEL ...` pokreće transakciju s traženom razinom izolacije; odstupanja pri pisanju u serializiranim transakcijama odbijaju se pri potvrđivanju provjerom predikata, a vraća se `40001`.
- Portal u očekivanju materijalizira i predmemorira sve retke pri prvom `Execute`; sljedeći pozivi `Execute` samo odsijecaju rezultat prema pomaku i ne ponavljaju DML. Prekid po vremenu provjerava se prije vezivanja.
- CTE koji mijenjaju podatke najprije izvršavaju `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materijaliziraju vraćene retke kao relaciju `VALUES`, a zatim izvršavaju glavni upit; modificirajući CTE bez `RETURNING` nisu podržani. U implicitnoj transakciji cijeli se upit potvrđuje u okviru iste transakcije.
- SQL kursori materijaliziraju se unutar transakcije putem `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` podržava `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` i `BACKWARD`. `CLOSE` zatvara pojedinačni kursor ili sve kursori. Kursori bez zadržavanja zatvaraju se pri potvrđivanju ili poništavanju. `WITH HOLD` vraća `0A000`.
- Vremenski žigovi instrukcija (poput `now()` i `current_timestamp`) ostaju konzistentni među svim retcima i izrazima unutar iste instrukcije.
- DML koji ne sadrži `RETURNING` i dalje generira `INSERT 0 N`, `UPDATE N` i `DELETE N` prema stvarnom broju zahvaćenih redaka.
- `ON CONFLICT DO UPDATE` prekriva stupce u klauzuli `SET` samo vrijednostima iz konfliktnog retka. U izračun izraza mogu sudjelovati i stupci iz `EXCLUDED` i iz ciljne tablice. Kada je omogućeno `anydb.on_conflict_defer_autoid`, najprije se provjeravaju sukobi primarnog ključa i jedinstvenih indeksa, a zatim se dodjeljuje AutoID. Neuspjeh upisa poništava posljednju dodjelu AutoID-a. Drugi pogodak istog cilja sukoba unutar iste naredbe vraća `21000`. `DO UPDATE`, `DO SELECT` i `MERGE` nose izvorne poruke o pogreškama sustava PostgreSQL.

## Sekundarne sposobnosti

`SessionHandle` obradi skup proširenih instrukcija prije planera:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` te `SELECT func()` bez parametara kompilira i izvršava `anydb_plpgsql`. Trenutačni domaćin izvršava samo kontrolu toka, dodjele vrijednosti, `RAISE` i izraze. SQL ugrađen u tijelo funkcije vraća `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registrira deskriptore za `anydb_trigger`. Prije i nakon `INSERT`/`UPDATE`/`DELETE`, triggeri na razini instrukcije `BEFORE`/`AFTER` aktiviraju se jednom po događaju. Protokol jednostavnog upita i protokol proširenog upita dijele isti put triggera. Triggeri na razini retka i triggeri s prijelaznim tablicama i dalje zahtijevaju podršku izvršitelja za cjevovod retaka.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` stvara direktorij `anydb_partition`. `partition_for(table, key)` vraća odgovarajuću fizičku particiju.
- `to_tsvector(...) @@ to_tsquery(...)` izravno evaluira `anydb_fts`. Parametri se razdvajaju zarezima na najvišoj razini, a zarezima unutar nizova znakova se ne razdvajaju. `LISTEN`/`UNLISTEN`/`NOTIFY` distribuiraju se putem tablice za praćenje sesija mehanizma. `take_notification_li()` preuzima i isporučuje obavijesti. `NOTIFY` se isporučuje samo pri potvrđivanju transakcije. Očekujući stavke odbacuju se pri poništavanju transakcije ili neuspjehu instrukcije. `rls_visible(table, cmd, ...)` pomoću `RlsPolicy`/`RlsPlan` određuje vidljivost retaka.

## Topologija i gašenje

`new()` bira jezgru putem `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Ako je `pin_cpu_li` različit od nule, koristi se `Placement::PinList`. Ako je vežbanje CPU-a odbijeno u ograničenom kontejneru, odabrana jezgra zadržava se i bilježi jasna upozoravajuća poruka.

`run_topology()` pokreće stvarnih `N + 1` vezanih niti putem `hio::run_each`. Svaka nit iznutra poziva `pin_verify`. Infra-jezgra prikuplja `CoreState` od svih radnih jezgri, dodjeljuje krajnje točke primanja izdvojene iz `ChangeWatcher` odgovarajućim radnim jezgrama, dovršava rezanje naplate i pomiče sigurne točke GC-a na stvarnom klasteru. Svaka radna jezgra izgrađuje vlastiti mehanizam i pokreće radnu petlju koju pruža pozivatelj.

Infra-jezgra ekskluzivno upravlja uređenim direktorijem CDC cjevovoda, koordinacijom GC-a i obračunom. Radne jezgre međusobno ne dijele upisivljivo poslovno stanje. `CdcPipeline` projicira potvrđene promjene u kompaktne stavke `InvalidationKey`. `ChangeWatcher` raspoređuje stavke radnim jezgrama prema redoslijedu potvrđivanja, ciljevima direktorija, organizacijama, AutoID-u i procesorima nevaljanosti particija. Kada se kružni red neke radne jezgre napuni, ažuriranja se spajaju u jednu obavijest o potpunoj nevaljanosti i isporučuju nakon obnavljanja, bez tihe gubitke. Ugrađena jednonitna implementacija u asembleru dijeli iste krajnje točke `ChangeWatcher` s `run_topology`.

Slot jedinice je atomski zastavac na razini procesa. Pokušaj stvaranja drugog primjerka u istom procesu vraća `Error::DuplicateInstance`. Nakon oslobađanja prvog primjerka, zastavac se također poništava. `shutdown()` zaustavlja primanje zadataka i oslobađa taj zastavac, ne ostavljajući nikakve preostale ručke.
