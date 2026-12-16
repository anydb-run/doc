# anydb

`anydb` este crate-ul de motor încorporat pentru anydb: acesta asamblează în același proces „un nucleu Infra/CDC/GC + N nuclee de lucru SQL", apelând direct catalogul, executorul și clientul TiKV, ocolind codificarea/decodificarea PostgreSQL Wire.

Acesta abordează două categorii de probleme:

- Aplicațiile sau testele trebuie să ruleze un motor SQL real multi-organizațional în același proces, fără a suporta overhead de rețea sau de protocol;
- Daemonul `anydbd` necesită o substratură de rulare reutilizabilă: selecția nucleelor, legarea, difuzarea invalidărilor între nuclee, agregarea facturării și închiderea ordonată sunt toate centralizate aici.

## Pornire rapidă

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // adaugă 1 nucleu Infra, 3 nuclee în total
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` are un singur slot de instanță per thread. Crearea duplicată returnează `Error::DuplicateInstance`; instanța poate fi recreată după ce prima este eliminată.

## Tipuri de nuclee

- `AnyDbInstance`: deține nucleul Infra și `worker_core_cnt` nuclee de lucru; este responsabil pentru selecția nucleelor, difuzarea ordonată a invalidărilor CDC, facturare și cozile de control.
- `SessionHandle`: un handle SQL încorporat `!Send` legat de reactorul curent. Instrucțiunile sunt executate prin `anydb_parser -> anydb_plan -> anydb_exec`; tabelele virtuale sunt sintetizate de `anydb_sysview`, iar `EXPLAIN` este randat de `anydb_gen`. Suportă JOIN multi-tabulă, `WHERE`, agregare, funcții de fereastră, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, tranzacții explicite și parametri de protocol extinși.
- `PgOrgAuth`: rezolvarea autentificării și admiterea conexiunilor pe baza `OrgPlane`, rutarea în ordinea TLS SNI, parametrului `org`, `user@org` și organizației implicite, precum și impunerea limitelor de conexiune la nivel de organizație/bază de date/rol prin `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementează `SqlSessionSpi`, permițând `pg/server` să o controleze direct prin conexiuni PG Wire.
- `EmbedReplBackend`: implementează `ReplBackend` din `pg/repl`; sloturile și marcajele de timp ale instantanelor folosesc tranzacții Percolator optimiste pentru operații atomice de comparare și inserare, fluxul de modificări fiind extras din CDC-ul aceluiași spațiu de chei.
- `UsageFlushMsg`: o felie de facturare `Copy` trimisă de la nucleele de lucru către nucleul Infra prin `hio::chan`.

## Porți de funcționalități

Funcția `pg` activează lanțul complet de execuție SQL, Tier-2, căutarea full-text și capacitățile de partiționare, atrăgând dependențe precum `sql/*`, `anydb_fts` și `anydb_partition`; `mariadb`, `oracle` și `valkey` înregistrează actualmente doar descriptorii lor respectivi `EngineModuleSpi`, fără a atrage lanțul SQL.

Când este necesar doar un motor non-PostgreSQL, utilizați `--no-default-features --features valkey` (sau `mariadb`, `oracle`): stratul încorporat expune atunci doar configurația, descriptorii de module, metricile de runtime și segmentele de facturare, în timp ce tipurile SQL precum `AnyDbInstance` și `EmbedSqlSession` sunt excluse din compilare.

## Configurație

`AnyDbConfig` acoperă keyspace, selecția nucleului, work_mem, ajustările TiKV 9, compresia gRPC, memoria cache AutoID, TLS, golirea facturării și placeholder-urile pentru tierul rece. Când `pd_endpoint_li` este gol, se utilizează un cluster mock determinist în proces; când nu este gol, se conectează la PD, rezolvă sau creează keyspace-ul, descoperă stocurile și stabilește un client TiKV real.

`tls_mode_explicit` înregistrează dacă modul a fost specificat explicit de către operator: doar un mod dedus este promovat la `allow` atunci când certificatele sunt disponibile, în timp ce un `disabled` explicit rămâne neschimbat. `auto_create_keyspace` controlează dacă se creează keyspace-ul atunci când acesta lipsește.

Constrângeri cheie:

- `default_org_timeout` este doar un șablon la momentul creării pentru `CREATE ORG`; valoarea implicită `0` înseamnă nicio limită. Nu există o limită globală maximă rigidă de timeout la runtime.
- Timeout-ul sesiunii este determinat luând minimul nenul la nivelurile org, database, rol și sesiune; `SET ... = 0` sau o valoare prea mare nu poate suprascrie o limită superioară nenulă de la un nivel superior.
- Valori implicite pentru `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` are ca valoare implicită `None`.

## Semantica execuției instrucțiunilor

- Un `SimpleQuery` poate conține mai multe instrucțiuni: `execute_simple` le execută una câte una la limitele furnizate de parser, returnează ieșirea fiecărei instrucțiuni și se oprește la primul eșec. Un eșec într-o tranzacție explicită declanșează un rollback al tranzacției curente și intră în starea `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mențin adâncimea punctelor de salvare în cadrul tranzacției curente; utilizarea acestora în afara unei tranzacții returnează `25P01`. `BEGIN ISOLATION LEVEL ...` inițiază o tranzacție la nivelul de izolare solicitat; write-skew în tranzacțiile serializabile este respins la momentul commit-ului prin validarea predicatelor și returnează `40001`.
- Un Portal în așteptare materializează și stochează în cache toate rândurile la primul `Execute`; apelurile ulterioare de `Execute` doar segmentează pe baza offset-ului și nu reexecută operațiile DML. Timpile de așteptare sunt verificate înainte de legare.
- CTE-urile care modifică date execută mai întâi `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializează rândurile returnate într-o relație `VALUES` și apoi execută instrucțiunea principală; CTE-urile modificatoare fără `RETURNING` nu sunt suportate. În tranzacțiile implicite, întreaga instrucțiune se commit-ă în aceeași tranzacție.
- Cursorele SQL sunt materializate în cadrul unei tranzacții prin `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` suportă `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` și `BACKWARD`. `CLOSE` închide un singur cursor sau toate cursorele. Cursorele neținute sunt închise la commit sau rollback. `WITH HOLD` returnează `0A000`.
- Timestamp-urile instrucțiunii, precum `now()` și `current_timestamp`, rămân constante pentru toate rândurile și expresiile din cadrul aceleiași instrucțiuni.
- DML fără `RETURNING` generează totuși `INSERT 0 N`, `UPDATE N` și `DELETE N` pe baza numărului real de rânduri afectate.
- `ON CONFLICT DO UPDATE` suprascrie doar coloanele `SET` din rândul în conflict. Atât `EXCLUDED`, cât și coloanele din tabelul țintă pot participa la expresii. Când `anydb.on_conflict_defer_autoid` este activat, conflictele de cheie primară și de index unic sunt detectate mai întâi, înainte de atribuirea AutoID. Un eșec la scriere declanșează un rollback al ultimei atribuirii AutoID. A doua ciocnire cu același țintă de conflict în cadrul aceleiași comenzi returnează `21000`. `DO UPDATE`, `DO SELECT` și `MERGE` au fiecare propriul mesaj de eroare nativ PostgreSQL.

## Capacități de nivel 2

`SessionHandle` procesează un set de instrucțiuni de extensie înainte de planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` și `SELECT func()` fără parametri sunt compilate și executate de `anydb_plpgsql`. Găzduitorul curent execută doar fluxul de control, atribuiri, `RAISE` și expresii. SQL-ul incorporat într-un corp de funcție returnează `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` înregistrează descriptori pentru `anydb_trigger`. Înainte și după `INSERT`/`UPDATE`/`DELETE`, declanșatoarele la nivel de instrucțiune `BEFORE`/`AFTER` se execută o dată pe eveniment. Protocoalele de interogare simplă și extinsă partajază aceeași rută de declanșare. Declanșatoarele la nivel de rând și cele cu tabele de tranziție necesită încă pipeline-ul de rânduri al interpretorului.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` creează un director `anydb_partition`. `partition_for(table, key)` returnează partiția fizică corespunzătoare.
- `to_tsvector(...) @@ to_tsquery(...)` este evaluat direct de `anydb_fts`. Parametrii sunt separați la virgulele de nivel superior. Virgulele din interiorul șirurilor nu sunt separate. `LISTEN`/`UNLISTEN`/`NOTIFY` sunt rutate prin tabela de ascultare a sesiunii motorului. `take_notification_li()` recuperează și livrează notificările. `NOTIFY` este livrat doar la commit-ul tranzacției. Elementele așteptate sunt aruncate la rollback sau la eșecul instrucțiunii. `rls_visible(table, cmd, ...)` determină vizibilitatea rândurilor folosind `RlsPolicy`/`RlsPlan`.

## Topologie și închidere

`new()` selectează un nucleu prin `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Când `pin_cpu_li` nu este vid, se utilizează `Placement::PinList`. Dacă asocierea la CPU este refuzată într-un container restricționat, nucleul selectat este păstrat și se înregistrează un avertisment unic explicit.

`run_topology()` utilizează `hio::run_each` pentru a porni cele `N + 1` fire de execuție asociate efectiv. Fiecare fir de execuție apelează intern `pin_verify`. Nucleul Infra colectează `CoreState` de la toate nucleele de lucru, transmite nucleele de lucru corespunzătoare punctele finale de primire desprinse din `ChangeWatcher`, finalizează segmentele de facturare și avansează punctele sigure de GC pe clusterul real. Fiecare nucleu de lucru își construiește propriul motor și rulează bucla de lucru furnizată de apelant.

Nucleul Infra deține exclusiv pipeline-ul CDC pentru catalogul ordonat, coordonarea GC și finalizarea facturării. Nucleurile worker nu partajă starea de afaceri scribilă. `CdcPipeline` proiectează modificările comise în intrări compacte de `InvalidationKey`. `ChangeWatcher` le livrează în ordinea commit-ului către procesatorii de invalidare ai catalogului, organizației, AutoID și al secțiunilor pentru fiecare nucleu worker. Când coada în inel a unui nucleu worker este plină, actualizările sunt coalescete într-o singură invalidare completă și livrate după recuperare, fără pierdere nesemnalată. Ansamblul integrat cu fir unic și `run_topology` partajă aceleași puncte de extrem ale `ChangeWatcher`.

Slot-ul singleton este un flag atomic la nivel de proces. O a doua instanță în același proces returnează `Error::DuplicateInstance`. Flag-ul este eliberat după ce prima instanță este eliminată. `shutdown()` oprește acceptarea de sarcini și eliberează flag-ul. Nu se generează handle-uri reziduale.
