# anydb_pg_net

Capa d'accés de xarxa de anydb: cada nucli de treball hio escolta de forma independent sòcols TCP i de domini Unix, completa la negociació d'inici de PostgreSQL i la transició a TLS, i ofereix fluxos emmarcats reutilitzables, enrutament de cancel·lació entre nuclis i capacitat d'apagat elegant.

Temps d'execució de nucli únic basat en [hio](https://atomgit.com/net3/hio); el camí calent no comparteix cap estat entre fils. L'apagat s'impulsa mitjançant la monitorització de senyals i un difusament de tancament amb buffer zero: no cal sondeig periòdic.

## Funcionalitats

- Cada nucli escolta la mateixa adreça TCP mitjançant `bind_reused`; el nucli del sistema distribueix les connexions als bufs de cada nucli. La mateixa interfície també admet sòcols locals de la forma `/tmp/.s.PGSQL.<port>`.
- El paquet d'inici accepta qualsevol versió secundària de la versió principal 3; les versions secundàries superiors a 3.2 es retrocedeixen al servidor, que enviarà `NegotiateProtocolVersion`. La capa de transport no les rebutja prèviament.
- `SSLRequest` escala in situ a [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); les connexions comparteixen el bufit de buffers de `NetCore::shared_pool()` de cada nucli.
- Quan el primer byte és `0x16`, es tracta de TLS directe (`sslnegotiation=direct`): primer es fan servir operacions de peek per preservar aquests bytes a la cua de rebuda del nucli; la capa TLS llegeix directament ClientHello, sense necessitat d'encapsular prefixos ni d'esperar `SSLRequest`.
- Amb el tret `tls` de `hio` activat, el trànsit passa per kTLS: en finalitzar la negociació, les claus de trànsit es lliuren al nucli del sistema i s'esborra l'estat TLS d'usuari; el `-EIO` que el nucli informa a la frontera de registres (un `close_notify` de la contrapartida) es normalitza com a EOF net.
- `NetCfg::tls_mode` ofereix `Disabled`, `Allow` i `Require`: sense certificats configurats, `Allow` es redueix a `Disabled`, cosa que permet iniciar sense certificats; per a un `StartupMessage` en text clar, `Require` retorna SQLSTATE `28000`.
- Els certificats TLS es substituïxen en calent per nucli mitjançant `TlsAcceptorSlot`; SIGHUP dispara la rerelectura dels fitxers, mentre que les negociacions en curs continuen amb el certificat antic.
- `PgStream` només pren un bloc de 4 KiB del bufit de buffers en la primera lectura; els emmarcaments normals no es copien. En estat inactiu no es manté cap buffer de lectura ni d'escriptura; l'espera inactiva envolta només `AsyncReadable::readable()` i un temporitzador no cancel·la cap `io.read` en curs.
- Les connexions en text clar i les connexions kTLS poden deshidratar-se a `IdleState` mitjançant `into_idle` i aparcar-se a `hio::idle::IdleTcpSet`; `from_idle` restaura les lectures posteriors i retorna `WouldBlock` si el buffer encara conté bytes. La primera lectura en text clar passa per `recv_managed()`.
- `CancelHub` enruta `CancelReq` al nucli de sessió mitjançant `pid % core_cnt`; `CancelRegistry` només emmagatzema un MAC amb clau de 16 bytes, mentre que `derive_cancel_secret` deriva la clau de forma sense estat a partir del `pid`, la generació de connexió i la versió del protocol.
- `Shutdown` es desperta per `watch_shutdown_with` i el difusament de tancament de `hio::chan`; `wait()` no utilitza intervals de sondeig.
- El client unifica la lògica de marcació de `connect_tcp` (Happy Eyeballs v2) i `connect_uds`; `PgReplClient` ofereix connexions de replicació lògica sortint.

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
    // En absència de dades pendents de lectura, s'escriu immediatament per evitar confirmacions retardades.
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

Per a un temps d'execució multinucli, utilitzeu `#[hio::main(core_cnt = 2, mode = "each")]`; cada nucli executa la mateixa lògica d'unió per compartir l'adreça. Vegeu un exemple complet a `examples/echo.rs`.

## API

### Escolta

- `Listener::bind_tcp`: unió TCP mitjançant `bind_reused`; diversos nuclis poden unir-se a la mateixa adreça.
- `Listener::bind_uds`: unió d'un sòcol de domini Unix; `uds_path(port)` genera el camí predeterminat de PostgreSQL.
- `Listener::accept`: accepta una connexió i completa la negociació d'`SSLRequest`/TLS segons calgui, retornant `Incoming::Conn` o `Incoming::Cancel`.
- `Listener::serve`: processa les sessions en ordre; les sessions concurrents es deriven uniformment a `anydb_net::CoreServer`.
- `NetCfg`: configura el canal d'emmarcament, TLS, `TlsMode`, enrutament de cancel·lació, temporitzador d'inici i `TCP_NODELAY` (activat per defecte); `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` corresponen respectivament a `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT`, tots desactivats per defecte — si el backend no admet alguna opció, només s'escriu un registre de depuració sense interrompre l'acceptació de connexions; `effective_tls_mode` informa de la política efectivament en vigor.
- El monitor no estableix `SO_RCVBUF`/`SO_SNDBUF`; els buffers de rebuda i d'enviada es deixen a l'autoajust del nucli del sistema.

### Sessions

- `Conn::read_startup`: lectura del paquet d'inici.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: E/S d'emmarcaments tipus.
- `PgStream::buffered_in`: nombre de bytes de sol·licitud en buffer encara no processats.
- `PgStream::pending_out`: nombre de bytes de resposta en espera de buidatge.
- `Conn::into_idle` / `Conn::from_idle`: extreció i recuperació de l'estat de connexió inactiva; quan el buffer d'enviada o de rebuda encara conté dades residuals, `PgStream::into_idle` retorna `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: TLS en text clar, mixt i obligatori; `Require` rebutja l'inici en text clar i el mapia a `28000`.
- `TlsSource::pem` / `der`: origen del certificat, compatible amb fitxers PEM o DER generats en temps d'execució.
- `TlsAcceptorSlot::new` / `with_pool`: crea un acceptor TLS per a aquest nucli i comparteix el pool de búfers.
- `TlsAcceptorSlot::reload` / `install`: recarrega o substitueix els certificats.
- `TlsAcceptorSlot::arm_reload`: substitució tèrmica automàtica en rebre SIGHUP.

### Cancel·lació i tancament

- `CancelReq`: struct POD de mida fixa que conté el pid, la longitud de la clau i un búfer de clau de 256 bytes; `new` valida de 4 a 256 bytes, i `secret_slice` retorna el prefix vàlid.
- `CancelHub::new`: crea una caixa de rebuda sense bloquejos per a cada nucli.
- `CancelHub::pid_for` / `owner_of` / `route`: assigna, localitza i encaminà un `CancelReq` complet segons el pid; `route_u32` és compatible amb les crides de clau nul·la de versions anteriors.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registra una sessió en aquest nucli amb verificació en temps constant; cada entrada només emmagatzema un MAC de 16 bytes; `register_u32` és compatible amb crides de versions anteriors.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: deriva un `CancelKey` de manera sense estat a partir de `pid`, `conn_epoch` i la versió de protocol; les sessions inactives no necessiten emmagatzemar la clau.
- `is_ktls_close_notify`: detecta `EIO` en el límit de registre de kTLS.
- `serve_cancel`: gestiona la sol·licitud de cancel·lació al nucli on resideix la sessió; un fallament de verificació no activa `AbortToken`.
- `Shutdown`: clona el llavíner compartit de SIGINT/SIGTERM i el difusor de tancament; `wait` bloqueja de manera basada en esdeveniments, i `trigger` l'activa manualment.

### Client

- `connect_tcp`: Happy Eyeballs v2, primer resol el nom d'equip per suportar doble pila i després estableix connexions de manera intercalada.
- `connect_uds`: connecta amb un socket local.
- `dial`: selecció uniforme basada en `Endpoint`.
- `ReplCfg`, `PgReplClient`: s'arranca amb `replication=database`, utilitza autenticació SCRAM-SHA-256 i TLS d'espai d'usuari opcional (sense extracció de claus); `start_replication` envia `START_REPLICATION` i consumeix fins a `CopyBothResponse`, a continuació intercanvia `XLogData`, `PrimaryKeepalive` i `StandbyStatusUpdate`; `stream_mut` permet que altres comands de replicació reutilitzin el mateix canal de marcs.

## Punts de disseny destacats

Les búfers de lectura es lloguen des de `BufPool`: el primer bloc és fix de 4 KiB, i si el marc arriba en un o dos lectures es pren en prèstec directament, sense còpia per a cada marc. Els marcs que superen el límit del pool de 64 KiB retrocedeixen a una búfer de pila, amb capacitat que creix per duplicació a partir de la mida actual, i la complexitat amortitzada de la lectura és O(n); un cop consumida íntegrament, les búfers amb més de 4 blocs de lectura es llivren. Les búfers d'escriptura es retornen immediatament després de la sincronització, i les connexions inactives no retenen cap búfer d'espai d'usuari.

L'escriptura es processa per lots de marcs. Quan el lot supera la capacitat del primer segment, s'obre un segon segment en lloc de copiar el primer sencer a una búfer més gran; l'operació de sincronització passa els dos segments a un únic `writev` a través de `hio_buf::IoPair`, de manera que les respostes en pipeline solen requerir només una crida al sistema.

La configuració TLS és retinguda per rustls mitjançant `Arc` — aquest és l'únic límit de compartició en aquest crate; un cop establerta la connexió, cada nucli només reté `Rc<TlsAcceptor>` i `Rc<BufPool>`.

Una sol·licitud de cancel·lació pot caure en qualsevol nucli; `CancelHub` tria la caixa de rebuda només pel pid, sense introduir cap bloqueig. El nucli destinat verifica el MAC de 16 bytes o la clau derivada mitjançant una comparació en temps constant, i només un cop superada la verificació el `AbortSource` d'aquest nucli notifica la sessió.

El TLS directe utilitza `MSG_PEEK` per inspeccionar un sol byte sense consumir la cua de rebuda; els marcs de negociació, autenticació i replicació reutilitzen el mateix `PgStream` i el pool de búfers per nucli.
