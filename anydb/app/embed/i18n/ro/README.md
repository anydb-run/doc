# anydb

`anydb` este crate-ul motorului încorporat al anydb: acesta asamblează în interiorul procesului „un nucleu Infra/CDC/GC + N nuclee de lucru SQL”, apelând direct directorul, executorul și clientul TiKV, ocolind codificarea/decodificarea PostgreSQL Wire.

Acesta abordează două categorii de probleme:

- Aplicația sau testul trebuie să ruleze în același proces un motor SQL real multi-tenant, fără a suporta overhead-ul de rețea sau de protocol;
- Daemonul `anydbd` necesită o bază de rulare reutilizabilă: selecția nucleului, legarea, difuzarea eșecurilor între nuclee, agregarea facturării și închiderea ordonată sunt toate centralizate aici.

## Începere rapidă

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Adaugă 1 nucleu Infra, pentru un total de 3 nuclee
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Fiecare fir de execuție are un singur slot pentru `AnyDbInstance`. Crearea repetată va returna `Error::DuplicateInstance`; o nouă instanță poate fi creată abia după ce prima a fost eliberată.

## Tipuri de nuclee

- `AnyDbInstance`: deține un nucleu Infra și `worker_core_cnt` nuclee de lucru; este responsabil pentru selecția nucleului, difuzarea ordonată a eșecurilor CDC, facturare și coada de control.
- `SessionHandle`: un handle SQL încorporat `!Send` legat de Reactorul curent. Instrucțiunile sunt executate prin `anydb_parser -> anydb_plan -> anydb_exec`; tabelele virtuale sunt sintetizate de `anydb_sysview`, iar `EXPLAIN` este randat de `anydb_gen`. Se suportă JOIN-uri între mai multe tabele, `WHERE`, agregări, funcții de fereastră, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, tranzacții explicite și parametri de protocol extins.
- `PgOrgAuth`: analiză a autentificării și admitere a conexiunilor bazată pe `OrgPlane`, care direcționează în ordinea TLS SNI, parametrului `org`, `user@org` și tenantului implicit, impunând prin `SYS_CONN_LEASE` limite de conexiune la nivel de tenant/bază de date/rol.
- `EmbedSqlSession`: implementează `SqlSessionSpi`, permițând `pg/server` să se conecteze direct prin PG Wire.
- `EmbedReplBackend`: implementează `ReplBackend` din `pg/repl`; sloturile și nivelurile de snapshot utilizează tranzacții Percolator optimiste pentru a realiza comparația și setarea atomică (CAS), iar fluxul de modificări provine din CDC-ul aceluiași spațiu de chei.
- `UsageFlushMsg`: o felie de facturare `Copy` trimisă de nucleele de lucru către nucleul Infra prin `hio::chan`.

## Comutatoare de funcționalitate

Funcționalitatea `pg` poate activa lanțul complet de execuție SQL, Tier-2, căutarea full-text și funcționalitățile de partiționare, introducând în același timp dependențe precum `sql/*`, `anydb_fts` și `anydb_partition`; în schimb, `mariadb`, `oracle` și `valkey` înregistrează în prezent doar descriptorii lor `EngineModuleSpi`, fără a introduce stiva SQL.

Când este necesar doar un motor non-PostgreSQL, utilizați `--no-default-features --features valkey` (sau `mariadb`, `oracle`): în acest caz, stratul încorporat expune doar configurarea, descriptorii de module, metricile de rulare și feliile de facturare, în timp ce tipurile SQL precum `AnyDbInstance` și `EmbedSqlSession` nu vor fi compilate.

## Configurație

`AnyDbConfig` acoperă spațiul de chei, selecția nucleului, memoria de lucru, optimizarea TiKV 9, compresia gRPC, memoria cache AutoID, TLS, golirea facturării și un placeholder pentru stocarea rece. Când `pd_endpoint_li` este gol, se va utiliza un cluster simulat determinist în interiorul procesului; când nu este gol, se va conecta la PD, se va analiza sau crea spațiul de chei, se vor descoperi nodurile de stocare și se va stabili un client TiKV real.

`tls_mode_explicit` este utilizat pentru a înregistra dacă acest mod a fost specificat explicit de către operator: atunci când certificatele sunt disponibile, doar modul dedus va fi promovat la `allow`, în timp ce `disabled` specificat explicit va rămâne neschimbat. `auto_create_keyspace` controlează dacă spațiul de chei este creat automat atunci când lipsește.

Restricții privind cheile:

- `default_org_timeout` servește doar ca șablon la crearea prin `CREATE ORG`; valoarea implicită `0` înseamnă fără limită. La rulare, nu există o limită globală strictă de timp de expirare.
- Timpul de expirare al sesiunii este determinat de valoarea minimă nenulă dintre nivelurile de organizație, bază de date, rol și sesiune; `SET ... = 0` sau o valoare prea mare nu pot suprascrie limitele nenule ale nivelurilor superioare.
- Valorile implicite pentru `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` este implicit `None`.

## Semantica execuției instrucțiunilor

- `SimpleQuery` poate conține mai multe instrucțiuni: `execute_simple` le execută una câte una, conform delimitatorilor furnizați de parser, returnând rezultatul fiecărei instrucțiuni și oprindu-se la primul eșec. Un eșec în cadrul unei tranzacții explicite va anula tranzacția curentă și va intra în starea `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mențin adâncimea punctelor de salvare în cadrul tranzacției curente; utilizarea lor în afara unei tranzacții va returna `25P01`. `BEGIN ISOLATION LEVEL ...` deschide o tranzacție cu nivelul de izolare solicitat; deviațiile de scriere din tranzacțiile serializabile sunt respinse la commit prin validarea predicatelor și returnează `40001`.
- Portalul așteptat este materializat și toate rândurile sunt stocate în cache la primul `Execute`; apelurile ulterioare de `Execute` extrag rezultatele doar pe baza offset-ului, fără a reexecuta DML. Verificarea timpului de expirare se face înainte de legare.
- CTE-urile care modifică datele execută mai întâi `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializând rândurile returnate ca o relație `VALUES`, apoi execută instrucțiunea principală; CTE-urile modificatoare fără `RETURNING` nu sunt suportate. Într-o tranzacție implicită, întreaga instrucțiune este confirmată în aceeași tranzacție.
- Cursorii SQL sunt materializați în cadrul unei tranzacții prin `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` suportă `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` și `BACKWARD`. `CLOSE` închide un singur cursor sau toți cursorii. Cursorii non-deținuti se închid la commit sau la rollback. `WITH HOLD` returnează `0A000`.
- Marcajele temporale ale instrucțiunilor (cum ar fi `now()` și `current_timestamp`) rămân consecvente între toate rândurile și expresiile din aceeași instrucțiune.
- Instrucțiunile DML fără `RETURNING` generează totuși `INSERT 0 N`, `UPDATE N` și `DELETE N` în funcție de numărul real de rânduri afectate.
- `ON CONFLICT DO UPDATE` suprascrie coloanele din clauza `SET` doar cu valorile rândurilor conflictuale. Atât `EXCLUDED`, cât și coloanele tabelului țintă pot participa la calculul expresiilor. Când `anydb.on_conflict_defer_autoid` este activat, se detectează mai întâi conflictele de cheie primară și de index unic, apoi se alocă AutoID. Eșecul scrierii anulează ultima alocare AutoID. A doua potrivire pentru același obiect conflictual în cadrul aceleiași comenzi returnează `21000`. `DO UPDATE`, `DO SELECT` și `MERGE` transportă fiecare mesajele de eroare native PostgreSQL.

## Capacități secundare

`SessionHandle` procesează un set de instrucțiuni extinse înainte de planificator:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` și `SELECT func()` fără parametri sunt compilate și executate de `anydb_plpgsql`. Gazda curentă execută doar controlul fluxului, atribuirile, `RAISE` și expresiile. SQL-ul încorporat în corpul funcției returnează `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` înregistrează descriptori pentru `anydb_trigger`. Înainte și după `INSERT`/`UPDATE`/`DELETE`, declanșatoarele la nivel de instrucțiune `BEFORE`/`AFTER` se declanșează o dată pentru fiecare eveniment. Protocolul de interogare simplă și cel de interogare extinsă partajează aceeași cale de declanșare. Declanșatoarele la nivel de rând și cele cu tabele tranzitorii necesită în continuare suportul pipeline-ului de rânduri al motorului.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` creează un director `anydb_partition`. `partition_for(table, key)` returnează partiția fizică corespunzătoare.
- `to_tsvector(...) @@ to_tsquery(...)` este evaluat direct de `anydb_fts`. Parametrii sunt separați prin virgule la nivel superior; virgulele din interiorul șirurilor nu sunt tratate ca separatori. `LISTEN`/`UNLISTEN`/`NOTIFY` sunt distribuite prin intermediul tabelului de ascultare a sesiunilor al motorului. `take_notification_li()` preia și livrează notificările. `NOTIFY` este livrat doar la commit-ul tranzacției. Elementele așteptate sunt abandonate în caz de rollback sau eșec al instrucțiunii. `rls_visible(table, cmd, ...)` determină vizibilitatea rândurilor folosind `RlsPolicy`/`RlsPlan`.

## Topologie și închidere

`new()` selectează un nucleu prin `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Când `pin_cpu_li` nu este gol, se utilizează `Placement::PinList`. Dacă legarea la CPU este respinsă într-un container restricționat, nucleul selectat este păstrat și se înregistrează un mesaj de avertizare explicit.

`run_topology()` pornește efectiv `N + 1` fire de execuție legate folosind `hio::run_each`. Fiecare fir de execuție apelează intern `pin_verify`. Nucleul Infra colectează `CoreState` de la toate nucleele de lucru, predă endpoint-urile de recepție separate din `ChangeWatcher` nucleelor de lucru corespunzătoare, finalizează segmentarea facturării și avansează punctele de siguranță GC pe clusterul real. Fiecare nucleu de lucru își construiește propriul motor și rulează bucla de lucru furnizată de apelant.

Nucleul Infra deține în exclusivitate pipeline-ul CDC al directorului ordonat, coordonarea GC și decontarea facturării. Nucleele de lucru nu partajează stări de business în care se poate scrie. `CdcPipeline` proiectează modificările confirmate în intrări compacte `InvalidationKey`. `ChangeWatcher` distribuie intrările, în ordinea confirmării, către procesoarele de invalidare ale directorului, organizației, AutoID-ului și partițiilor de la fiecare nucleu de lucru. Când coada circulară a unui nucleu de lucru se umple, actualizările sunt fuzionate într-o singură notificare de invalidare completă și livrate după recuperare, fără a fi pierdute silențios. Codul asamblat încorporat, monofir, partajează același endpoint `ChangeWatcher` cu `run_topology`.

Slotul singleton este un indicator atomic la nivel de proces. Crearea unei a doua instanțe în același proces returnează `Error::DuplicateInstance`. După ce prima instanță este eliberată, indicatorul este resetat. `shutdown()` oprește primirea de sarcini și eliberează indicatorul, fără a lăsa handle-uri reziduale.
