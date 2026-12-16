# anydb

`anydb` è il crate del motore embedded per anydb: assembla "un core Infra/CDC/GC + N core SQL worker" all'interno del processo, chiamando direttamente il catalogo, l'esecutore e il client TiKV, bypassando la codifica/decodifica del PostgreSQL Wire.

Risolve due categorie di problemi:

- Le applicazioni o i test devono eseguire un motore SQL multi-org reale nello stesso processo, senza incorrere in sovraccarichi di rete o di protocollo;
- Il daemon `anydbd` necessita di un sottostante di runtime riutilizzabile: selezione dei core, binding, diffusione dell'invalidazione inter-core, aggregazione della fatturazione e shutdown graduale sono tutti centralizzati qui.

## Avvio rapido

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // aggiunge 1 core Infra, 3 core totali
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` dispone di un unico slot per istanza per thread. La creazione duplicata restituisce `Error::DuplicateInstance`; l'istanza può essere ricreata dopo che la prima è stata rilasciata.

## Tipi di core

- `AnyDbInstance`: possiede il core Infra e `worker_core_cnt` core worker; responsabile della selezione dei core, della diffusione ordinata dell'invalidazione CDC, della fatturazione e delle code di controllo.
- `SessionHandle`: un handle SQL embedded `!Send` associato al reactor corrente. Le istruzioni vengono eseguite tramite `anydb_parser -> anydb_plan -> anydb_exec`; le tabelle virtuali sono sintetizzate da `anydb_sysview` e `EXPLAIN` è renderizzato da `anydb_gen`. Supporta JOIN multi-tabella, `WHERE`, aggregazione, funzioni di finestra, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transazioni esplicite e parametri di protocollo esteso.
- `PgOrgAuth`: risoluzione dell'accesso e ammissione delle connessioni basata su `OrgPlane`, con instradamento nell'ordine TLS SNI, parametro `org`, `user@org` e org predefinito, e applicazione dei limiti di connessione a livello org/database/ruolo tramite `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementa `SqlSessionSpi`, consentendo a `pg/server` di gestirla direttamente tramite connessioni PG Wire.
- `EmbedReplBackend`: implementa `ReplBackend` da `pg/repl`; gli slot e i watermark degli snapshot utilizzano transazioni Percolator ottimistiche per operazioni atomiche di confronto e inserimento, con il flusso di modifiche proveniente dal CDC dello stesso keyspace.
- `UsageFlushMsg`: una porzione di fatturazione `Copy` inviata dai core worker al core Infra tramite `hio::chan`.

## Gate delle funzionalità

Il gate `pg` abilita l'intera catena di esecuzione SQL, il Tier-2, la ricerca full-text e le funzionalità di partizionamento, includendo dipendenze quali `sql/*`, `anydb_fts` e `anydb_partition`; `mariadb`, `oracle` e `valkey` attualmente registrano solo i rispettivi descrittori `EngineModuleSpi` senza includere lo stack SQL.

Quando serve solo un motore non-PostgreSQL, utilizzare `--no-default-features --features valkey` (o `mariadb`, `oracle`): lo strato embedded esporrà in tal caso solo configurazione, descrittori di modulo, metriche di runtime e slice di fatturazione, mentre tipi SQL come `AnyDbInstance` e `EmbedSqlSession` saranno esclusi dalla compilazione.

## Configurazione

`AnyDbConfig` copre keyspace, selezione dei core, work_mem, tuning di TiKV 9, compressione gRPC, cache AutoID, TLS, flush della fatturazione e placeholder del tier freddo. Quando `pd_endpoint_li` è vuoto, viene utilizzato un cluster mock deterministico in-process; quando è non vuoto, si connette a PD, risolve o crea il keyspace, scopre gli store e stabilisce un client TiKV reale.

`tls_mode_explicit` registra se la modalità è stata specificata esplicitamente dall'operatore: solo una modalità dedotta viene promossa a `allow` quando i certificati sono disponibili, mentre una `disabled` esplicita rimane invariata. `auto_create_keyspace` controlla se creare il keyspace quando assente.

Vincoli principali:

- `default_org_timeout` è solo un modello al momento della creazione per `CREATE ORG`; il valore predefinito `0` indica nessun limite. Non esiste un limite massimo rigido del timeout globale a runtime.
- Il timeout di sessione è determinato prendendo il minimo non nullo tra i livelli org, database, ruolo e sessione; `SET ... = 0` o un valore eccessivo non possono sovrascrivere un limite non nullo di livello superiore.
- Predefiniti di `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` è predefinito a `None`.

## Semantica dell'esecuzione delle istruzioni

- Un `SimpleQuery` può contenere più istruzioni: `execute_simple` le esegue una per una ai confini forniti dal parser, restituisce l'output di ciascuna istruzione e si arresta al primo errore. Un errore all'interno di una transazione esplicita esegue il rollback della transazione corrente e fa passare allo stato `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mantengono la profondità dei savepoint all'interno della transazione corrente; il loro utilizzo al di fuori di una transazione restituisce `25P01`. `BEGIN ISOLATION LEVEL ...` avvia una transazione al livello di isolamento richiesto; il write-skew nelle transazioni serializzabili viene rifiutato al commit tramite validazione dei predicati e restituisce `40001`.
- Un Portal in sospeso materializza e memorizza nella cache tutte le righe alla prima `Execute`; le chiamate `Execute` successive eseguono solo lo slicing in base all'offset e non rieseguono il DML. I timeout vengono controllati prima del binding.
- I CTE che modificano i dati eseguono prima `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializzano le righe restituite in una relazione `VALUES` e poi eseguono l'istruzione principale; i CTE modificativi senza `RETURNING` non sono supportati. In transazioni implicite, l'intera istruzione viene confermata con commit all'interno della stessa transazione.
- I cursori SQL vengono materializzati all'interno di una transazione tramite `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` supportano `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` e `BACKWARD`. `CLOSE` chiude un singolo cursore o tutti i cursori. I cursori non held vengono chiusi al commit o al rollback. `WITH HOLD` restituisce `0A000`.
- I timestamp delle istruzioni, come `now()` e `current_timestamp`, rimangono coerenti tra tutte le righe e le espressioni all'interno della stessa istruzione.
- Il DML senza `RETURNING` genera comunque `INSERT 0 N`, `UPDATE N` e `DELETE N` in base al numero effettivo di righe interessate.
- `ON CONFLICT DO UPDATE` sovrascrive solo le colonne `SET` dalla riga in conflitto. Sia `EXCLUDED` sia le colonne della tabella di destinazione possono partecipare alle espressioni. Quando `anydb.on_conflict_defer_autoid` è abilitato, i conflitti di chiave primaria e di indice univoco vengono rilevati prima dell'assegnazione dell'AutoID. Un errore di scrittura annulla l'ultima assegnazione di AutoID. Una seconda occorrenza sullo stesso target di conflitto all'interno dello stesso comando restituisce `21000`. `DO UPDATE`, `DO SELECT` e `MERGE` riportano ciascuno il proprio messaggio di errore nativo di PostgreSQL.

## Capacità di livello 2

`SessionHandle` elabora un insieme di istruzioni di estensione prima del planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` e `SELECT func()` senza parametri vengono compilati ed eseguiti da `anydb_plpgsql`. L'host corrente esegue solo il flusso di controllo, le assegnazioni, `RAISE` e le espressioni. Le istruzioni SQL incorporate nel corpo di una funzione restituiscono `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registra i descrittori per `anydb_trigger`. Prima e dopo `INSERT`/`UPDATE`/`DELETE`, i trigger `BEFORE`/`AFTER` a livello di istruzione vengono attivati una volta per evento. I protocolli di query semplici ed estesi condividono lo stesso percorso per i trigger. I trigger a livello di riga e quelli con tabella di transizione richiedono comunque la pipeline di righe dell'esecutore.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` crea una directory `anydb_partition`. `partition_for(table, key)` restituisce la partizione fisica corrispondente.
- `to_tsvector(...) @@ to_tsquery(...)` viene valutato direttamente da `anydb_fts`. I parametri vengono suddivisi in base alle virgole a livello superiore. Le virgole all'interno delle stringhe non vengono elaborate. `LISTEN`/`UNLISTEN`/`NOTIFY` vengono instradati tramite la tabella di ascolto delle sessioni del motore. `take_notification_li()` recupera e consegna le notifiche. `NOTIFY` viene consegnato solo al commit della transazione. Le voci in sospeso vengono scartate in caso di rollback o fallimento dell'istruzione. `rls_visible(table, cmd, ...)` determina la visibilità delle righe utilizzando `RlsPolicy`/`RlsPlan`.

## Topologia e arresto

`new()` seleziona un core tramite `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Se `pin_cpu_li` non è vuoto, viene utilizzato `Placement::PinList`. Se il binding della CPU viene rifiutato in un container ristretto, il core selezionato viene mantenuto e viene registrato un unico avviso esplicito.

`run_topology()` utilizza `hio::run_each` per avviare i thread effettivi vincolati, pari a `N + 1`. Ogni thread chiama internamente `pin_verify`. Il core Infra raccoglie i `CoreState` da tutti i core worker, passa gli endpoint di ricezione derivati da `ChangeWatcher` ai relativi core worker, finalizza le slice di fatturazione e avanza i punti sicuri per la GC sul cluster reale. Ogni core worker costruisce il proprio motore ed esegue il ciclo di lavoro fornito dal chiamante.

Il core Infra possiede in esclusiva la pipeline CDC del catalogo ordinato, il coordinamento GC e la finalizzazione della fatturazione. I core worker non condividono alcuno stato di business scrivibile. `CdcPipeline` proietta le modifiche confermate in voci compatte `InvalidationKey`. `ChangeWatcher` le consegna in ordine di commit ai gestori di invalidazione del catalogo, dell'organizzazione, dell'AutoID e delle partizioni di ciascun core worker. Quando la coda ad anello di un core worker è piena, gli aggiornamenti vengono aggregati in una singola invalidazione completa e consegnati dopo il ripristino, senza perdita silenziosa. L'assembly embedded single-threaded e `run_topology` condividono gli stessi endpoint di `ChangeWatcher`.

Lo slot singleton è un flag atomico a livello di processo. Una seconda istanza nello stesso processo restituisce `Error::DuplicateInstance`. Il flag viene rilasciato dopo che la prima istanza viene eliminata. `shutdown()` interrompe l'accettazione di nuovi lavori e rilascia il flag. Non vengono generati handle residui.
