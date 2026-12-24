# anydb

`anydb` è il crate del motore embedded di anydb: assembla in-process "un core Infra/CDC/GC + N core di lavoro SQL", invocando direttamente il catalogo, l'esecutore e il client TiKV, aggirando la codifica/decodifica del protocollo PostgreSQL Wire.

Risolve due categorie di problemi:

- Le applicazioni o i test necessitano di eseguire nello stesso processo un motore SQL multi-tenant reale, senza sostenere i costi di rete o di protocollo;
- Il daemon `anydbd` richiede una base di runtime riutilizzabile: selezione dei core, binding, propagazione della disattivazione tra i core, aggregazione della fatturazione e spegnimento pulito sono tutti centralizzati in questo componente.

## Avvio rapido

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Aggiunge 1 core Infra, per un totale di 3 core
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` dispone di un unico slot per istanza per thread. Una creazione duplicata restituirà `Error::DuplicateInstance`; la rigenerazione è consentita solo dopo il rilascio della prima istanza.

## Tipi di core

- `AnyDbInstance`: possiede un core Infra e `worker_core_cnt` core di lavoro; si occupa della selezione dei core, della propagazione ordinata della disattivazione CDC, della fatturazione e della coda di controllo.
- `SessionHandle`: handle SQL embedded `!Send` associato al Reactor corrente. Le istruzioni vengono eseguite tramite `anydb_parser -> anydb_plan -> anydb_exec`; le tabelle virtuali sono sintetizzate da `anydb_sysview`, mentre `EXPLAIN` è renderizzato da `anydb_gen`. Supporta JOIN multi-tabella, `WHERE`, aggregazioni, funzioni di finestra, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transazioni esplicite e parametri del protocollo esteso.
- `PgOrgAuth`: analisi del login e ammissione alle connessioni basata su `OrgPlane`, con instradamento nell'ordine TLS SNI, parametro `org`, `user@org`, tenant predefinito; impone inoltre, tramite `SYS_CONN_LEASE`, restrizioni sulle connessioni a livello di tenant/database/ruolo.
- `EmbedSqlSession`: implementa `SqlSessionSpi`, consentendo a `pg/server` di connettersi e operare direttamente tramite PG Wire.
- `EmbedReplBackend`: implementa `ReplBackend` definito in `pg/repl`; slot e watermark dello snapshot impiegano transazioni Percolator ottimistiche per un CAS (confronta-e-sostituisci) atomico, mentre il flusso di modifiche origina dal CDC dello stesso namespace di chiavi.
- `UsageFlushMsg`: frammento di fatturazione di tipo `Copy` inviato dai core di lavoro al core Infra tramite `hio::chan`.

## Flag di funzionalità

La funzionalità `pg` abilita l'intera catena di esecuzione SQL, il Tier-2, la ricerca full-text e le partizioni, e introduce dipendenze quali `sql/*`, `anydb_fts` e `anydb_partition`; `mariadb`, `oracle` e `valkey` attualmente registrano soltanto i rispettivi descrittori `EngineModuleSpi`, senza introdurre lo stack SQL.

Quando è richiesto solo un motore non PostgreSQL, utilizzare `--no-default-features --features valkey` (oppure `mariadb`, `oracle`): in tal caso lo strato embedded espone esclusivamente configurazioni, descrittori di modulo, metriche di runtime e frammenti di fatturazione, mentre i tipi SQL come `AnyDbInstance` e `EmbedSqlSession` non vengono compilati.

## Configurazione

`AnyDbConfig` copre namespace di chiavi, selezione dei core, memoria di lavoro, tuning di TiKV 9, compressione gRPC, cache AutoID, TLS, flush della fatturazione e segnaposto per lo storage a freddo. Se `pd_endpoint_li` è vuoto, viene impiegato un cluster simulato deterministico in-process; se non vuoto, si connette a PD, risolve o crea il namespace di chiavi, scopre i nodi di storage e instanzia un client TiKV reale.

`tls_mode_explicit` indica se la modalità è stata specificata esplicitamente dall'operatore: quando i certificati sono disponibili, solo la modalità dedotta viene promossa a `allow`, mentre un `disabled` esplicito resta invariato. `auto_create_keyspace` controlla se creare automaticamente il namespace di chiavi in caso di assenza.

Vincoli sulle chiavi:

- `default_org_timeout` funge da modello soltanto al momento della `CREATE ORG`; il valore predefinito `0` indica assenza di limite. In runtime non esiste un hard ceiling globale per il timeout.
- Il timeout di sessione è determinato dal valore minimo non nullo tra i livelli organizzazione, database, ruolo e sessione; `SET ... = 0` o un valore eccessivo non possono sovrascrivere un limite non nullo di un livello superiore.
- Valori predefiniti di `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` ha valore predefinito `None`.

## Semantica dell'esecuzione delle istruzioni

- `SimpleQuery` può contenere più istruzioni: `execute_simple` le esegue una alla volta secondo i confini forniti dal parser, restituisce l'output di ciascuna e si arresta al primo fallimento. Un errore all'interno di una transazione esplicita provoca il rollback della transazione corrente e la transizione allo stato `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mantengono la profondità dei savepoint entro la transazione corrente; il loro utilizzo al di fuori di una transazione restituisce `25P01`. `BEGIN ISOLATION LEVEL ...` avvia una transazione con il livello di isolamento richiesto; le deviazioni di scrittura nelle transazioni serializzabili vengono rifiutate al commit mediante validazione dei predicati e restituiscono `40001`.
- I Portal in sospeso vengono materializzati e tutte le righe vengono memorizzate in cache al primo `Execute`; le successive chiamate a `Execute` estraggono i risultati esclusivamente in base all'offset, senza rieseguire DML. Il timeout viene verificato prima del binding.
- Le CTE di modifica dati eseguono prima `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializzano le righe restituite come relazione `VALUES`, quindi eseguono l'istruzione principale; le CTE di modifica prive di `RETURNING` non sono supportate. In una transazione implicita, l'intera istruzione viene confermata nella stessa transazione.
- I cursor SQL vengono materializzati all'interno di una transazione tramite `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` supportano `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` e `BACKWARD`. `CLOSE` chiude un singolo cursore o tutti i cursori. I cursori non detenuti vengono chiusi al momento del commit o del rollback. `WITH HOLD` restituisce `0A000`.
- I timestamp delle istruzioni (come `now()` e `current_timestamp`) rimangono coerenti tra tutte le righe e le espressioni all'interno della stessa istruzione.
- Le operazioni DML senza `RETURNING` generano comunque `INSERT 0 N`, `UPDATE N` e `DELETE N` in base al numero effettivo di righe interessate.
- `ON CONFLICT DO UPDATE` sovrascrive le colonne della clausola `SET` solo con i valori della riga in conflitto. Sia le colonne di `EXCLUDED` che quelle della tabella di destinazione possono partecipare al calcolo delle espressioni. Quando è abilitata `anydb.on_conflict_defer_autoid`, vengono prima rilevati i conflitti su chiavi primarie e indici univoci, e solo successivamente viene assegnato l'AutoID. Un fallimento di scrittura annulla l'ultima assegnazione di AutoID. Un secondo innesco sullo stesso obiettivo di conflitto all'interno dello stesso comando restituisce `21000`. `DO UPDATE`, `DO SELECT` e `MERGE` riportano ciascuno i messaggi di errore nativi di PostgreSQL.

## Capacità secondarie

`SessionHandle` elabora un insieme di istruzioni estese prima del pianificatore:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` e `SELECT func()` senza parametri vengono compilati ed eseguiti da `anydb_plpgsql`. L'host corrente esegue solo il flusso di controllo, le assegnazioni, `RAISE` e le espressioni. Le SQL incorporate nel corpo della funzione restituiscono `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registrano i descrittori per `anydb_trigger`. Prima e dopo `INSERT`/`UPDATE`/`DELETE`, i trigger a livello di istruzione `BEFORE`/`AFTER` vengono attivati una volta per ogni evento. Il protocollo di interrogazione semplice e quello di interrogazione estesa condividono lo stesso percorso per i trigger. I trigger a livello di riga e quelli su tabelle di transizione richiedono ancora il supporto della pipeline per le righe da parte dell'esecutore.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` crea una directory `anydb_partition`. `partition_for(table, key)` restituisce la partizione fisica corrispondente.
- `to_tsvector(...) @@ to_tsquery(...)` viene valutato direttamente da `anydb_fts`. I parametri vengono separati in base alle virgole a livello superiore; le virgole all'interno delle stringhe non fungono da separatori. `LISTEN`/`UNLISTEN`/`NOTIFY` vengono distribuiti tramite la tabella di ascolto delle sessioni del motore. `take_notification_li()` recupera e consegna le notifiche. `NOTIFY` viene consegnato solo al momento del commit della transazione. Le voci in sospeso vengono scartate in caso di rollback o fallimento dell'istruzione. `rls_visible(table, cmd, ...)` utilizza `RlsPolicy`/`RlsPlan` per determinare la visibilità delle righe.

## Topologia e chiusura

`new()` seleziona un core tramite `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Se `pin_cpu_li` non è vuoto, viene utilizzato `Placement::PinList`. Se il binding della CPU viene rifiutato in un contenitore con restrizioni, il core selezionato viene mantenuto e viene registrato un avviso esplicito.

`run_topology()` avvia i reali `N + 1` thread binding tramite `hio::run_each`. All'interno di ciascun thread viene chiamata `pin_verify`. Il core Infra raccoglie i `CoreState` da tutti i core di lavoro, consegna gli endpoint di ricezione derivati da `ChangeWatcher` ai rispettivi core di lavoro, completa la suddivisione della fatturazione e avanza i punti di sicurezza per il GC nel cluster reale. Ogni core di lavoro costruisce il proprio motore ed esegue il ciclo di lavoro fornito dal chiamante.

Il core Infra gestisce in esclusiva la pipeline CDC della directory ordinata, il coordinamento del GC e la liquidazione delle fatture. I core di lavoro non condividono alcuno stato applicativo scrivibile. `CdcPipeline` proietta le modifiche confermate in voci compatte di `InvalidationKey`. `ChangeWatcher` distribuisce tali voci, in ordine di commit, ai gestori di invalidazione per directory, organizzazione, AutoID e partizioni di ciascun core di lavoro. Quando la coda circolare di un core di lavoro si riempie, gli aggiornamenti vengono aggregati in un'unica notifica di invalidazione completa, consegnata al ripristino senza alcuna perdita silenziosa. L'assembly a thread singolo incorporato condivide gli stessi endpoint di `ChangeWatcher` di `run_topology`.

Lo slot singleton è un flag atomico a livello di processo. La creazione di una seconda istanza nello stesso processo restituisce `Error::DuplicateInstance`. Una volta rilasciata la prima istanza, il flag viene rimosso. `shutdown()` interrompe la ricezione dei task e rilascia il flag, senza lasciare alcun handle residuo.
