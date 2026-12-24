# anydb_pg_server

La macchina a stati delle sessioni PostgreSQL 19 di anydb: autenticazione e login, smistamento dei protocolli SQL e di replica, cinque tipi di timeout e sospensione delle connessioni inattive.

## Quali problemi risolve

`pg/net` si occupa esclusivamente della trasmissione e ricezione di byte e dell'handshake TLS; il motore espone soltanto le interfacce SQL e di replica, e tra i due manca ancora uno strato di macchina a stati del protocollo. Questo crate colma tale lacuna: analizza `StartupMessage` in una richiesta di accesso, completa l'autenticazione SCRAM-SHA-256 tramite il routing dell'organizzazione, quindi instrada i messaggi successivi, in base alla sintassi, a `SqlSessionSpi` o `ReplHandlerSpi`.

La sessione rimane sempre sul core `hio` che ha accettato la connessione. Durante l'esecuzione non vi sono lock inter-core, variabili atomiche né stati di sessione condivisi; le connessioni inattive non conservano nemmeno task o timer.

## Architettura

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadati di organizzazione, database e ruolo
      |
      +-- SqlSessionSpi      query semplici, query estese, esecuzione e rollback
      +-- ReplHandlerSpi     comandi replication=database e flussi CopyBoth
```

`Server<S, R, A>` è parametrizzato su tre SPI generici: `S` esegue SQL, `R` gestisce la replica, `A` analizza i metadati di login e verifica le quote di connessione. Inoltre, `SessionOpenSpi` crea le istanze di `S` e `R` dopo il completamento dell'autenticazione.

`Server::stat()` restituisce lo `ServerStat` del core corrente; al suo interno, `active()` indica il numero di sessioni registrate e `idle()` il numero di connessioni sospese. Entrambi sono contatori `Cell` e possono essere letti direttamente dal componente di gestione sullo stesso reactor.

## Arresto elegante

Una volta attivato `stop`, il task di accettazione termina. `Server::run` procede in sequenza:

1. preleva ciascuna connessione dalla tabella delle connessioni inattive, invia `FATAL 57P01` (`terminating connection due to administrator command`), quindi chiude e rilascia lo slot;
2. attende, per la durata di `ServerCfg::shutdown_grace` (di default 30 secondi), che le sessioni attive completino le proprie operazioni;
3. al termine del timeout, chiama `CancelRegistry::abort_all` sulle sessioni ancora registrate, affinché i motori di esecuzione effettuino il rollback;
4. le sessioni, quando attendono tra due frame, monitorano anche il token di interruzione; pertanto, l'arresto o la cancellazione possono risvegliare la lettura e far eseguire prima il rollback. Le sessioni ancora bloccate vengono quindi interrotte tramite il gestore del task, garantendo che l'arresto non attenda all'infinito.

## Utilizzo

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Costruire una volta per ogni core; CancelCfg è opzionale e serve per i CancelRequest inter-core.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_org: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // Il listener viene associato dal chiamante tramite la configurazione di net; vedere examples e i test di integrazione.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` trasforma `Disabled` in "nessun certificato, risposta `N` a `SSLRequest`"; per `Require`, invece, posticipa il rifiuto alla fase del pacchetto di avvio, consentendo di restituire `28000` al client anziché interrompere direttamente la connessione.

## Avvio e login

`StartupMessage` supporta `user`, `database`, `options`, `org` e `replication=database`.

La versione principale deve essere 3; se la versione secondaria è superiore a 3.2, si effettua un fallback a 3.2 e si invia preventivamente `NegotiateProtocolVersion`. Anche i parametri di avvio sconosciuti che iniziano con `_pq_.` vengono restituiti tramite questo messaggio, consentendo al client di determinare quali estensioni di protocollo non sono state accettate.

Le fonti dell'organizzazione vengono risolte secondo la seguente priorità:

1. il `<org>.domain` estratto da SNI TLS;
2. `options -c org=...` o `-c anydb.org=...`;
3. il nome di ruolo composito `<role>@<org>`;
4. l'organizzazione predefinita in caso di singola organizzazione o di configurazione per deployment embedded.

`EngineAuthSpi` restituisce, in base a `(org_id, name)`, i ruoli, i database e i limiti di timeout isolati per organizzazione; successivamente verifica `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` e, in caso di superamento, restituisce `53300`.

L'autenticazione utilizza sempre SCRAM-SHA-256; il verifier proviene da `OrgRole.credential` del ruolo. Se `rolvaliduntil` del ruolo (`OrgRole.valid_until_us`) è scaduto, il collegamento viene rifiutato con `28P01`; il client non può quindi distinguere tra password errata e credenziali scadute. In caso di successo, seguendo l'ordine di PG 19, vengono inviati `server_version=19.0`, `server_version_num=190000`, la codifica, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` e `is_superuser`, seguiti da `BackendKeyData` e dal primo `ReadyForQuery`.

`SessionIdentity` viene scritto una sola volta durante l'autenticazione e condiviso, tramite `Rc<SessionIdentity>`, tra le sessioni attive e quelle sospese; il nome del database in esso contenuto è un nome nudo, coerente con `pg_database.datname` presente nella directory.

## Protocollo delle query

Le query semplici vengono suddivise in base ai punti e virgola a livello superiore, utilizzando il lessicalizzatore di `anydb_parser`; pertanto, i punti e virgola contenuti in virgolette, riferimenti $, commenti o stringhe con escape non vengono erroneamente interpretati come separatori. Un errore in una singola istruzione interrompe l'esecuzione delle istruzioni successive.

Le query estese supportano `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` e `Sync`. In caso di errore, i pacchetti vengono ignorati fino a `Sync`; quando `Execute` raggiunge `max_row`, viene restituito `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` restituisce `25001` al di fuori di un blocco di transazione; all'interno di una transazione, delega al motore di esecuzione l'associazione dello snapshot all'intero cluster.

## Smistamento della replica

La connessione `replication=database` non viene interamente trasferita allo strato di replica. Ogni frammento di query semplice viene prima verificato per stabilire se si tratta di un comando di replica: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` e altri entrano in `ReplHandlerSpi`, il resto rimane SQL. La stessa connessione può eseguire in sequenza `BEGIN`, `COPY ... TO STDOUT` e `START_REPLICATION`, adattandosi a `CreateSubscription` e tablesync di PG 19.

Lo stream restituito da `START_REPLICATION` è codificato secondo `CopyBothResponse`, `CopyData`, `CopyDone` e `CommandComplete`, leggendo contemporaneamente i `StandbyStatusUpdate` inviati dal lato subscription.

## Timeout

Tutti e cinque i GUC sono calcolati da `EffectiveTimeout::resolve(session, org, database, role)`, che per ogni livello prende il valore minimo non nullo. `0` indica soltanto che quel livello non è configurato e non può disattivare il limite imposto dai livelli superiori; non esiste un tetto massimo globale e rigido in fase di esecuzione.

| GUC | SQLSTATE | Livello |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, cronometrato solo durante l'effettiva attesa di lock; in caso di scadenza simultanea con l'istruzione, ha la priorità |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Timeout, annullamento e disconnessione attivano prima `AbortToken`, quindi chiamano `abort_and_rollback()` per rilasciare i lock pessimistici e le transazioni non confermate.

I limiti di organizzazione, database e ruolo vengono scritti in fase di accesso in un `SessionIdentity` immutabile; ogni volta che viene eseguito un `SET`, i valori vengono ricalcolati in base a tali limiti. Una connessione autenticata che deve rilevare limiti dei metadati eventualmente ridotti successivamente richiede un nuovo accesso.

La sessione espone anche `anydb.on_conflict_defer_autoid` (predefinito `on`), gestito direttamente da `SET`, `SHOW` e `RESET`.

## Connessioni inattive

La sessione viene disidratata quando è in stato `ReadyForQuery('I')` e i buffer di lettura/scrittura sono vuoti:

- il socket, insieme a un compatto `PgIdleSession`, viene parcheggiato in `anydb_net::IdleConnPool`; questa struttura ha un limite di 112 byte, le informazioni di autenticazione sono condivise tramite `Rc<SessionIdentity>`, l'identità non viene copiata;
- le connessioni parcheggiate non conservano task dell'esecutore, timer o registrazioni di annullamento attive; in `IdleCancel` vengono mantenuti solo la sorgente dell'aborto e una chiave a lunghezza fissa;
- `GucDelta` e `PrepTable` sono gestiti su richiesta tramite `Box`; in deep sleep vengono serializzati in `DehydratedOverlay` e decodificati al ripristino;
- una scansione grossolana ogni secondo esegue `idle_session_timeout`; in caso di corrispondenza, la connessione viene recuperata e viene inviato `FATAL 57P05`;
- quando la connessione torna leggibile, viene prelevata dalla collezione di inattive, viene riaperto l'esecutore, vengono ripristinati i GUC e le istruzioni preparate con nome, quindi si riprende l'elaborazione dei messaggi. I percorsi di recupero e chiusura seguono la `StreamCfg` del listener, senza tornare alla configurazione predefinita.

per i socket locali non esiste un percorso di parcheggio; di conseguenza `ServerCfg.idle_park` è disattivato automaticamente e le sessioni rimangono attive.

## Annullamento

Le connessioni attive conservano in `CancelRegistry` un MAC a lunghezza fissa della chiave. Il protocollo 3.0 utilizza una chiave a 4 byte, il protocollo 3.2 una chiave derivata a 16 byte; la verifica avviene sempre in tempo costante.

Le connessioni inattive non conservano voci in `CancelRegistry`, ma solo una voce di parcheggio contenente la sorgente dell'aborto e una chiave a lunghezza fissa: all'arrivo di un `CancelRequest`, la chiave viene ricalcolata e confrontata in base a `pid`, `conn_epoch` e versione del protocollo. L'annullamento viene inoltrato tramite `CancelHub` al core di appartenenza della connessione, risvegliando l'istruzione in attesa; le connessioni parcheggiate ricevono `57014` alla scansione successiva e vengono chiuse.

## Sicurezza della trasmissione

- `Disabled`: nessun certificato; a `SSLRequest` si risponde `N` e si accetta il testo in chiaro.
- `Allow`: lo stesso listener accetta simultaneamente testo in chiaro e TLS, supportando l'avvio con `0x16` per il TLS diretto di PG 17 e l'offloading TLS a livello di kernel.
- `Require`: l'avvio in chiaro restituisce `28000`; anche `require_tls` dell'organizzazione restituisce `28000`.

SNI viene fornito dal componente che integra il trasporto durante `serve_conn`. Il listener attuale di `pg/net` non espone SNI; in produzione il punto di ingresso utilizza l'organizzazione predefinita oppure completa il routing tramite `options`/nomi di ruolo compositi; in fase di test SNI viene passato direttamente per sovrascrivere la priorità.

## Test

I test di integrazione utilizzano connessioni TCP e TLS reali in loopback e implementano esecutori simulati per tre SPI:

- avvio, picchi di parametri, `user@org`, `options`, SNI, SCRAM e `28P01`;
- arresto al primo errore in istruzioni multiple, campi completi di `ErrorResponse`, stato `'E'` della query estesa e ripristino tramite `Sync`, `PortalSuspended`;
- mescolanza di SQL e comandi di replica sulla stessa connessione con `replication=database`;
- i cinque timeout, i limiti organizzativi e l'elusione dello zero, chiusura FATAL;
- i due percorsi per `CancelRequest`, attivo e parcheggiato, chiave errata, 3.0 e 3.2;
- parcheggio/recupero in `IdleTcpSet`, ripristino di GUC e istruzioni preparate, serializzazione della pagina di deep sleep;
- upgrade TLS, TLS diretto e risposta `N` per `Disabled`.

Esecuzione:

```text
cargo nextest run -p anydb_pg_server
```
