# anydbd

`anydbd` è il daemon di servizio di anydb: lega i listener di PostgreSQL a `N` core di lavoro, affida a un core Infra dedicato il CDC del catalogo, la GC e la fatturazione, e fornisce contestualmente l'endpoint di gestione Prometheus.

È pensato per scenari in cui è necessario eseguire servizi compatibili con PostgreSQL per più organizzazioni su una singola macchina o all'interno di un container. Ogni core di lavoro è associato al proprio listener `SO_REUSEPORT`, senza schedulazione centrale; ogni sessione appartiene a un solo core.

Avvio del cluster reale tramite `server::run_topology`: `anydb::run_topology` crea una topologia di binding `N + 1` (core Infra + core di lavoro), in cui ogni core di lavoro è associato al proprio listener; il primo core di lavoro gestisce anche il lato amministrativo.

Quando si abilitano simultaneamente più funzionalità di motore, oltre a legare il listener PostgreSQL, lo stesso core di lavoro lega anche le porte predefinite degli altri motori secondo i descrittori `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`); tutti i protocolli condividono lo stesso event loop `hio`. La gestione dei protocolli dei motori non-PostgreSQL viene integrata successivamente dai rispettivi crate di servizio; l'assemblaggio attuale si occupa del listening, del numero di core di lavoro e dello spegnimento elegante.

La funzionalità `pg` abilita simultaneamente il servizio Wire e l'endpoint di gestione; quando si abilitano solo `mariadb`, `oracle` o `valkey`, `serve` lega únicamente la porta predefinita del motore corrispondente e l'endpoint di gestione non è disponibile. Ciascuna singola funzionalità è compilabile indipendentemente, senza trascinare stack di protocolli irrilevanti.

## Gestione delle organizzazioni e gruppi di calcolo

In una distribuzione dedicata, è possibile impostare `ANYDB_VALKEY_PLANE=sys` per abilitare la directory delle organizzazioni, oppure `usage` per abilitare la consultazione del consumo della propria organizzazione. Le due funzionalità vengono distribuite separatamente, utilizzando spazi di chiavi e credenziali indipendenti. All'avvio è obbligatorio fornire `ANYDB_VALKEY_PASSWORD`. Se non viene specificato alcun scopo, i listener ordinari non forniscono questi comandi. `SELECT` non consente di cambiare scopo. Per i dettagli, consultare [Interfaccia amministrativa](https://atomgit.com/anydb/anydb/tree/main/app/admin/api).

Lo stato di disattivazione delle organizzazioni è conservato nello spazio di chiavi di sistema. Quando le directory di PostgreSQL e quelle di sistema sono separate, i nodi di lavoro si iscrivono inoltre ai metadati delle organizzazioni e ripristinano le iscrizioni secondo il proprio progresso. Valkey riutilizza il flusso di modifiche del sistema. Dopo l'invio della disattivazione, ogni nodo chiude le vecchie connessioni solo dopo aver ricevuto la notifica. Gli account amministrativi e di lettura dei consumi distribuiti separatamente devono essere privati dei privilegi in modo distinto.

La prototipazione utilizza nuovi formati per le registrazioni delle organizzazioni e dei database. Durante il passaggio di versione, si utilizza uno spazio di chiavi vuoto per inizializzare nuovamente i gruppi di calcolo e i permessi degli account. Il servizio non migra automaticamente i dati esistenti.

Impostando contemporaneamente `ANYDB_POLICY_SOCKET` e `ANYDB_POLICY_PASSWORD`, i core di lavoro di PostgreSQL e Valkey possono leggere la libreria amministrativa tramite socket locali. Prima abilitare l'account di sola lettura del servizio con `anydb_admin::AdminExt::set_policy_password`. La mancanza o il valore vuoto di una delle variabili genera un errore. Se nessuna delle due è impostata, si utilizza il gruppo predefinito locale, con un limite di tempo CPU di 1 secondo per singola richiesta.

Ogni core di lavoro gestisce la cache per organizzazione e per utente associato, con un tempo di scadenza. Per gli utenti non associati, il gruppo di sola lettura è 1. La piattaforma configura l'hash `group` tramite numeri di gruppo; gli account organizzativi sono di sola lettura. Al primo accesso, le richieste concorrenti vengono fuse; in caso di hit nella cache, non è necessario attendere la libreria amministrativa. Per gli utenti attivi, il riempimento della cache dopo 2,5 secondi attiva un aggiornamento in background; dopo 5 secondi è obbligatorio ottenere un valore nuovo. Gli utenti inattivi non attivano il polling.

La lettura dei gruppi prevede un'attesa in coda massima di 2 secondi, non conteggiata nel tempo CPU del servizio. In assenza di una policy valida, l'esecuzione viene rifiutata e PostgreSQL annulla le transazioni aperte. Le richieste già avviate continuano a utilizzare il budget originario. La configurazione dei gruppi non modifica i permessi della libreria né i consumi storici.

## Plugin personalizzati

`ServerApp` carica di default tutte le estensioni integrate abilitate dalle funzionalità correnti e consente di sovrapporvi estensioni personalizzate. I plugin senza stato vengono installati automaticamente all'avvio tramite `with_auto_plugin`, mentre `with_plugin` si limita a registrare l'estensione e attende il `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Esempio di estensione personalizzata")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Per i plugin che mantengono stato interno al core (es. `Rc`, `Cell`) si usano `with_plugin_factory` o `with_auto_plugin_factory`: la closure della fabbrica viene trasferita tra i core, mentre l'istanza del plugin non richiede `Send` e viene ricostruita da ciascun core di lavoro:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Un esempio completo è in `examples/custom_plugin.rs`.

Le estensioni integrate non necessarie possono essere tagliate in `Cargo.toml`, mantenendo al contempo le funzionalità di motore richieste:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Vengono compilate soltanto quelle tra `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` e `hstore` che si sceglie di abilitare; le estensioni non abilitate e le loro dipendenze non finiscono nel binario.

## Compilazione ed esecuzione

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Avviare prima PD e TiKV. Specificare l'indirizzo di PD tramite `--pd-endpoint-li` o il file di configurazione. Il servizio risolve lo spazio di chiavi tramite PD e si connette a TiKV; al primo creation dello spazio di chiavi è necessario abilitare `--auto-create-keyspace`.

Per arrestare il processo, usare `SIGTERM` o `SIGINT`: il servizio smette di accettare nuove connessioni e le connessioni inattive vengono chiuse dopo aver ricevuto `FATAL 57P01`; le sessioni ancora attive attendono al massimo `--shutdown-grace-ms`, dopodiché vengono annullate tramite token di interruzione e liberate.

Il valore `anydb_conn{state="active"|"idle"}` di `/metrics` è letto da ciascun `ServerStat` e riflette il numero corrente di sessioni attive e connessioni in attesa, non il conteggio delle istruzioni eseguite.

### Costruzione per il debug

Nell'area di lavoro, le costruzioni per lo sviluppo e i test di `anydb_srv` abilitano l'ottimizzazione di primo livello, conservando gli assertion di debug e lo stack unwinding delle eccezioni. Ciò riduce la tabella di espansione dello stack nelle costruzioni full-protocol, evitando di superare l'intervallo di offset del formato compatto di unwind di macOS.

È possibile costruire il server con `cargo build -p anydb_srv --all-features --bin anydbd`, quindi eseguire `size -m target/debug/anydbd` per visualizzare la dimensione di `__eh_frame`.

## Riga di comando

- `--config <PATH>`: legge il file di configurazione `.nt`.
- `--keyspace <NAME>`: nome del keyspace per l'API v2, predefinito `anydb`.
- `--keyspace-id <24-BIT>`: identificatore esplicito del keyspace.
- `--auto-create-keyspace <true|false>`: se il keyspace non esiste, lo crea tramite l'API v2 di PD; abilitato di default, un `false` esplicito sovrascrive il valore predefinito.
- `--worker-core-cnt <N>`: numero di core di lavoro SQL; è presente inoltre 1 core Infra.
- `--pin-cpu-li <0,2,4>`: elenco esplicito di CPU per il binding.
- `--default-org-timeout <MS>`: modello per il periodo di creazione di `CREATE ORG`; il valore predefinito `0` indica nessun limite.
- `--tls-mode <disabled|allow|require>`: modalità di sicurezza del trasporto; un `disabled` esplicito non viene riscritto in `allow` dalla presenza della coppia di certificati.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: certificato e chiave privata del server.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: indirici di listening per il traffico non cifrato e per TLS su porta separata; entrambi sono attivi contemporaneamente.
- `--admin-listen <ADDR>`: indirizzo dell'endpoint di gestione, predefinito `127.0.0.1:9187`.
- `--pg-port <PORT>`: porta da inserire nel nome del file del socket locale.
- `--uds-dir <DIR>`: directory per i socket locali; se impostata, ascolta inoltre su `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: periodo di grazia per lo spegnimento, predefinito `30000`.
- `--grpc-compression <none|gzip>` e `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: compressione gRPC di TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: cache di AutoID.
- `--pd-endpoint-li <A,B>`: indirizzi PD separati da virgola.

La priorità è fissata come segue: riga di comando > file `.nt` > valori predefiniti integrati.

## File di configurazione

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

Sia `autoid.max_entries` che `autoid.max_entry` sono utilizzabili; i due sono equivalenti.

`default_org_timeout` influenza solo il modello di creazione di `CREATE ORG` quando non viene specificato esplicitamente un limite; non costituisce un tetto massimo rigido durante l'esecuzione.

## Scrittura batch dei consumi

`usage.flush_interval_ms` controlla l'intervallo con cui il background scrive i consumi su TiKV; il valore predefinito è 60 secondi. Le query verificano in tempo reale i limiti CPU per gruppo di calcolo. Le due configurazioni sono indipendenti.

La libreria di servizio aggrega i nanosecondi CPU dei thread per numero di utente stabile; gli utenti non identificati sono raggruppati in una colonna separata. L'archiviazione viene calcolata in base alla variazione netta locale di ciascun processo; ogni minuto si verifica se l'aumento o la diminuzione ha raggiunto 128 MB, mentre il saldo residuo viene inviato all'inizio dell'ora UTC. La directory delle organizzazioni e la libreria dedicata alla consultazione dei consumi non sono collegate alla coda di fatturazione. Le statistiche diagnostiche mostrate dal lato amministrativo in base al ruolo non vengono più scritte nella libreria di fatturazione.

Lo stesso collettore unisce gli incrementi delle varie organizzazioni e inizia a contare dal momento in cui riceve il primo dato. Le query continue non posticipano l'invio. Inattivo, il servizio non scrive i consumi nel database; per ogni motore e ogni nodo, il progresso dell'invio viene aggiornato solo all'inizio dell'ora. Quando le voci in attesa raggiungono la metà della capacità, durante un refresh esplicito o a uno spegnimento normale, si tenta un invio anticipato. Ogni refresh viene suddiviso in blocchi per spazio di chiavi; in caso di fallimento, si ritenta utilizzando lo stesso numero di batch.

Un servizio PostgreSQL con un singolo event loop raccoglie gli incrementi ogni 10 secondi insieme al heartbeat e verifica se è scaduto il limite. Con la configurazione predefinita, un incremento appena perso al heartbeat potrebbe dover attendere circa 70 secondi prima di iniziare a essere scritto. I servizi multicore risvegliano il collettore non appena ricevono un incremento.

Durante lo spegnimento di un PostgreSQL multicore, si attende che i core di lavoro completino le operazioni e ricevano gli incrementi residui. Valkey attende la registrazione del lato di scrittura prima di avviare i listener di servizio; durante uno spegnimento normale, attende al massimo 1 secondo per svuotare la coda. In caso di timeout, tenta comunque di inviare i dati ricevuti e mantiene lo stato di mancata segnalazione. Un'uscita anomala del processo può far perdere gli incrementi non ancora inviati. Ridurre l'intervallo diminuisce la finestra di rischio in condizioni normali, ma aumenta anche il numero di scritture.

## Pubblicazione dei consumi per database

Un backend attendibile chiama `server::ledger::publish_database`, passando lo storage dei consumi dello spazio di chiavi di servizio, la connessione alla libreria di fatturazione, la ricevuta di apertura del database verificata tramite directory e `end_hour`. Ogni database viene elaborato da un'unica task di pubblicazione in ordine cronologico. Le query ordinarie non si connettono alla libreria di fatturazione.

- `end_hour` indica l'ora di fine esclusa dalle statistiche. I dati vengono accumulati per mese solare UTC; lo zero dell'uno del mese successivo viene utilizzato per la chiusura del mese precedente.
- Il progresso dei nodi viene letto automaticamente da uno snapshot TiKV del motore di servizio. I nodi in fase di registrazione, attivi e quelli che non hanno effettuato segnalazione partecipano tutti alla verifica. La pubblicazione viene rifiutata se l'ora di scadenza della richiesta supera il tempo di conferma del nodo più lento. Per l'indagine, utilizzare `TiKvUsageStore::source_progress`. La pianificazione automatica in background e la correzione delle mancanze di segnalazione devono ancora essere integrate.
- Anche gli utenti predefiniti inattivi mantengono un valore pari a zero. I consumi non assegnati sono raggruppati in una colonna separata con numero utente zero. L'aggregazione e i dettagli dell'intero database provengono dalla stessa lettura, pertanto non possono essere conteggiati due volte. In caso di fallimento della pubblicazione, si tenta prima di nuovo lo stesso batch.

Eseguire `./app/admin/test.sh --ledger` nella directory radice del repository. Sono richiesti l'immagine Docker di test, `valkey-server` e `valkey-cli`. È possibile specificare il percorso del programma tramite `VALKEY_SERVER`. Lo script avvia istanze temporanee di TiKV e Valkey, verifica il replay a due nodi, la capacità intermensile, il rifiuto per report mancanti e le query in sola lettura, poi esegue la pulizia all'uscita. Specificando `ANYDB_TEST_PD` si riutilizza un cluster di test esterno e vi si conservano i dati di test.

## Verifica del riciclo in background di Valkey

Eseguire `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` per verificare che, dopo il riavvio, le attività arretrate vengano svuotate, che ogni ciclo possa riprendere immediatamente dopo aver raggiunto il limite e che, in inattività, lo scanning venga interrotto. I dati su scala ridotta vengono eliminati chiave per chiave; quelli su scala estesa possono essere recuperati in blocco. Il test deve ispezionare la coda degli elementi da riciclare: non è possibile dedurre il numero di operazioni elaborate né lo spazio di archiviazione consumato dal conteggio delle eliminazioni a livello di segmento.

## Interfaccia di gestione

- `GET /healthz`: verifica di readiness, restituisce `ok`.
- `GET /livez`: verifica di liveness, restituisce `ok`.
- `GET /metrics`: dati in formato testo Prometheus, comprendenti numero di connessioni, latenza TSO, `slow_score` di TiKV, latenza CDC, scaricamento per la fatturazione, rollback di paging/bucket, risoluzione dei lock, ritentativi di Region e latenza di replica. Il numero di connessioni e il conteggio delle richieste provengono dai contatori in tempo reale dei core di lavoro e cambiano immediatamente dopo la query.

Ciascuna connessione all'interfaccia di gestione viene gestita in un task indipendente; la lettura dell'intestazione della richiesta ha un timeout e il grado di parallelismo è limitato. Client lenti non bloccano `/metrics`, `/healthz` o `/livez`.

## Rete e kernel

Il listener abilita `SO_REUSEPORT` e `TCP_DEFER_ACCEPT` e imposta sulle connessioni keep-alive e un `TCP_USER_TIMEOUT` best-effort. Si affida esclusivamente all'autoregolazione tramite i sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, senza forzare `SO_RCVBUF`, per evitare di disattivare la regolazione automatica della finestra di ricezione.
