# anydb_pg_net

Lo strato di accesso di rete di anydb: ogni core operativo di hio monitora in modo indipendente i socket TCP e Unix domain, completa la negoziazione di avvio di PostgreSQL e l'aggiornamento TLS, e fornisce flussi a frame riutilizzabili, instradamento dell'annullamento tra core e capacità di arresto elegante.

Runtime a singolo core basato su [hio](https://atomgit.com/net3/hio); nel percorso caldo non viene condiviso alcuno stato tra i thread. L'arresto è guidato dal monitoraggio dei segnali e da una diffusione di chiusura a buffer zero, senza polling periodico.

## Caratteristiche

- Ogni core monitora lo stesso indirizzo TCP tramite `bind_reused`; il kernel distribuisce le connessioni alle code dei singoli core. La stessa interfaccia supporta anche socket locali del tipo `/tmp/.s.PGSQL.<port>`.
- Il pacchetto di avvio accetta qualsiasi revisione secondaria della versione principale 3; le revisioni secondarie superiori a 3.2 vengono gestite tramite fallback dal server, che invierà `NegotiateProtocolVersion`. Il livello di trasporto non le rifiuta in anticipo.
- `SSLRequest` viene aggiornato in loco a [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); le connessioni condividono il pool di buffer `NetCore::shared_pool()` di tutti i core.
- Quando il primo byte è `0x16`, si tratta di TLS diretto (`sslnegotiation=direct`): si esegue prima un'ispezione (peek), mantenendo questi byte nella coda di ricezione del kernel; il livello TLS legge direttamente il ClientHello, senza concatenare prefissi né attendere `SSLRequest`.
- Abilitata la feature `tls` di `hio`, il traffico passa a kTLS: al completamento dell'handshake le chiavi di traffico vengono consegnate al kernel e lo stato TLS in user space viene azzerato; i `-EIO` segnalati dal kernel ai confini dei record (in corrispondenza del `close_notify` del peer) vengono normalizzati in un EOF pulito.
- `NetCfg::tls_mode` offre `Disabled`, `Allow` e `Require`: in assenza di certificati configurati, `Allow` degrada a `Disabled`, consentendo l'avvio senza certificati; per un `StartupMessage` in chiaro, `Require` restituisce lo SQLSTATE `28000`.
- I certificati TLS vengono sostituiti a caldo per core tramite `TlsAcceptorSlot`; SIGHUP innesca la rilettura dei file, mentre gli handshake in corso continuano a utilizzare il certificato precedente.
- `PgStream` prende in prestito un blocco da 4 KiB dal pool di buffer solo alla prima lettura; i frame ordinari non vengono copiati. Inattivo non mantiene alcun buffer di lettura o scrittura; l'attesa inattiva avvolge solo `AsyncReadable::readable()` e il timeout non annulla un `io.read` in corso.
- Sia le connessioni in chiaro che quelle kTLS possono essere disidratate in `IdleState` tramite `into_idle` e parcheggiate in `hio::idle::IdleTcpSet`; `from_idle` riprende le letture successive e, se nel buffer sono ancora presenti byte, restituisce `WouldBlock`. La prima lettura in chiaro passa attraverso `recv_managed()`.
- `CancelHub` instrada i `CancelReq` al core della sessione tramite `pid % core_cnt`; `CancelRegistry` memorizza solo un MAC a 16 byte con chiave, mentre `derive_cancel_secret` deriva la chiave in modo stateless da `pid`, generazione della connessione e versione del protocollo.
- `Shutdown` viene attivato da `watch_shutdown_with` e dalla diffusione di chiusura di `hio::chan`; `wait()` non utilizza intervalli di polling.
- Il client unifica la logica di connessione di `connect_tcp` (Happy Eyeballs v2) e `connect_uds`; `PgReplClient` fornisce una connessione di replica logica in uscita.

## Utilizzo

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Emette in eco ogni frame del protocollo dopo il pacchetto di avvio.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Quando non ci sono dati in attesa di lettura, scrivere immediatamente per evitare conferme ritardate.
    if conn.stream.buffered_in() == 0 {
      conn.flush().await?;
    }
  }
  conn.flush().await
}

#[hio::main]
async fn main() -> io::Result<()> {
  let listener = Listener::bind_tcp(
    current_net_core(),
    (Ipv4Addr::LOCALHOST, 5432),
    NetCfg::default(),
  )?;
  let stop = Shutdown::new();
  let _ = stop.arm();
  listener.serve(stop, async |conn| echo(conn).await).await?;
  Ok(())
}
```

Per un runtime multi-core, utilizzare `#[hio::main(core_cnt = 2, mode = "each")]`; ogni core esegue la stessa logica di binding per condividere l'indirizzo. Per un esempio completo, consultare `examples/echo.rs`.

## API

### Ascolto

- `Listener::bind_tcp`: effettua il binding TCP tramite `bind_reused`; più core possono bindare lo stesso indirizzo.
- `Listener::bind_uds`: effettua il binding di un socket Unix domain; `uds_path(port)` genera il percorso predefinito di PostgreSQL.
- `Listener::accept`: accetta una connessione e completa la negoziazione `SSLRequest`/TLS secondo necessità, restituendo `Incoming::Conn` o `Incoming::Cancel`.
- `Listener::serve`: elabora le sessioni in ordine; le sessioni concorrenti vengono tutte distribuite a `anydb_net::CoreServer`.
- `NetCfg`: configura il canale a frame, TLS, `TlsMode`, instradamento dell'annullamento, timeout di avvio e `TCP_NODELAY` (abilitato di default); `tcp_defer_accept`, `keep_alive` e `tcp_user_timeout` corrispondono rispettivamente a `TCP_DEFER_ACCEPT`, `TCP_KEEP*` e `TCP_USER_TIMEOUT`, tutti disabilitati di default: se il backend non supporta una determinata opzione, viene registrato solo un log di debug senza interrompere l'accettazione delle connessioni; `effective_tls_mode` riporta la politica effettivamente applicata.
- Il listener non imposta `SO_RCVBUF`/`SO_SNDBUF`; i buffer di ricezione e trasmissione sono regolati automaticamente dal kernel.

### Sessioni

- `Conn::read_startup`: legge il pacchetto di avvio.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O per frame con tipo.
- `PgStream::buffered_in`: numero di byte di richieste bufferizzati ma non ancora elaborati.
- `PgStream::pending_out`: numero di byte di risposta in attesa di essere svuotati.
- `Conn::into_idle` / `Conn::from_idle`: estrae e ripristina lo stato di una connessione inattiva; se nei buffer di invio o ricezione sono presenti dati residui, `PgStream::into_idle` restituisce `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: TLS in chiaro, misto e obbligatorio; `Require` rifiuta l'avvio in chiaro e lo mappa a `28000`.
- `TlsSource::pem` / `der`: origine del certificato, supporta file PEM o DER generati a runtime.
- `TlsAcceptorSlot::new` / `with_pool`: crea un accettore TLS per questo core, condividendo il pool di buffer.
- `TlsAcceptorSlot::reload` / `install`: ricarica o sostituisce i certificati.
- `TlsAcceptorSlot::arm_reload`: sostituzione a caldo automatica alla ricezione di SIGHUP.

### Annullamento e chiusura

- `CancelReq`: POD di dimensione fissa contenente pid, lunghezza della chiave e buffer per chiave di 256 byte; `new` valida 4–256 byte, `secret_slice` restituisce il prefisso valido.
- `CancelHub::new`: crea una casella di posta senza lock per ogni core.
- `CancelHub::pid_for` / `owner_of` / `route`: assegna, individua e instrada un `CancelReq` completo in base al pid; `route_u32` è compatibile con le vecchie chiamate a chiave nulla.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registra la sessione su questo core, con verifica a tempo costante; le voci memorizzano solo un MAC di 16 byte; `register_u32` è compatibile con le vecchie chiamate.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: deriva uno `CancelKey` senza stato a partire da `pid`, `conn_epoch` e versione del protocollo; le sessioni inattive non richiedono l'archiviazione della chiave.
- `is_ktls_close_notify`: rileva `EIO` al confine di un record kTLS.
- `serve_cancel`: elabora la richiesta di annullamento sul core in cui risiede la sessione; un fallimento della verifica non attiva `AbortToken`.
- `Shutdown`: clona il latch condiviso per SIGINT/SIGTERM e la notifica di chiusura; `wait` blocca in modo event-driven, `trigger` attiva manualmente.

### Client

- `connect_tcp`: Happy Eyeballs v2, prima risolve il nome host per supportare lo stack doppio, poi stabilisce le connessioni in modo intercalato.
- `connect_uds`: si connette a un socket locale.
- `dial`: selezione uniforme basata su `Endpoint`.
- `ReplCfg`, `PgReplClient`: avvia con `replication=database`, autenticazione SCRAM-SHA-256, TLS in user space opzionale (senza estrazione di chiavi); `start_replication` invia `START_REPLICATION` e consuma fino a `CopyBothResponse`, poi scambia `XLogData`, `PrimaryKeepalive` e `StandbyStatusUpdate`; `stream_mut` consente ad altri comandi di replica di riutilizzare lo stesso canale di frame.

## Punti salienti del design

I buffer di lettura vengono noleggiati da `BufPool`: il primo blocco è fisso a 4 KiB e, se il frame arriva entro una o due letture, viene preso in prestito direttamente, senza copia frame per frame. I frame che superano il limite del pool di 64 KiB passano a un buffer heap, la cui capacità raddoppia rispetto alla dimensione corrente; la complessità ammortizzata delle letture è O(n). Una volta consumato, un buffer che supera 4 blocchi di lettura viene rilasciato. I buffer di scrittura vengono restituiti subito dopo il flush; le connessioni inattive non mantengono alcun buffer in user space.

Le scritture vengono elaborate in batch per frame. Quando il batch supera la capacità del primo segmento, viene allocato un secondo segmento invece di copiare l'intero primo segmento in un buffer più grande. L'operazione di flush affida entrambi i segmenti a un singolo `writev` tramite `hio_buf::IoPair`, per cui le risposte in pipeline richiedono solitamente una sola chiamata di sistema.

La configurazione TLS è gestita da rustls tramite `Arc` — è l'unico confine di condivisione in questo crate. Una volta stabilita la connessione, ogni core conserva solo `Rc<TlsAcceptor>` e `Rc<BufPool>`.

Le richieste di annullamento possono arrivare su qualsiasi core; `CancelHub` seleziona la casella di posta basandosi unicamente sul pid, senza introdurre alcun lock. Il core di destinazione verifica il MAC di 16 byte o la chiave derivata mediante un confronto a tempo costante e, solo in caso di esito positivo, notifica la sessione tramite l'`AbortSource` di quel core.

TLS diretto utilizza `MSG_PEEK` per sondare un singolo byte senza consumare la coda di ricezione; handshake, autenticazione e frame di replica condividono lo stesso `PgStream` e il pool di buffer per core.
