# anydb_pg_net

Livello di accesso di rete di anydb: ogni core di lavoro hio ascolta in modo indipendente socket TCP e Unix domain, completa la negoziazione di avvio PostgreSQL e l'upgrade TLS, e fornisce flussi di framing riutilizzabili, instradamento di cancellazione cross-core e arresto elegante.

Runtime single-core basato su [hio](https://atomgit.com/net3/hio): il percorso critico non condivide stato tra thread. L'arresto è guidato da un signal watch e da una broadcast di chiusura a buffer zero, senza polling periodico.

## Caratteristiche

- Ogni core usa `bind_reused` per ascoltare lo stesso indirizzo TCP; il kernel distribuisce le connessioni tra le code dei vari core. La medesima interfaccia supporta anche socket locali nella forma `/tmp/.s.PGSQL.<port>`.
- Il pacchetto di avvio accetta qualsiasi revisione minore della versione maggiore 3; le revisioni minori superiori a 3.2 vengono delegate al server che esegue il fallback e invia `NegotiateProtocolVersion`, senza che il livello di trasporto le rifiuti in anticipo.
- `SSLRequest` viene aggiornato in loco a [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); la connessione condivide il pool di buffer `NetCore::shared_pool()` del proprio core.
- Se il primo byte è `0x16`, si applica il trattamento TLS diretto (`sslnegotiation=direct`): si esegue prima un peek, i byte rimangono nella coda di ricezione del kernel, e il livello TLS legge direttamente il ClientHello senza dover concatenare un prefisso né attendere `SSLRequest`.
- Con la feature `tls` di `hio` abilitata, si passa a kTLS: al completamento dell'handshake le chiavi del traffico vengono passate al kernel e lo stato TLS in user space viene azzerato; i `-EIO` segnalati dal kernel ai confini dei record (in caso di `close_notify` del peer) vengono normalizzati in EOF regolare.
- `NetCfg::tls_mode` offre `Disabled`, `Allow` e `Require`: in assenza di certificati configurati, `Allow` degrada a `Disabled`, consentendo l'avvio senza certificati; `Require` restituisce SQLSTATE `28000` per un `StartupMessage` in chiaro.
- I certificati TLS vengono sostituiti a caldo su un singolo core tramite `TlsAcceptorSlot`; SIGHUP attiva la riletura dei file, mentre gli handshake in corso continuano a usare il certificato precedente.
- `PgStream` noleggia un blocco da 4 KiB dal pool di buffer solo al primo read; i frame normali non vengono copiati. In stato inattivo non detiene buffer di lettura o scrittura; l'attesa inattiva avvolge solo `AsyncReadable::readable()`, e il timeout non annulla un `io.read` in corso.
- Le connessioni in chiaro e kTLS possono essere disidratate in `IdleState` tramite `into_idle` e parcheggiate in `hio::idle::IdleTcpSet`; `from_idle` riprende le letture successive, restituendo `WouldBlock` se sono ancora presenti byte in buffer. La prima lettura su una connessione in chiaro passa attraverso `recv_managed()`.
- `CancelHub` instrada i `CancelReq` al core della sessione in base a `pid % core_cnt`; `CancelRegistry` conserva solo un keyed MAC da 16 byte, e `derive_cancel_secret` può derivare in modo stateless la chiave in base a `pid`, generazione della connessione e versione del protocollo.
- `Shutdown` viene risvegliato da `watch_shutdown_with` e dalla broadcast di chiusura di `hio::chan`; `wait()` non imposta alcun intervallo di polling.
- Il client effettua la dial in modo unificato tramite `connect_tcp` (Happy Eyeballs v2) e `connect_uds`; `PgReplClient` fornisce connessioni di replica logica in uscita.

## Utilizzo

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Ecosse ogni frame del protocollo dopo il pacchetto di avvio.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Se non ci sono richieste in attesa di lettura, scrive subito indietro per evitare ritardi nell'ACK.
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

In un runtime multi-core si usa `#[hio::main(core_cnt = 2, mode = "each")]`; ogni core esegue lo stesso blocco di logica di binding per riutilizzare l'indirizzo. Per un esempio completo, vedere `examples/echo.rs`.

## Interfacce

### Ascolto

- `Listener::bind_tcp`: binding TCP con `bind_reused`; più core possono bindare lo stesso indirizzo.
- `Listener::bind_uds`: binding su un socket Unix domain; `uds_path(port)` restituisce il percorso predefinito di PostgreSQL.
- `Listener::accept`: accetta una connessione e, se necessario, completa la negoziazione `SSLRequest`/TLS, restituendo `Incoming::Conn` oppure `Incoming::Cancel`.
- `Listener::serve`: gestisce inline ogni sessione; le sessioni concorrenti vengono delegate in modo unificato a `anydb_net::CoreServer`.
- `NetCfg`: configura il canale dei frame, TLS, `TlsMode`, l'instradamento della cancellazione, il timeout di avvio e `TCP_NODELAY` (abilitato di default); `tcp_defer_accept`, `keep_alive` e `tcp_user_timeout` mappano rispettivamente su `TCP_DEFER_ACCEPT`, `TCP_KEEP*` e `TCP_USER_TIMEOUT`, disabilitati di default; se il backend non supporta un'opzione, viene registrato solo un log di debug senza interrompere l'accettazione; `effective_tls_mode` indica la policy effettivamente applicata.
- L'ascolto non imposta `SO_RCVBUF`/`SO_SNDBUF`, delegando al kernel l'ottimizzazione automatica dei buffer di ricezione e trasmissione.

### Sessioni

- `Conn::read_startup`: legge il pacchetto di avvio.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: lettura e scrittura di frame tipizzati.
- `PgStream::buffered_in`: numero di byte di richiesta già bufferizzati ma non ancora consumati.
- `PgStream::pending_out`: numero di byte di risposta in attesa di flush.
- `Conn::into_idle` / `Conn::from_idle`: disidratazione e ripristino di una connessione inattiva; `PgStream::into_idle` restituisce `Error::IdleWouldBlock` se sono ancora presenti buffer di ricezione o trasmissione.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: modalità in chiaro, mista e TLS forzato; `Require` rifiuta l'avvio in chiaro e mappa su `28000`.
- `TlsSource::pem` / `der`: origine del certificato, supporta file PEM o DER generato a runtime.
- `TlsAcceptorSlot::new` / `with_pool`: crea l'acceptor del core corrente, con pool di buffer condiviso.
- `TlsAcceptorSlot::reload` / `install`: ricarica o sostituisce il certificato.
- `TlsAcceptorSlot::arm_reload`: sostituzione a caldo automatica via SIGHUP.

### Annullamento e arresto

- `CancelReq`: POD a lunghezza fissa, contenente pid, lunghezza della chiave e un buffer per la chiave di 256 byte; `new` valida da 4 a 256 byte, `secret_slice` restituisce il prefisso valido.
- `CancelHub::new`: crea una casella di ingresso senza lock per ogni core.
- `CancelHub::pid_for` / `owner_of` / `route`: alloca, individua e instrada l'intero `CancelReq` in base al pid; `route_u32` è compatibile con le vecchie chiamate a chiave nulla.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registrazione della sessione sul core corrente e verifica in tempo costante; le voci conservano solo un MAC di 16 byte; `register_u32` è compatibile con le vecchie chiamate.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: deriva senza stato un `CancelKey` a partire da `pid`, `conn_epoch` e versione del protocollo; le sessioni inattive non devono conservare la chiave.
- `is_ktls_close_notify`: riconosce l'`EIO` ai confini dei record kTLS.
- `serve_cancel`: elabora la richiesta di annullamento sul core in cui risiede la sessione; un fallimento di verifica non attiva `AbortToken`.
- `Shutdown`: clona il latch condiviso per SIGINT/SIGTERM e la broadcast di chiusura; `wait` attende in modo event-driven, `trigger` attiva manualmente.

### Client

- `connect_tcp`: Happy Eyeballs v2, con risoluzione dual-stack del nome e gara a turni alterni.
- `connect_uds`: connessione a un socket locale.
- `dial`: seleziona in modo unificato in base a `Endpoint`.
- `ReplCfg`, `PgReplClient`: avviati con `replication=database`, autenticati tramite SCRAM-SHA-256; TLS in user-space opzionale (senza abilitare l'estrazione delle chiavi); `start_replication` invia `START_REPLICATION` e consuma fino a `CopyBothResponse`, per poi scambiare `XLogData`, `PrimaryKeepalive` e `StandbyStatusUpdate`; `stream_mut` consente ad altri comandi di replica di riutilizzare lo stesso canale di frame.

## Punti chiave del design

I buffer di lettura vengono presi in prestito da `BufPool`: il primo blocco è fisso a 4 KiB; se un frame arriva entro una o due letture, viene preso in prestito direttamente, senza copie per frame. I frame che superano il limite del pool di 64 KiB passano a un buffer heap, la cui capacità raddoppia rispetto alla dimensione corrente; la lettura ha complessità ammortizzata O(n). Dopo il consumo completo, i buffer con più di 4 blocchi di lettura vengono rilasciati; i buffer di scrittura vengono restituiti subito dopo il flush e le connessioni inattive non occupano buffer in user-space.

Il lato scrittura accumula i dati in lotti per frame. Quando un lotto supera la capacità del primo segmento, si apre un secondo segmento, senza copiare l'intero primo segmento in un buffer più grande; il flush affida i due segmenti a `hio_buf::IoPair` per una singola `writev`, e la risposta in pipeline di solito genera una sola chiamata di sistema.

La configurazione TLS è gestita da rustls tramite `Arc`, unico confine di condivisione in questo crate; una volta stabilita la connessione, ogni core conserva solo `Rc<TlsAcceptor>` e `Rc<BufPool>`.

Le richieste di annullamento possono arrivare su qualsiasi core; `CancelHub` seleziona la casella di ingresso solo in base al pid, senza introdurre lock. Il core di destinazione verifica in tempo costante un MAC di 16 byte o una chiave derivata; solo dopo l'esito positivo, l'`AbortSource` del core notifica la sessione.

Il TLS diretto usa `MSG_PEEK` per sondare un solo byte, senza consumare la coda di ricezione; handshake, autenticazione e frame di replica condividono lo stesso `PgStream` e il pool di buffer per core.
