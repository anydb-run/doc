# anydb

`anydb` è un crate con motore embedded per anydb: assembla in-process «un nucleo Infra/CDC/GC + N nuclei di lavoro SQL», chiamando direttamente catalogo, esecutore e client TiKV, saltando la codifica/decodifica del protocollo PostgreSQL Wire.

Risolve due tipi di problemi:

- Un'applicazione o un test deve eseguire nello stesso processo un motore SQL multi-tenant reale, senza introdurre overhead di rete e protocollo;
- Il demone `anydbd` richiede una base runtime riutilizzabile: selezione del nucleo, binding, broadcast di invalidazione cross-nucleo, aggregazione delle metriche di fatturazione e arresto elegante sono tutti concentrati qui.

## Avvio rapido

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // aggiunge 1 ulteriore nucleo Infra, per un totale di 3 nuclei
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` dispone di un unico slot per istanza nel thread corrente. Una creazione ripetuta restituisce `Error::DuplicateInstance`; dopo la distruzione della prima istanza è possibile crearne una nuova.

## Tipi principali

- `AnyDbInstance`: possiede il nucleo Infra e `worker_core_cnt` nuclei di lavoro; gestisce la selezione del nucleo, il broadcast ordinato di invalidazione CDC, la fatturazione e le code di controllo.
- `SessionHandle`: handle SQL embedded `!Send`, associato al reactor corrente. Le istruzioni vengono eseguite tramite `anydb_parser -> anydb_plan -> anydb_exec`; le tabelle virtuali sono generate da `anydb_sysview`, mentre `EXPLAIN` è renderizzato da `anydb_gen`. Supporta JOIN multi-tabella, `WHERE`, aggregazioni, funzioni di finestra, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transazioni esplicite e parametri di protocollo esteso.
- `PgTenantAuth`: analisi dell'accesso e ammissione alle connessioni basata su `TenantPlane`. Instrada nell'ordine TLS SNI, parametro `tenant`, `user@tenant` e tenant predefinito, e applica i limiti di connessioni a tre livelli (tenant/database/ruolo) tramite `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementa `SqlSessionSpi` e permette a `pg/server` di pilotare direttamente le connessioni PG Wire.
- `EmbedReplBackend`: implementa `ReplBackend` di `pg/repl`; slot e watermark delle snapshot vengono gestiti con operazioni atomiche compare-and-put tramite transazioni Percolator ottimistiche, mentre il flusso di modifiche proviene dal CDC dello stesso keyspace.
- `UsageFlushMsg`: frammento di fatturazione `Copy`, inviato dai nuclei di lavoro al nucleo Infra tramite `hio::chan`.

## Controllo delle funzionalità

La feature `pg` abilita la catena completa di esecuzione SQL, Tier-2, ricerca full-text e capacità di partizionamento, e include dipendenze come `sql/*`, `anydb_fts` e `anydb_partition`; `mariadb`, `oracle` e `valkey` al momento registrano solo i rispettivi descrittori `EngineModuleSpi`, senza introdurre lo stack SQL.

Se sono necessari solo motori non PostgreSQL, è possibile usare `--no-default-features --features valkey` (oppure `mariadb`, `oracle`): il livello embedded espone solo configurazione, descrittori di modulo, metriche runtime e frammenti di fatturazione; tipi SQL come `AnyDbInstance` e `EmbedSqlSession` non vengono inclusi nella compilazione.

## Configurazione

`AnyDbConfig` copre keyspace, selezione del nucleo, work_mem, tuning TiKV 9, compressione gRPC, cache AutoID, TLS, flush della fatturazione e placeholder per lo strato freddo. Se `pd_endpoint_li` è vuoto, viene utilizzato un cluster mock deterministico in-process; altrimenti si connette a PD, risolve o crea il keyspace, scopre gli store e stabilisce un client TiKV reale.

`tls_mode_explicit` registra se la modalità è stata specificata esplicitamente dall'operatore: solo la modalità dedotta viene promossa a `allow` quando i certificati sono completi; `disabled` esplicito rimane invariato. `auto_create_keyspace` controlla se il keyspace viene creato in caso di assenza.

Vincoli chiave:

- `default_tenant_timeout` è solo un modello per la fase di creazione di `CREATE TENANT`; il valore predefinito `0` indica nessun limite. In fase di esecuzione non esiste alcun limite massimo globale rigido.
- Il timeout della sessione è determinato prendendo il valore non nullo minimo tra i quattro livelli tenant, database, ruolo e sessione; `SET ... = 0` o valori estremamente grandi non possono superare il limite non nullo impostato a un livello superiore.
- I valori predefiniti di `autoid` sono `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` e `max_step_i32 = 4096`.
- `cold_store` ha come valore predefinito `None`.

## Semantica di esecuzione delle istruzioni

- Una `SimpleQuery` può contenere più istruzioni: `execute_simple` le esegue una per una secondo i confini forniti dal parser, restituisce l'output di ciascuna e si interrompe al primo errore. Un errore all'interno di una transazione esplicita annulla la transazione corrente e porta lo stato a `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mantengono la profondità dei savepoint all'interno della transazione corrente; un uso al di fuori di una transazione restituisce `25P01`. `BEGIN ISOLATION LEVEL ...` avvia una transazione con il livello di isolamento richiesto; lo skew delle scritture nelle transazioni serializzabili viene rifiutato al commit tramite verifica predicatoria e restituisce `40001`.
- Un Portal sospeso materializza e mette in cache tutte le righe al primo `Execute`; gli `Execute` successivi operano solo per slice basate sull'offset, senza rieseguire i DML. I timeout vengono verificati prima del binding.
- Le CTE che modificano i dati eseguono prima `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializzando le righe restituite come relazione `VALUES`, e poi eseguono l'istruzione principale; non sono supportate CTE modificatrici senza `RETURNING`. In una transazione implicita, l'intera istruzione viene confermata nello stesso contesto transazionale.
- I cursor SQL vengono materializzati all'interno di una transazione tramite `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` supportano `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` e `BACKWARD`, mentre `CLOSE` chiude uno o tutti i cursori; al commit o al rollback i cursori non mantenuti vengono chiusi e `WITH HOLD` restituisce `0A000`.
- L'ora restituita da espressioni come `now()` e `current_timestamp` rimane coerente per tutte le righe e le espressioni all'interno della stessa istruzione.
- Le operazioni DML senza `RETURNING` generano comunque `INSERT 0 N`, `UPDATE N` e `DELETE N` in base al numero effettivo di righe interessate.
- `ON CONFLICT DO UPDATE` parte dalla riga in conflitto e sovrascrive solo le colonne specificate in `SET`; `EXCLUDED` e le colonne della tabella di destinazione possono partecipare contemporaneamente alle espressioni. Quando è abilitata `anydb.on_conflict_defer_autoid`, vengono prima rilevati i conflitti su chiavi primarie e indici univoci, quindi viene assegnato l'AutoID; in caso di fallimento della scrittura l'ultima assegnazione viene annullata. Se lo stesso obiettivo di conflitto viene raggiunto una seconda volta all'interno dello stesso comando, viene restituito `21000`; `DO UPDATE`, `DO SELECT` e `MERGE` riportano ciascuno il relativo messaggio di origine PostgreSQL.

## Funzionalità Tier-2

`SessionHandle` elabora un insieme di istruzioni estese prima del planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` e `SELECT func()` senza parametri vengono compilati ed eseguiti da `anydb_plpgsql`. L'host corrente esegue solo il flusso di controllo, le assegnazioni, `RAISE` e le espressioni; le SQL incorporate nel corpo di una funzione restituiscono `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` registra i descrittori di `anydb_trigger`; prima e dopo `INSERT`/`UPDATE`/`DELETE` viene attivato una volta per evento un trigger a livello di istruzione `BEFORE`/`AFTER`. Le query semplici e il protocollo query esteso seguono lo stesso percorso di attivazione; i trigger a livello di riga e quelli con transition table richiedono comunque la pipeline di esecuzione per riga.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` crea una directory `anydb_partition`; `partition_for(table, key)` restituisce la partizione fisica corrispondente.
- `to_tsvector(...) @@ to_tsquery(...)` viene valutato direttamente da `anydb_fts`; i parametri vengono suddivisi in base alle virgole di livello superiore, mentre le virgole all'interno delle stringhe non le separano. `LISTEN`/`UNLISTEN`/`NOTIFY` vengono distribuiti tramite la tabella di ascolto delle sessioni interna al motore e `take_notification_li()` ne recupera e inoltra i messaggi. `NOTIFY` viene eseguito solo al commit della transazione; in caso di rollback o fallimento dell'istruzione i messaggi temporanei vengono scartati. `rls_visible(table, cmd, ...)` determina la visibilità delle righe tramite `RlsPolicy`/`RlsPlan`.

## Topologia e arresto

`new()` seleziona il core tramite `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; se `pin_cpu_li` non è vuoto viene utilizzato `Placement::PinList`. Nei container con restrizioni, quando il binding alla CPU è rifiutato, il core selezionato viene mantenuto e viene registrata un'allerta esplicita.

`run_topology()` avvia `N + 1` thread reali con binding tramite `hio::run_each`: all'interno di ciascun thread viene chiamato `pin_verify`; il core Infra raccoglie i `CoreState` di tutti i core di lavoro, assegna ai rispettivi core di lavoro i punti di ricezione estratti da `ChangeWatcher`, consolida le slice di fatturazione e avanza i punti di sicurezza GC nel cluster reale. Ogni core di lavoro crea il proprio motore ed esegue il ciclo di lavoro fornito dal chiamante.

Il core Infra gestisce in esclusiva la pipeline CDC ordinata del catalog, il coordinamento GC e la consolidazione della fatturazione; i core di lavoro non condividono stati applicativi scrivibili. `CdcPipeline` proietta le modifiche già commitate in una forma compatta di `InvalidationKey`; `ChangeWatcher` le inoltra, in ordine di commit, ai gestitori di invalidazione del catalog, dei tenant, dell'AutoID e delle partizioni di ciascun core di lavoro. Quando la coda circolare di un core di lavoro è piena, le notifiche vengono fuse in un'unica invalidazione completa e riprese dopo il ripristino, senza perdita silenziosa di pacchetti. L'assemblaggio monofilo embedded e `run_topology` utilizzano lo stesso insieme di endpoint di `ChangeWatcher`.

Lo slot singleton è un marcatore atomico a livello di processo: una seconda istanza nello stesso processo restituisce `Error::DuplicateInstance`, mentre la prima istanza lo rilascia al momento della distruzione. `shutdown()` interrompe la ricezione dei lavori e rilascia tale marcatore, senza lasciare handle residui.
