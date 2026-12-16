# anydb_pg_net

Capa d'accés a la xarxa d'anydb: cada nucli de treballador hio escolta de manera independent en sòquets TCP i de domini Unix, completa la negociació d'inici de PostgreSQL i la millora a TLS, i proporciona fluxos enquadernats reutilitzables, encaminament de cancel·lació entre nuclis i tancament elegant.

Entorn d'execució d'un únic nucli basat en [hio](https://atomgit.com/net3/hio); les vies crítiques no comparteixen cap estat entre fils. El tancament es gestiona mitjançant monitors de senyals i una difusió de tancament sense búfers: no hi ha sondeig periòdic.

## Funcionalitats

- Cada nucli escolta a la mateixa adreça TCP mitjançant `bind_reused`; el nucli distribuïeix les connexions a cues per nucli. La mateixa interfície també admet sòquets locals amb el format `/tmp/.s.PGSQL.<port>`.
- El paquet d'inici admet qualsevol versió menor de la versió principal 3; les versions menors superiors a 3.2 es deleguen al servidor perquè faci una retrocercada i enviï `NegotiateProtocolVersion`. La capa de transport no les rebutja de manera prematura.
- `SSLRequest` es millora in situ a [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); les connexions comparteixen el grup de búfers `NetCore::shared_pool()` de cada nucli.
- Quan el primer byte és `0x16`, s'aplica TLS directe (`sslnegotiation=direct`): es fa una inspecció prèvia perquè els bytes continuïn a la cua de recepció del nucli; la capa TLS llegeix ClientHello directament, sense concatenar prefixos ni esperar `SSLRequest`.
- Amb la funcionalitat `tls` d'`hio` activada, el trànsit passa per kTLS: un cop completat l'intercanvi, les claus de trànsit es deleguen al nucli i l'estat TLS de l'espai d'usuari es posa a zero; `-EIO` notificat pel nucli en els límits dels registres (`close_notify` del par) es normalitza a un EOF net.
- `NetCfg::tls_mode` ofereix `Disabled`, `Allow` i `Require`: quan no hi ha cap certificat configurat, `Allow` es degrada a `Disabled`, cosa que permet iniciar-se sense certificats; `Require` retorna SQLSTATE `28000` per un `StartupMessage` en text pla.
- Els certificats TLS es canvien dinàmicament per nucli mitjançant `TlsAcceptorSlot`; SIGHUP activa una relectura dels fitxers, mentre que els intercanvis en curs continuen amb el certificat antic.
- `PgStream` només pren un bloc de 4 KiB del grup de búfers en la primera lectura; els marcs normals no es copien. Quan està inactiu, no manté cap búfer de lectura ni d'escriptura; l'espera inactiva només envolta `AsyncReadable::readable()`, i un temps d'espera excedit no cancel·la una `io.read` en curs.
- Tant les connexions en text pla com les de kTLS es poden deshidratar a `IdleState` mitjançant `into_idle` i deixar-les aparcades a `hio::idle::IdleTcpSet`; `from_idle` reprèn les lectures posteriors i retorna `WouldBlock` quan encara queden bytes emmagatzemats. La primera lectura en text pla passa per `recv_managed()`.
- `CancelHub` enruta `CancelReq` al nucli de la sessió mitjançant `pid % core_cnt`; `CancelRegistry` només emmagatzema un MAC amb clau de 16 bytes, i `derive_cancel_secret` deriva claus sense estat a partir de `pid`, la generació de la connexió i la versió del protocol.
- `Shutdown` es desperta mitjançant `watch_shutdown_with` i la difusió de tancament de `hio::chan`; `wait()` no utilitza cap interval d'interrogació.
- El client unifica les trucades de `connect_tcp` (Happy Eyeballs v2) i `connect_uds`; `PgReplClient` proporciona connexions de replicació lògica sortint.

## Ús

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Reemet cada marc de protocol després del paquet d'inici.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Reemet immediatament quan no hi ha lectures pendents, evitant ACK retardats.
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

Per a entorns d'execució multinucli, utilitzeu `#[hio::main(core_cnt = 2, mode = "each")]`; cada nucli executa la mateixa lògica d'associació per compartir l'adreça. Vegeu `examples/echo.rs` per a un exemple complet.

## API

### Escolta

- `Listener::bind_tcp`: associa TCP mitjançant `bind_reused`; diversos nuclis poden associar la mateixa adreça.
- `Listener::bind_uds`: associa un sòcol de domini Unix; `uds_path(port)` proporciona la ruta predeterminada de PostgreSQL.
- `Listener::accept`: accepta una connexió i completa la negociació d'`SSLRequest`/TLS segons calgui, retornant `Incoming::Conn` o `Incoming::Cancel`.
- `Listener::serve`: gestiona cada sessió de manera síncrona; les sessions simultànies es despachen uniformement a `anydb_net::CoreServer`.
- `NetCfg`: configura els canals de marcs, TLS, `TlsMode`, l'enrutejament de cancel·lació, el temps d'espera d'inici i `TCP_NODELAY` (activat per defecte); `tcp_defer_accept`, `keep_alive` i `tcp_user_timeout` es corresponen amb `TCP_DEFER_ACCEPT`, `TCP_KEEP*` i `TCP_USER_TIMEOUT`, respectivament, i estan desactivats per defecte. Si el backend no admet una opció, es registra un missatge de depuració sense interrompre les acceptacions; `effective_tls_mode` informa de la política d'aplicació real.
- Els oients no configuren `SO_RCVBUF`/`SO_SNDBUF`; els búfers de recepció i enviament queden a la càrrega del reajustament automàtic del nucli.

### Sessions

- `Conn::read_startup`: llegeix el paquet d'inici.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: E/S de trames tipades.
- `PgStream::buffered_in`: nombre de bytes de sol·licitud emmagatzemats en búfer però encara no consumits.
- `PgStream::pending_out`: nombre de bytes de resposta pendents de buidar.
- `Conn::into_idle` / `Conn::from_idle`: deshidraten i restauren les connexions inactives; `PgStream::into_idle` retorna `Error::IdleWouldBlock` quan encara hi ha dades als búfers d'enviament o recepció.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: text en clar, mode mixt i TLS obligatori; `Require` rebutja l'inici en text en clar i es mapeja a `28000`.
- `TlsSource::pem` / `der`: origen del certificat, compatible amb fitxers PEM o DER generats en temps d'execució.
- `TlsAcceptorSlot::new` / `with_pool`: crea un acceptador per a aquest nucli, compartint un grup de búfers.
- `TlsAcceptorSlot::reload` / `install`: recarrega o substitueix el certificat.
- `TlsAcceptorSlot::arm_reload`: substitució en calent automàtica en rebre SIGHUP.

### Cancel·lació i tancament

- `CancelReq`: un POD de mida fixa que porta un pid, la longitud de la clau i un búfer de clau de 256 bytes; `new` valida de 4 a 256 bytes, i `secret_slice` retorna el prefix vàlid.
- `CancelHub::new`: crea una safata d'entrada sense bloqueig per a cada nucli.
- `CancelHub::pid_for` / `owner_of` / `route`: assigna, localitza i encamina una `CancelReq` completa mitjançant el pid; `route_u32` és compatible amb les crides antigues amb clau nul·la.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registra una sessió en aquest nucli amb validació de temps constant; les entrades només emmagatzemen un MAC de 16 bytes; `register_u32` és compatible amb les crides antigues.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: deriva sense mantenir estat una `CancelKey` a partir de `pid`, `conn_epoch` i la versió del protocol; les sessions inactives no necessiten emmagatzemar claus.
- `is_ktls_close_notify`: detecta `EIO` als límits dels registres de kTLS.
- `serve_cancel`: processa les sol·licituds de cancel·lació en el nucli on resideix la sessió; els errors de validació no activen `AbortToken`.
- `Shutdown`: clona el senyal compartit SIGINT/SIGTERM i la difusió de tancament; `wait` bloqueja fins que es produeix l'esdeveniment, i `trigger` l'inicia manualment.

### Client

- `connect_tcp`: Happy Eyeballs v2, resol el nom d'amfitrió per a pila dual primer i, a continuació, alterna les connexions.
- `connect_uds`: connecta a un sòcol local.
- `dial`: selecciona uniformement segons `Endpoint`.
- `ReplCfg`, `PgReplClient`: comencen amb `replication=database`, autenticació SCRAM-SHA-256 i TLS opcional a l'espai d'usuari (sense extracció de claus); `start_replication` envia `START_REPLICATION` i consumeix fins a `CopyBothResponse`, després intercanvia `XLogData`, `PrimaryKeepalive` i `StandbyStatusUpdate`; `stream_mut` permet que altres comandes de replicació reutilitzin el mateix canal de trames.

## Aspectes destacats del disseny

Els búfers de lectura es lloguen de `BufPool`: el primer bloc té una mida fixa de 4 KiB i, quan una trama arriba en una o dues lectures, es manlleva directament sense copiar-la per trama. Les trames que superen el límit de 64 KiB del grup passen a utilitzar un búfer de l'heap, amb una capacitat que es duplica segons la mida actual i unes lectures amb complexitat amortitzada O(n); un cop consumits del tot, els búfers que superin 4 blocs de lectura s'alliberen. Els búfers d'escriptura es retornen immediatament després de buidar-los, i les connexions inactives no conserven cap búfer a l'espai d'usuari.

Les escriptures s'agrupen per trama. Quan un lot supera la capacitat del primer segment, s'obre un segon segment en lloc de copiar-ne tot el contingut en un búfer més gran; `flush` lliura tots dos segments a una única crida `writev` mitjançant `hio_buf::IoPair`, de manera que les respostes encadenades solen generar una sola crida al sistema.

Les configuracions TLS són gestionades per rustls mitjançant un `Arc`, l'únic límit compartit d'aquest crate; un cop establerta la connexió, cada nucli només conserva `Rc<TlsAcceptor>` i `Rc<BufPool>`.

Les sol·licituds de cancel·lació poden arribar a qualsevol nucli; `CancelHub` selecciona una safata d'entrada únicament pel pid, sense introduir cap bloqueig. El nucli de destinació valida un MAC de 16 bytes o una clau derivada mitjançant una comparació de temps constant i, només després de la validació, l'`AbortSource` d'aquest nucli notifica la sessió.

El TLS directe utilitza `MSG_PEEK` per sondejar un únic byte sense consumir la cua de recepció; els intercanvis inicials, l'autenticació i les trames de replicació reutilitzen el mateix `PgStream` i el mateix grup de búfers per nucli.
