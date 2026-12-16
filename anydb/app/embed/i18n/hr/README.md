# anydb

`anydb` je ugrađena knjižnica enginea za anydb: u istom procesu sastavlja "jedno Infra/CDC/GC jezgro + N SQL radnih jezgara", izravno pozivajući katalog, izvršni sustav i TiKV klijent te zaobilazeći kodiranje/dekodiranje PostgreSQL Wire protokola.

Rješava dvije kategorije problema:

- Aplikacije ili testovi trebaju pokretati stvarni SQL stroj s više organizacija u istom procesu bez mrežnog ili protokolnog opterećenja;
- Demon `anydbd` potrebuje ponovno upotrebljivu podlogu za runtime: odabir jezgara, povezivanje, emitiranje nevaljanosti između jezgara, objedinjavanje naplate i uredno gašenje centralizirani su ovdje.

## Brzi početak

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // dodaje 1 Infra jezgro, ukupno 3 jezgra
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ima jednu jedinicu po niti. Pokušaj ponovnog stvaranja vraća `Error::DuplicateInstance`; jedinicu je moguće ponovno stvoriti nakon što se prva izbaci.

## Osnovni tipovi

- `AnyDbInstance`: upravlja Infra jezgrom i `worker_core_cnt` radnih jezgara; odgovorna je za odabir jezgara, redoslijedno emitiranje CDC nevaljanosti, naplatu i kontrolne redove.
- `SessionHandle`: `!Send` ugrađeni SQL rukohvat povezan s trenutačnim reaktorom. Upiti se izvršavaju putem `anydb_parser -> anydb_plan -> anydb_exec`; virtualne tablice sintetizira `anydb_sysview`, a `EXPLAIN` generira `anydb_gen`. Podržava JOIN više tablica, `WHERE`, agregaciju, prozorske funkcije, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplicitne transakcije i proširene parametre protokola.
- `PgOrgAuth`: rješavanje prijave i dopuštanje veza na temelju `OrgPlane`, usmjeravanje redoslijedom TLS SNI-ja, parametra `org`, obrasca `user@org` i zadane organizacije te provođenje ograničenja veza na razinama organizacije/baze podataka/uloge putem `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementira `SqlSessionSpi`, omogućujući `pg/server` da ga izravno upravlja putem PG Wire veza.
- `EmbedReplBackend`: implementira `ReplBackend` iz `pg/repl`; utori i vodene oznake snimaka koriste optimistične Percolator transakcije za atomsku provjeru i pohranu, pri čemu se tok promjena preuzima iz CDC-ja istog prostora ključeva.
- `UsageFlushMsg`: `Copy` isječak naplate koji se šalje s radnih jezgri na Infra jezgro putem `hio::chan`.

## Vratila značajki

Značajka `pg` omogućuje puni SQL lanac izvršavanja, Tier-2, pretragu punog teksta i funkcionalnosti particioniranja, povlačeći ovisnosti poput `sql/*`, `anydb_fts` i `anydb_partition`; `mariadb`, `oracle` i `valkey` trenutačno samo registriraju svoje `EngineModuleSpi` deskriptore bez uključivanja SQL stacka.

Kada je potreban samo ne-PostgreSQL engine, koristi se `--no-default-features --features valkey` (ili `mariadb`, `oracle`): ugrađeni sloj tada izlaže samo konfiguraciju, deskriptore modula, metrike izvođenja i segmente naplaćivanja, dok se SQL tipovi poput `AnyDbInstance` i `EmbedSqlSession` isključuju iz kompilacije.

## Postavke

`AnyDbConfig` pokriva keyspace, odabir jezgre, work_mem, TiKV 9 podešavanje, gRPC kompresiju, AutoID predmem, TLS, pražnjenje naplaćivanja i zasnice za hladni sloj. Kada je `pd_endpoint_li` prazno, koristi se deterministički mock klaster unutar procesa; kada nije prazno, spaja se na PD, riješava ili stvara keyspace, otkriva storeove i uspostavlja stvarni TiKV klijent.

`tls_mode_explicit` bilježi je li način rada eksplicitno odredio operator: samo pretpostavljeni način rada se nadgrađuje u `allow` kada su certifikati dostupni, dok eksplicitni `disabled` ostaje nepromijenjen. `auto_create_keyspace` upravlja stvara li se keyspace kada nedostaje.

Ključna ograničenja:

- `default_org_timeout` je samo predložak za trenutak stvaranja `CREATE ORG`; zadana vrijednost `0` znači bez ograničenja. Ne postoji globalni gornji limit za timeout u trenutku izvođenja.
- Session timeout određuje se uzimanjem nenultog minimuma na razini organizacije, baze podataka, uloge i sesije; `SET ... = 0` ili prevelika vrijednost ne mogu nadjačati nenulti gornji limit s više razine.
- Zadane vrijednosti za `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` zadano je `None`.

## Semantika izvršavanja izjava

- Instanca `SimpleQuery` može sadržavati više upita: `execute_simple` izvršava ih jedan po jedan na granicama koje određuje parser, vraća izlaz svakog upita i zaustavlja se kod prvog neuspjeha. Neuspjeh unutar eksplicitne transakcije vraća trenutnu transakciju i prelazi u stanje `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` održavaju dubinu točaka spremanja unutar trenutne transakcije; njihova upotreba izvan transakcije vraća `25P01`. `BEGIN ISOLATION LEVEL ...` pokreće transakciju na traženoj razini izolacije; write-skew u serializabilnim transakcijama odbija se u trenutku commita provjerom predikata i vraća `40001`.
- Čekajući Portal materializira i predmemorijalizira sve retke pri prvom pozivu `Execute`; sljedeći pozivi `Execute` samo izdvajaju po pomaku i ne ponavljaju DML. Istjecanje rokova provjerava se prije vezivanja.
- CTE-ovi koji modificiraju podatke prvo izvršavaju `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializiraju vraćene retke u `VALUES` relaciju, a zatim izvršavaju glavni upit; modificirajući CTE-ovi bez `RETURNING` nisu podržani. U implicitnim transakcijama cijeli se upit potvrđuje unutar iste transakcije.
- SQL kurzori materializiraju se unutar transakcije putem `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` podržavaju `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` i `BACKWARD`. `CLOSE` zatvara jedan kurzor ili sve kurzore. Kurzori koji nisu zadržani zatvaraju se pri commitu ili rollbacku. `WITH HOLD` vraća `0A000`.
- Vremenske oznake upita, poput `now()` i `current_timestamp`, ostaju konzistentne kroz sve retke i izraze unutar istog upita.
- DML bez `RETURNING` i dalje generira `INSERT 0 N`, `UPDATE N` i `DELETE N` na temelju stvarnog broja zahvaćenih redaka.
- `ON CONFLICT DO UPDATE` nadopisuje samo stupce `SET` iz konfliktnog retka. U izrazima mogu sudjelovati i stupci iz `EXCLUDED` i iz ciljne tablice. Kada je `anydb.on_conflict_defer_autoid` omogućen, sukobi primarnog ključa i jedinstvenog indeksa otkrivaju se prije dodjele AutoID-a. Neuspjeh pisanja vraća posljednju dodjelu AutoID-a. Drugo pogađanje iste mete sukoba unutar iste naredbe vraća `21000`. `DO UPDATE`, `DO SELECT` i `MERGE` svaki nose vlastitu izvornu poruku pogreške sustava PostgreSQL.

## Mogućnosti razine 2

`SessionHandle` obrađuje skup proširenih upita prije planera:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` te `SELECT func()` bez parametara kompiliraju se i izvršavaju pomoću `anydb_plpgsql`. Trenutni domaćin izvršava samo kontrolni tijek, dodjele, `RAISE` i izraze. SQL ugrađen u tijelo funkcije vraća `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registrira deskriptore za `anydb_trigger`. Prije i nakon `INSERT`/`UPDATE`/`DELETE`, `BEFORE`/`AFTER` okidači na razini izjave aktiviraju se jednom po događaju. Jednostavni i prošireni protokoli upita dijele isti put okidača. Okidači na razini retka i prijelazne tablice i dalje zahtijevaju cjevovod retaka izvršitelja.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` stvara direktorij `anydb_partition`. `partition_for(table, key)` vraća odgovarajuću fizičku particiju.
- `to_tsvector(...) @@ to_tsquery(...)` izravno evaluira `anydb_fts`. Parametri se razdvajaju na zarezima na najvišoj razini. Zarezi unutar niza znakova ne razdvajaju se. `LISTEN`/`UNLISTEN`/`NOTIFY` usmjeravaju se putem tablice praćenja sesije mehanizma. `take_notification_li()` preuzima i isporučuje obavijesti. `NOTIFY` se isporučuje samo pri potvrđivanju transakcije. Očekivane stavke odbacuju se pri povlačenju ili neuspjehu izjave. `rls_visible(table, cmd, ...)` određuje vidljivost retka koristeći `RlsPolicy`/`RlsPlan`.

## Topologija i gašenje

`new()` odabire jezgru putem `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Ako `pin_cpu_li` nije prazan, koristi se `Placement::PinList`. Ako je vezanje na CPU odbijeno u ograničenom kontejneru, odabrana jezgra se zadržava i bilježi se jedno izričito upozorenje.

`run_topology()` koristi `hio::run_each` za pokretanje stvarnih `N + 1` vezanih niti. Svaka nit interno poziva `pin_verify`. Infra jezgra prikuplja `CoreState` od svih radnih jezgri, dodjeljuje primne krajnje točke razdvojene iz `ChangeWatcher`a odgovarajućim radnim jezgrama, dovršava obračunske segmente i pomiče sigurne točke GC-a na stvarnom klasteru. Svaka radna jezgra izgrađuje vlastiti mehanizam i izvršava radnu petlju koju osigurava pozivatelj.

Infra jezgra isključivo upravlja CDC cjevovodom uređenog kataloga, koordinacijom GC-ja i završnom obradom naplate. Radne jezgre ne dijele upisivljivo poslovno stanje. `CdcPipeline` projicira potvrđene promjene u kompaktne unose `InvalidationKey`. `ChangeWatcher` ih u redoslijedu potvrđivanja isporučuje rukovateljima poništavanja kataloga, organizacije, AutoID-ja i particija svake radne jezgre. Kada je prstenasti red radne jezgre pun, ažuriranja se spajaju u jednu potpunu nevaženost i isporučuju nakon oporavka, bez tišeg gubitka. Ugrađeni jednonitni sklop i `run_topology` dijele iste krajnje točke `ChangeWatcher`-a.

Slot singletona predstavlja atomsku zastavicu na razini procesa. Druga instanca u istom procesu vraća `Error::DuplicateInstance`. Zastavica se oslobađa nakon oslobađanja prve instance. `shutdown()` prestaje prihvaćanje posla i oslobađa zastavicu. Ne stvaraju se preostali rukohvati.
