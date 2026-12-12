# anydb

`anydb` je crate sa ugrađenim pokretanjem za anydb: u okviru procesa sastavlja „jedno Infra/CDC/GC jezgro + N SQL radnih jezgari", direktno poziva katalog, izvršni sistem i TiKV klijent, preskačući kodiranje/dekodiranje PostgreSQL Wire protokola.

Rešava dve klase problema:

- aplikacijama ili testovima je potrebno da u istom procesu pokrenu stvarni višekorisnički SQL pokretač, bez uvođenja mrežnih i protokolnih troškova;
- pozadinski proces `anydbd` zahteva jednu ponovo upotrebljivu osnovu za vreme rada: izbor jezgri, vezivanje, obaveštavanje o nevaženju između jezgri, agregacija troškova i elegantno gašenje sve je koncentrisano ovde.

## Brzi početak

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // doda još 1 Infra jezgro, ukupno 3 jezgra
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ima samo jedan slot za instancu u trenutnom thread-u. Ponovno kreiranje vraća `Error::DuplicateInstance`, a nakon destrukcije prve instance moguće je ponovo kreirati.

## Osnovni tipovi

- `AnyDbInstance`: poseduje Infra jezgro i `worker_core_cnt` radnih jezgri; zadužen je za izbor jezgri, uređeno obaveštavanje o nevaženju CDC-a, obračun troškova i kontrolne redove.
- `SessionHandle`: ugrađena SQL ručica koja ne ispunjava `Send`, vezana je za trenutni reactor. Izjave se izvršavaju putem `anydb_parser -> anydb_plan -> anydb_exec`, virtualne tabele sintaktiše `anydb_sysview`, a `EXPLAIN` rendira `anydb_gen`; podržava JOIN više tabela, `WHERE`, agregacije, prozorske funkcije, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplicitne transakcije i proširene protokolne parametre.
- `PgTenantAuth`: analiza prijave i odobravanje pristupa na osnovu `TenantPlane`, rutiranje redom prema TLS SNI, parametru `tenant`, `user@tenant` i podrazumevanom zakupcu, uz izvršavanje ograničenja broja veza na tri nivoa (zakupac/baza podataka/uloga) kroz `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementira `SqlSessionSpi`, omogućavajući `pg/server` da ga direktno pokreće na PG Wire vezi.
- `EmbedReplBackend`: implementira `ReplBackend` iz `pg/repl`; slot i nivo snimka stanja atomski se ažuriraju optimističkom Percolator transakcijom putem compare-and-put, a tok promena potiče iz CDC-a istog keyspace-a.
- `UsageFlushMsg`: sečak troškova `Copy`-a koji se putem `hio::chan` šalje sa radnog jezgra na Infra jezgro.

## Kontrola karakteristika

`pg` karakteristika omogućava potpun lanac izvršavanja SQL-a, Tier-2, pretragu punog teksta i mogućnost particionisanja, a povlači zavisnosti poput `sql/*`, `anydb_fts`, `anydb_partition`; `mariadb`, `oracle` i `valkey` trenutno registruju samo svoje deskriptore `EngineModuleSpi`, bez uvođenja SQL steka.

Ako je potreban samo ne-PostgreSQL pokretač, može se koristiti `--no-default-features --features valkey` (ili `mariadb`, `oracle`): ugrađeni sloj tada izlaže samo konfiguraciju, deskriptore modula, metrike u vreme rada i sečke troškova; SQL tipovi poput `AnyDbInstance` i `EmbedSqlSession` ne učestvuju u kompilaciji.

## Konfiguracija

`AnyDbConfig` pokriva keyspace, izbor jezgri, work_mem, podešavanja TiKV 9, gRPC kompresiju, keš AutoID-a, TLS, ispiraње troškova i rezervisano mesto za hladni sloj. Ako je `pd_endpoint_li` prazno, koristi se deterministički mock klaster u okviru procesa; ako nije prazno, povezuje se sa PD-om, analizira ili kreira keyspace, otkriva store-ove i uspostavlja stvarni TiKV klijent.

`tls_mode_explicit` beleži da li je režim eksplicitno dao operater: samo izvedeni režim biće podignut na `allow` kada su certifikati potpuni, eksplicitno zadati `disabled` ostaje nepromenjen. `auto_create_keyspace` kontroliše da li se keyspace kreira ako ne postoji.

Ključna ograničenja:

- `default_tenant_timeout` služi samo kao šablon za period kreiranja pri `CREATE TENANT`; podrazumevana vrednost `0` znači bez ograničenja, a tokom rada ne postoji nijedan globalni tvrd vremenski limit.
- Vremensko ograničenje sesije uzima najmanju nenultu vrednost od četiri nivoa: zakupac, baza podataka, uloga, sesija; ni `SET ... = 0` ni prevelika vrednost ne mogu preći nenulto ograničenje višeg nivoa.
- `autoid` podrazumevano ima `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` podrazumevano je `None`.

## Semantika izvršavanja izjava

- Jedna `SimpleQuery` može sadržati više izjava: `execute_simple` ih izvršava jednu po jednu prema granicama koje je odredio parser, vraća izlaz svake izjave i zaustavlja se na prvom neuspehu. Neuspeh u okviru eksplicitne transakcije poništava trenutnu transakciju i prelazi u stanje `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` održava dubinu tačka čuvanja unutar trenutne transakcije; korišćenje van transakcije vraća `25P01`; `BEGIN ISOLATION LEVEL ...` pokreće transakciju sa zahtevanim nivoom izolacije, a pisanje sa asimetrijom u serializovanoj transakciji odbija se proverom predikata pri potvrdi i vraća `40001`.
- Odrežani Portal materijalizuje sve retke i kešira ih pri prvom `Execute`; naknadni `Execute` samo seče po pomeraju i ne ponovo izvršava DML. Vremensko ograničenje proverava se pre vezivanja.
- CTE koji menja podatke prvo izvršava `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materijalizuje vraćene retke kao `VALUES` odnos, pa tek onda izvršava glavnu izjavu; CTE za izmene bez `RETURNING` nije podržan. Pod implicitnom transakcijom cela izjava se potvrđuje u istoj transakciji.
- SQL курсор се материјализује у оквиру трансакције преко `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` подржавају `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` и `BACKWARD`; `CLOSE` затвара појединачни или све курсоре; при потврђивању или повлачењу затварају се недржани курсори, а `WITH HOLD` враћа `0A000`.
- Време инструкције попут `now()` и `current_timestamp` остаје конзистентно за све редове и изразе у истој инструкцији.
- DML без `RETURNING`-а и даље генерише `INSERT 0 N`, `UPDATE N`, `DELETE N` у складу са стварним бројем погођених редова.
- `ON CONFLICT DO UPDATE` полази од реда колиззије и преписује само колоне из `SET`; `EXCLUDED` и колоне циљне табеле могу истовремено учествовати у изразу; када је омогућено `anydb.on_conflict_defer_autoid`, најпре се откривају колиззије главних кључева и јединствених индекса, затим се додељује AutoID, а при неуспеху уписа последња додела се повлачи. Други погодак исте колиззије у оквиру исте команде враћа `21000`; `DO UPDATE`, `DO SELECT` и `MERGE` сваки носе оригиналне PostgreSQL поруке.

## Способности нивоа 2

`SessionHandle` обрађује скуп проширених инструкција пре планера:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` и `SELECT func()` без параметара компајлира и извршава `anydb_plpgsql`. Тренутни хост извршава само контролу тока, доделу, `RAISE` и изразе; SQL уграђен у тело функције враћа `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` региструје дескрипторе за `anydb_trigger`; пре и после `INSERT`/`UPDATE`/`DELETE` по догађају једном покреће инструкцијски `BEFORE`/`AFTER` тригер; једноставни и проширени упити користе исти пут покретања тригера, док тригери на нивоу реда и транзиционе табеле и даље захтевају цевовод за редове извршавања.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` ствара `anydb_partition` каталог; `partition_for(table, key)` враћа физичку партицију која одговара кључу.
- `to_tsvector(...) @@ to_tsquery(...)` директно израчунава `anydb_fts`; аргументи се деле по зарезима на највишем нивоу, зарези унутар низова се не раздвајају; `LISTEN`/`UNLISTEN`/`NOTIFY` се дистрибуирају преко табеле за слушање сесија у енџину, а `take_notification_li()` извлачи испоруке. `NOTIFY` се испоручује само при потврђивању трансакције; повлачење или неуспех инструкције одбацује припремљене ставке. `rls_visible(table, cmd, ...)` одређује видљивост редова помоћу `RlsPolicy`/`RlsPlan`.

## Топологија и гашење

`new()` бира језгро помоћу `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; када `pin_cpu_li` није празан, користи се `Placement::PinList`. Ако ограничени контејнер одбије везање CPU-ја, одабрано језгро се задржава и евидентира се једно изричита упозорење.

`run_topology()` коришћењем `hio::run_each` покреће стварних `N + 1` везаних нити: свака нит унутрашње позива `pin_verify`, Infra језгро прикупља `CoreState` са свих радних језгара, предаје примаоце издвојене из `ChangeWatcher` одговарајућем радном језгру, компресује наричунавања и напредује GC безбедносне тачке на стварном кластеру. Свако радно језгро засебно гради енџин и покреће радни циклус који пружа позивалац.

Infra језгро ексклузивно управља уредним CDC цевоводом за каталог, координацијом GC-а и компресијом наричунавања; радна језгра међу собом не деле писиво пословно стање. `CdcPipeline` пројектује потврђене измене у компакан `InvalidationKey`; `ChangeWatcher` у редоследу потврђивања доставља промене на процесоре за неважење каталога, закупца, AutoID и партиција сваког радног језгра; када се прстенести ред радног језгра напуни, измене се спајају у једно потпуно неважење и достављају се након опоравка, без тихог одбацивања. Уграђена једнонитна поставка и `run_topology` користе исти скуп `ChangeWatcher` крајева.

Слоти за синглтон су процесни атомски ознаке: друга инстанца у истом процесу враћа `Error::DuplicateInstance`, а ознака се ослобађа након деструкције прве инстанце. `shutdown()` зауставља пријем рада и ослобађа ознаку; не ствара преостале рукохвате.
