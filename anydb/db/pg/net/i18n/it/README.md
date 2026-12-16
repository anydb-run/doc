# anydb_pg_net

Strato di accesso di rete di anydb: ogni core del worker hio ascolta in modo indipendente su socket TCP e Unix domain, completa la negoziazione di avvio di PostgreSQL e l'upgrade TLS, e fornisce flussi incapsulati riutilizzabili, instradamento della cancellazione tra core e arresto graduale.

Un runtime a core singolo basato su [hio](https://atomgit.com/net3/hio); i percorsi caldi non condividono alcuno stato tra thread. L'arresto è guidato da watcher dei segnali e da una diffusione di chiusura a buffer zero—nessun polling periodico.

## Caratteristiche

- Ogni core ascolta sullo stesso indirizzo TCP tramite `bind_reused`; il kernel distribuisce le connessioni alle code per-core. La stessa interfaccia supporta anche socket locali del formato `/tmp/.s.PGSQL.<port>`.
- Il pacchetto di avvio accetta qualsiasi versione minore della versione maggiore 3; le versioni minori superiori a 3.2 vengono delegate al server per il fallback, che invia `NegotiateProtocolVersion`. Lo strato di trasporto non effettua un rifiuto anticipato.
- `SSLRequest` esegue l'upgrade in loco a [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); le connessioni condividono il pool di buffer `NetCore::shared_pool()` per-core.
- Quando il primo byte è `0x16`, è in vigore il TLS diretto (`sslnegotiation=direct`): si esegue prima un peek in modo che i byte restino nella coda di ricezione del kernel; lo strato TLS legge direttamente il ClientHello senza concatenazione di prefissi né attesa di `SSLRequest`.
- Con la feature `tls` di `hio` abilitata, il traffico passa attraverso kTLS: una volta completato l'handshake, le chiavi di traffico vengono delegate al kernel e lo stato TLS in user-space viene azzerato; `-EIO` riportato dal kernel ai confini dei record (peer `close_notify`) viene normalizzato in un EOF pulito.
- `NetCfg::tls_mode` offre `Disabled`, `Allow` e `Require`: quando non è configurato alcun certificato, `Allow` degrada a `Disabled`, consentendo l'avvio senza certificati; `Require` restituisce SQLSTATE `28000` per un `StartupMessage` in chiaro.
- I certificati TLS vengono sostituiti a caldo per-core tramite `TlsAcceptorSlot`; SIGHUP innesca una rilettura del file mentre gli handshake in corso proseguono con il vecchio certificato.
- `PgStream` prende in prestito un blocco da 4 KiB dal pool di buffer solo alla prima lettura; i frame normali non vengono copiati. Nessun buffer di lettura/scrittura viene trattenuto in stato inattivo; l'attesa inattiva avvolge solo `AsyncReadable::readable()` e un timeout non annulla un `io.read` in corso.
- Sia le connessioni in chiaro che quelle kTLS possono essere disidratate in `IdleState` tramite `into_idle` e parcheggiate in `hio::idle::IdleTcpSet`; `from_idle` riprende le letture successive e restituisce `WouldBlock` quando rimangono byte in buffer. La prima lettura in chiaro passa attraverso `recv_managed()`.
- `CancelHub` instrada `CancelReq` al nucleo della sessione tramite `pid % core_cnt`; `CancelRegistry` memorizza solo un MAC a chiave di 16 byte, e `derive_cancel_secret` deriva le chiavi in modo stateless da `pid`, generazione della connessione e versione del protocollo.
- `Shutdown` viene attivato da `watch_shutdown_with` e dalla diffusione di chiusura di `hio::chan`; `wait()` non utilizza alcun intervallo di polling.
- Il client unifica le chiamate di dialing di `connect_tcp` (Happy Eyeballs v2) e `connect_uds`; `PgReplClient` fornisce connessioni di replicazione logica in uscita.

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
    // Scrive immediatamente quando non ci sono letture in sospeso, evitando ACK ritardati.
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

Per i runtime multi-core, utilizzare `#[hio::main(core_cnt = 2, mode = "each")]`; ogni core esegue la stessa logica di binding per condividere l'indirizzo. Vedere `examples/echo.rs` per un esempio completo.

## API

### Ascolto

- `Listener::bind_tcp`: effettua il binding TCP tramite `bind_reused`; più core possono fare binding allo stesso indirizzo.
- `Listener::bind_uds`: effettua il binding di un socket Unix domain; `uds_path(port)` restituisce il percorso predefinito di PostgreSQL.
- `Listener::accept`: accetta una connessione e completa la negoziazione `SSLRequest`/TLS secondo necessità, restituendo `Incoming::Conn` o `Incoming::Cancel`.
- `Listener::serve`: gestisce ogni sessione in modo inline; le sessioni concorrenti vengono distribuite uniformemente a `anydb_net::CoreServer`.
- `NetCfg`: configura i canali dei frame, TLS, `TlsMode`, instradamento dei cancel, timeout di avvio e `TCP_NODELAY` (abilitato di default); `tcp_defer_accept`, `keep_alive` e `tcp_user_timeout` corrispondono rispettivamente a `TCP_DEFER_ACCEPT`, `TCP_KEEP*` e `TCP_USER_TIMEOUT`, tutti disabilitati di default—se il backend non supporta un'opzione, viene registrato un log di debug senza interrompere le accettazioni; `effective_tls_mode` riporta la politica di applicazione effettiva.
- I listener non impostano `SO_RCVBUF`/`SO_SNDBUF`; i buffer di ricezione e trasmissione sono lasciati alla regolazione automatica del kernel.

### Sessioni

- `Conn::read_startup`: legge il pacchetto di avvio.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O di frame tipizzati.
- `PgStream::buffered_in`: numero di byte di richieste in buffer ma non ancora consumati.
- `PgStream::pending_out`: numero di byte di risposte in attesa di essere svuotati.
- `Conn::into_idle` / `Conn::from_idle`: disidrata e ripristina le connessioni inattive; `PgStream::into_idle` restituisce `Error::IdleWouldBlock` quando i buffer di invio o ricezione sono ancora presenti.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: plaintext, misto e TLS obbligatorio; `Require` rifiuta l'avvio in plaintext e si mappa a `28000`.
- `TlsSource::pem` / `der`: origine del certificato, supporta file PEM o DER generati a runtime.
- `TlsAcceptorSlot::new` / `with_pool`: crea un accettore per questo core, condividendo un pool di buffer.
- `TlsAcceptorSlot::reload` / `install`: ricarica o sostituisce il certificato.
- `TlsAcceptorSlot::arm_reload`: sostituzione a caldo automatica su SIGHUP.

### Annullamento e chiusura

- `CancelReq`: un POD di dimensione fissa che contiene un pid, la lunghezza della chiave e un buffer chiave da 256 byte; `new` valida da 4 a 256 byte, `secret_slice` restituisce il prefisso valido.
- `CancelHub::new`: crea una casella di posta senza lock per ogni core.
- `CancelHub::pid_for` / `owner_of` / `route`: alloca, individua e instrada un `CancelReq` completo tramite pid; `route_u32` è compatibile con le vecchie chiamate a chiave nulla.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registra una sessione su questo core con validazione a tempo costante; le voci memorizzano solo un MAC da 16 byte; `register_u32` è compatibile con le vecchie chiamate.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: deriva in modo stateless un `CancelKey` da `pid`, `conn_epoch` e versione del protocollo; le sessioni inattive non hanno bisogno di memorizzare le chiavi.
- `is_ktls_close_notify`: rileva `EIO` ai confini dei record kTLS.
- `serve_cancel`: consuma le richieste di annullamento sul core in cui risiede la sessione; i fallimenti di validazione non attivano `AbortToken`.
- `Shutdown`: clona il latch condiviso SIGINT/SIGTERM e la diffusione della chiusura; `wait` blocca in modo event-driven, `trigger` avvia manualmente.

### Client

- `connect_tcp`: Happy Eyeballs v2, risolve l'hostname per lo stack doppio e quindi alterna le connessioni.
- `connect_uds`: si connette a un socket locale.
- `dial`: seleziona in modo uniforme in base a `Endpoint`.
- `ReplCfg`, `PgReplClient`: si parte con `replication=database`, autenticazione SCRAM-SHA-256, TLS opzionale in spazio utente (senza estrazione delle chiavi); `start_replication` invia `START_REPLICATION` e consuma fino a `CopyBothResponse`, quindi scambia `XLogData`, `PrimaryKeepalive` e `StandbyStatusUpdate`; `stream_mut` consente ad altri comandi di replicazione di riutilizzare lo stesso canale di frame.

## Punti salienti del design

I buffer di lettura vengono noleggiati da `BufPool`: il primo blocco è fisso a 4 KiB e, quando un frame arriva entro una o due letture, viene preso in prestito direttamente senza copie per singolo frame. I frame che superano il limite di 64 KiB del pool ricorrono a un buffer heap, con capacità che raddoppia in base alla dimensione corrente e letture con complessità ammortizzata O(n); dopo il consumo completo, i buffer che superano 4 blocchi di lettura vengono rilasciati. I buffer di scrittura vengono restituiti immediatamente dopo il flush, e le connessioni inattive non trattengono buffer in spazio utente.

Le scritture vengono raggruppate per frame. Quando un batch supera la capacità del primo segmento, viene aperto un secondo segmento anziché copiare l'intero primo segmento in un buffer più grande; il flush affida entrambi i segmenti a un'unica chiamata `writev` tramite `hio_buf::IoPair`, così le risposte pipeline in genere producono una sola chiamata di sistema.

Le configurazioni TLS sono gestite da rustls dietro a un `Arc`—l'unico confine condiviso in questo crate; una volta stabilita la connessione, ciascun core conserva solo `Rc<TlsAcceptor>` e `Rc<BufPool>`.

Le richieste di annullamento possono cadere su qualsiasi core; `CancelHub` seleziona una casella di ricezione in base al solo pid, senza introdurre lock. Il core di destinazione convalida un MAC a 16 byte o una chiave derivata tramite confronto a tempo costante, e solo dopo la convalida l'`AbortSource` di questo core notifica la sessione.

Il TLS diretto utilizza `MSG_PEEK` per sondare un singolo byte senza consumare la coda di ricezione; handshake, autenticazione e frame di replicazione riutilizzano tutti lo stesso `PgStream` e il pool di buffer per core.
