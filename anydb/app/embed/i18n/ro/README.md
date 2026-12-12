# anydb

`anydb` este crate-ul motorului încorporat pentru anydb: asamblează în proces „un nucleu Infra/CDC/GC + N nuclee SQL de lucru", apelează direct catalogul, executorul și clientul TiKV, ocolind codificarea/decodificarea PostgreSQL Wire.

Rezolvă două tipuri de probleme:

- aplicația sau testul trebuie să ruleze în același proces un motor SQL real multi-tenant, fără overhead de rețea și protocol;
- daemonul `anydbd` necesită un fundal de rulare reutilizabil: selecția nucleului, legarea, difuzarea eșecurilor între nuclee, agregarea facturării și oprirea ordonată sunt centralizate aici.

## Începere rapidă

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // mai adaugă 1 nucleu Infra, total 3 nuclee
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` are un singur slot de instanță pe firul curent. Crearea repetată va returna `Error::DuplicateInstance`; după destrucția primei instanțe, se poate crea din nou.

## Tipuri principale

- `AnyDbInstance`: deține nucleul Infra și `worker_core_cnt` nuclee de lucru; este responsabil pentru selecția nucleului, difuzarea ordonată a eșecurilor CDC, facturare și coada de control.
- `SessionHandle`: un handle SQL încorporat `!Send`, legat de reactorul curent. Instrucțiunile sunt executate prin `anydb_parser -> anydb_plan -> anydb_exec`, tabelele virtuale sunt sintetizate de `anydb_sysview`, iar `EXPLAIN` este randat de `anydb_gen`; se suportă JOIN-uri între mai multe tabele, `WHERE`, agregări, funcții de fereastră, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, tranzacții explicite și parametri de protocol extins.
- `PgTenantAuth`: analiză a autentificării și admitere a conexiunilor bazată pe `TenantPlane`, care direcționează în ordinea TLS SNI, parametrului `tenant`, `user@tenant` și tenantului implicit, și aplică limitele de număr de conexiuni la trei niveluri — tenant, bază de date și rol — prin `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementează `SqlSessionSpi` pentru a permite `pg/server` să o piloteze direct pe conexiunile PG Wire.
- `EmbedReplBackend`: implementează `ReplBackend` din `pg/repl`; sloturile și nivelurile de snapshot sunt gestionate atomic prin operațiuni compare-and-put în cadrul tranzacțiilor optimiste Percolator, iar fluxul de modificări provine din CDC-ul aceluiași keyspace.
- `UsageFlushMsg`: o felie de contorizare pentru `Copy`, trimisă de la nucleul de lucru la nucleul Infra prin `hio::chan`.

## Controlul caracteristicilor

Caracteristica `pg` activează lanțul complet de execuție SQL, Tier-2, căutarea text integrală și capacitățile de partiționare, și preia dependențe precum `sql/*`, `anydb_fts` și `anydb_partition`; `mariadb`, `oracle` și `valkey` înregistrează în prezent doar descriptorii lor `EngineModuleSpi` și nu introduc stiva SQL.

Când sunt necesare doar motoare non-PostgreSQL, se poate folosi `--no-default-features --features valkey` (sau `mariadb`, `oracle`): stratul încorporat expune doar configurarea, descrierile de module, metricile de rulare și feliile de contorizare; tipurile SQL precum `AnyDbInstance` și `EmbedSqlSession` nu sunt incluse în compilare.

## Configurare

`AnyDbConfig` suprascrie keyspace-ul, nucleul selectat, work_mem, optimizările TiKV 9, compresia gRPC, memoria cache AutoID, TLS, golirea contorizării și placeholder-ul pentru stratul rece. Când `pd_endpoint_li` este gol, se folosește un cluster mock determinist în interiorul procesului; dacă nu este gol, se conectează la PD, se analizează sau se creează keyspace-ul, se descoperă store-urile și se stabilește un client TiKV real.

`tls_mode_explicit` înregistrează dacă modul a fost specificat explicit de operator: doar modul dedus este promovat la `allow` atunci când certificatele sunt complete; `disabled` specificat explicit rămâne neschimbat. `auto_create_keyspace` controlează dacă keyspace-ul este creat atunci când lipsește.

Restricții cheie:

- `default_tenant_timeout` este doar un șablon pentru perioada de creare a `CREATE TENANT`; valoarea implicită `0` înseamnă fără limită; în timpul rulării nu există nicio limită globală rigidă de timeout.
- Timeout-ul sesiunii este determinat ca valoarea minimă nenulă dintre cele patru niveluri — tenant, bază de date, rol și sesiune; nici `SET ... = 0`, nici valorile foarte mari nu pot depăși limita nenulă a nivelului superior.
- `autoid` are implicit `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` și `max_step_i32 = 4096`.
- `cold_store` are implicit valoarea `None`.

## Semantica execuției instrucțiunilor

- O singură `SimpleQuery` poate conține mai multe instrucțiuni: `execute_simple` le execută una câte una, conform limitelor de instrucțiuni furnizate de parser, returnând rezultatul fiecăreia și oprindu-se la prima eșec. Un eșec într-o tranzacție explicită anulează tranzacția curentă și intră în starea `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mențin adâncimea punctelor de salvare în cadrul tranzacției curente; utilizarea lor în afara unei tranzacții returnează `25P01`. `BEGIN ISOLATION LEVEL ...` deschide o tranzacție la nivelul de izolare solicitat; devierea scrierilor în tranzacțiile serializate este respinsă la commit prin validarea predicatelor și returnează `40001`.
- Un Portal suspendat materializează toate rândurile la primul `Execute` și le stochează în cache; `Execute`-urile ulterioare le preiau doar ca o felie bazată pe offset, fără a reexecuta DML. Timeout-ul este verificat înainte de legare.
- CTE-urile care modifică date execută mai întâi `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializând rândurile returnate ca o relație `VALUES`, apoi execută instrucțiunea principală; CTE-urile modificatoare fără `RETURNING` nu sunt suportate. Într-o tranzacție implicită, întreaga instrucțiune este confirmată în cadrul aceleiași tranzacții.
- Cursorul SQL este materializat în cadrul unei tranzacții prin `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` suportă `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` și `BACKWARD`, iar `CLOSE` închide un singur cursor sau toate cursorele; la commit sau rollback, cursorele care nu sunt deținute sunt închise, iar `WITH HOLD` returnează `0A000`.
- Ora de instrucțiune pentru `now()`, `current_timestamp` etc. rămâne consecventă între toate rândurile și expresiile din aceeași instrucțiune.
- DML fără `RETURNING` generează totuși `INSERT 0 N`, `UPDATE N`, `DELETE N` în funcție de numărul real de rânduri afectate.
- `ON CONFLICT DO UPDATE` pornește de la rândul conflictual și suprascrie doar coloanele `SET`; `EXCLUDED` și coloanele tabelului țintă pot participa simultan la expresii. Când este activată `anydb.on_conflict_defer_autoid`, se detectează mai întâi conflictele de cheie primară și de index unic, apoi se alocă AutoID; dacă scrierea eșuează, se anulează ultima alocare. A doua atingere a aceluiași obiectiv de conflict în cadrul aceleiași comenzi returnează `21000`; `DO UPDATE`, `DO SELECT` și `MERGE` poartă fiecare mesajul original PostgreSQL.

## Capacități Tier-2

`SessionHandle` procesează un set de instrucțiuni extinse înainte de planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` și `SELECT func()` fără parametri sunt compilate și executate de `anydb_plpgsql`. Gazda curentă execută doar controlul fluxului, atribuirile, `RAISE` și expresiile; SQL-ul încorporat în corpul funcției returnează `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` înregistrează descriptorul `anydb_trigger`; înainte și după `INSERT`/`UPDATE`/`DELETE`, se declanșează câte un trigger la nivel de instrucțiune `BEFORE`/`AFTER` pentru fiecare eveniment. Interogările simple și protocolul de interogare extinsă urmează aceeași cale de declanșare; trigger-urile la nivel de rând și cele cu tabel de tranziție necesită în continuare pipeline-ul de rânduri al executorului.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` creează directorul `anydb_partition`, iar `partition_for(table, key)` returnează partiția fizică corespunzătoare.
- `to_tsvector(...) @@ to_tsquery(...)` este evaluat direct de `anydb_fts`; parametrii sunt împărțiți la virgulele de la nivel superior, virgulele din interiorul șirurilor nu sunt separate. `LISTEN`/`UNLISTEN`/`NOTIFY` sunt distribuite prin tabelul de ascultare a sesiunilor din motor, iar `take_notification_li()` le preia și le livrează. `NOTIFY` este livrat doar la commit-ul tranzacției; la rollback sau la eșecul instrucțiunii, elementele stocate temporar sunt eliminate. `rls_visible(table, cmd, ...)` determină vizibilitatea rândurilor folosind `RlsPolicy`/`RlsPlan`.

## Topologie și oprire

`new()` selectează nucleele prin `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; dacă `pin_cpu_li` nu este nul, se utilizează `Placement::PinList`. Dacă un container restricționat refuză legarea la CPU, nucleul selectat este păstrat și se înregistrează o avertizare explicită.

`run_topology()` pornește `N + 1` fire de execuție reale, legate, folosind `hio::run_each`: fiecare fir apelează intern `pin_verify`, nucleul Infra colectează `CoreState`-ul fiecărui nucleu de lucru, transferă endpoint-urile de primire separate din `ChangeWatcher` nucleelor de lucru corespunzătoare, compactează segmentele de facturare și avansează punctele de siguranță GC în clusterul real. Fiecare nucleu de lucru își creează propriul motor și rulează bucla de lucru furnizată de apelant.

Nucleul Infra gestionează exclusiv pipeline-ul ordonat CDC pentru catalog, coordonarea GC și compactarea facturării; nucleele de lucru nu partajează starea de business scriabilă. `CdcPipeline` proiectează modificările confirmate în chei `InvalidationKey` compacte, iar `ChangeWatcher` le livrează în ordinea confirmării către procesatoarele de invalidare ale catalogului, tenantului, AutoID și partițiilor de pe fiecare nucleu de lucru. Când coada circulară a unui nucleu de lucru se umple, invalidările sunt fuzionate într-o singură invalidare completă și livrate după reluare, fără pierderi silențioase. Configurația încorporată monofir și `run_topology` utilizează același set de endpoint-uri `ChangeWatcher`.

Slotul singleton este un marker atomic la nivel de proces: a doua instanță din același proces returnează `Error::DuplicateInstance`; slotul este eliberat după distrugerea primei instanțe. `shutdown()` oprește primirea de sarcini și eliberează markerul; nu se generează handle-uri reziduale.
