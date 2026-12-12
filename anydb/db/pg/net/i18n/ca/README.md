# anydb_pg_net

Capa d'accés a xarxa d'anydb: cada nucli de treball de hio escolta de manera independent els sockets TCP i de domini Unix, completa la negociació d'inici de PostgreSQL i la millora a TLS, i proporciona fluxos de paquets reutilitzables, cancel·lació enrutada entre nuclis i apagada elegant.

Entorn d'execució d'un sol nucli basat en [hio](https://atomgit.com/net3/hio): la ruta calenta no comparteix estat entre fils. L'apagada està impulsada per un watch de senyals i una difusió de tancament sense búfer, sense sondeig per temporització.

## Característiques

- Cada nucli escolta la mateixa adreça TCP amb `bind_reused`, i el nucli distribueix les connexions entre les cues dels diferents nuclis; el mateix conjunt d'interfícies també admet sockets locals en format `/tmp/.s.PGSQL.<port>`.
- El paquet d'inici accepta qualsevol versió secundària de la versió principal 3; les versions secundàries superiors a 3.2 es deleguen al servidor perquè rebaixi la versió i enviï `NegotiateProtocolVersion`, sense que la capa de transport les rebutgi anticipadament.
- `SSLRequest` es millora in situ a [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), i la connexió comparteix el grup de búfers `NetCore::shared_pool()` d'aquest nucli.
- Quan el primer byte és `0x16`, es tracta com a TLS directe (`sslnegotiation=direct`): primer es fa un peek per detectar-lo, els bytes es mantenen a la cua de recepció del nucli i la capa TLS llegeix directament el ClientHello, sense necessitat d'afegir cap prefix ni esperar `SSLRequest`.
- En activar la característica `tls` de `hio`, s'utilitza kTLS: un cop completat el protocol de submissió, les claus de xifratge del trànsit es lliuren al nucli i l'estat TLS de l'espai d'usuari es reinicialitza; els `-EIO` notificats pel nucli als límits dels registres (per un `close_notify` del costat remot) es normalitzen com a EOF habitual.
- `NetCfg::tls_mode` ofereix `Disabled`, `Allow` i `Require`: si no hi ha cap certificat configurat, `Allow` retrocedeix a `Disabled`, cosa que permet iniciar el sistema sense certificats; `Require` retorna SQLSTATE `28000` per als `StartupMessage` en text clar.
- Els certificats TLS es poden substituir en calent per nucli mitjançant `TlsAcceptorSlot`; SIGHUP activa la relectura dels fitxers, mentre que els protocols de submissió en curs continuen utilitzant el certificat antic.
- `PgStream` només lloga un bloc de 4 KiB del grup de búfers en la primera lectura; els paquets normals no es copien. Quan està inactiu, no manté cap búfer de lectura ni d'escriptura; l'espera d'inactivitat només envolta `AsyncReadable::readable()`, i el temps d'espera no cancel·la cap `io.read` en curs.
- Les connexions en text clar i amb kTLS es poden deshidratar mitjançant `into_idle` fins a l'`IdleState` i inserir-se a `hio::idle::IdleTcpSet`; `from_idle` reprèn les lectures posteriors i, si encara hi ha bytes al búfer, retorna `WouldBlock`. La primera lectura d'una connexió en text clar utilitza `recv_managed()`.
- `CancelHub` enruta els `CancelReq` al nucli on es troba la sessió segons `pid % core_cnt`; `CancelRegistry` només conserva un MAC amb clau de 16 bytes, i `derive_cancel_secret` pot generar claus sense estat a partir del `pid`, la generació de la connexió i la versió del protocol.
- `Shutdown` es desperta mitjançant `watch_shutdown_with` i la difusió de tancament de `hio::chan`; `wait()` no estableix cap interval de sondeig.
- Els clients fan la connexió de manera unificada amb `connect_tcp` (Happy Eyeballs v2) i `connect_uds`; `PgReplClient` proporciona connexions de replicació lògica sortint.

## Ús

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Echo de cada paquet de protocol després del paquet d'inici.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Si no hi ha cap petició pendent de lectura, s'escriu immediatament per evitar retards en l'ACK.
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

En un entorn multinucli, s'utilitza `#[hio::main(core_cnt = 2, mode = "each")]`; cada nucli pot executar el mateix fragment de lògica de vinculació i reutilitzar l'adreça. Vegeu `examples/echo.rs` per a un exemple complet.

## Interfícies

### Escolta

- `Listener::bind_tcp`: vincula TCP amb `bind_reused`; diversos nuclis poden vincular-se a la mateixa adreça.
- `Listener::bind_uds`: vincula un socket de domini Unix; `uds_path(port)` proporciona la ruta predeterminada de PostgreSQL.
- `Listener::accept`: accepta connexions i completa, si cal, la negociació de `SSLRequest`/TLS; retorna `Incoming::Conn` o `Incoming::Cancel`.
- `Listener::serve`: gestiona cada sessió de manera integrada; les sessions simultànies es deleguen uniformement a `anydb_net::CoreServer` per a la planificació.
- `NetCfg`: configura el canal de paquets, TLS, `TlsMode`, l'enrutejament de cancel·lació, el temps d'espera d'inici i `TCP_NODELAY` (activat per defecte); `tcp_defer_accept`, `keep_alive` i `tcp_user_timeout` es mapegen respectivament a `TCP_DEFER_ACCEPT`, `TCP_KEEP*` i `TCP_USER_TIMEOUT`. Estan desactivats per defecte i, si el backend no admet les opcions, només es registren en el log de depuració sense interrompre l'acceptació; `effective_tls_mode` indica la política realment aplicada.
- L'escolta no estableix `SO_RCVBUF`/`SO_SNDBUF`, sinó que deixa que el nucli ajusti automàticament els búfers de recepció i emissió.

### Sessió

- `Conn::read_startup`: llegeix el paquet d'inici.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: lectura i escriptura de paquets tipificats.
- `PgStream::buffered_in`: nombre de bytes de petició emmagatzemats al búfer però no consumits.
- `PgStream::pending_out`: nombre de bytes de resposta pendents de flush.
- `Conn::into_idle` / `Conn::from_idle`: deshidratació i recuperació de connexions inactives; `PgStream::into_idle` retorna `Error::IdleWouldBlock` si encara hi ha búfers de recepció o emissió.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: text clar, mode mixt i TLS obligatori; `Require` rebutja els inicis en text clar i els mapeja a `28000`.
- `TlsSource::pem` / `der`: origen del certificat; admet fitxers PEM o DER generats en temps d'execució.
- `TlsAcceptorSlot::new` / `with_pool`: crea l'acceptador d'aquest nucli i comparteix el grup de búfers.
- `TlsAcceptorSlot::reload` / `install`: torna a llegir o substitueix el certificat.
- `TlsAcceptorSlot::arm_reload`: recàrrega en calent automàtica mitjançant SIGHUP.

### Cancel·lació i apagat

- `CancelReq`: POD de longitud fixa que conté el pid, la longitud de la clau i un búfer de clau de 256 bytes; `new` valida entre 4 i 256 bytes, i `secret_slice` obté el prefix vàlid.
- `CancelHub::new`: crea una safata d'entrada sense bloqueig per a cada nucli.
- `CancelHub::pid_for` / `owner_of` / `route`: assigna, localitza i enruta un `CancelReq` complet segons el pid; `route_u32` és compatible amb les crides antigues sense clau.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registra la sessió d'aquest nucli i efectua validacions de temps constant; les entrades només emmagatzemen un MAC de 16 bytes; `register_u32` és compatible amb les crides antigues.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: genera sense estat un `CancelKey` a partir de `pid`, `conn_epoch` i la versió del protocol; les sessions inactives no necessiten desar cap clau.
- `is_ktls_close_notify`: identifica l'`EIO` que marca el límit d'un registre kTLS.
- `serve_cancel`: processa les sol·licituds de cancel·lació al nucli on es troba la sessió; una validació fallida no desencadena cap `AbortToken`.
- `Shutdown`: clona el bloqueig compartit de SIGINT/SIGTERM i la difusió d'apagat; `wait` espera de manera esdevinguda, mentre que `trigger` l'activa manualment.

### Client

- `connect_tcp`: Happy Eyeballs v2; primer es resolen els noms amb les dues piles i després es fan les connexions concurrents de manera alternada.
- `connect_uds`: connexió a un sòcol local.
- `dial`: selecciona la connexió de manera unificada segons l'`Endpoint`.
- `ReplCfg`, `PgReplClient`: s'inicia amb `replication=database` i s'autentica mitjançant SCRAM-SHA-256; admet opcionalment TLS en espai d'usuari (sense activar l'extracció de claus). `start_replication` envia `START_REPLICATION` i processa les respostes fins a `CopyBothResponse`; després intercanvia `XLogData`, `PrimaryKeepalive` i `StandbyStatusUpdate`; `stream_mut` permet que altres comandes de replicació reutilitzin el mateix canal de trames.

## Punts clau del disseny

El búfer de lectura es lloga a `BufPool`: el primer bloc té una mida fixa de 4 KiB i, si una trama arriba en una o dues lectures, es pren directament sense copiar-la per trames. Les trames que superen el límit de 64 KiB del grup passen a un búfer de pila, que duplica la seva capacitat segons la mida actual; la lectura té una complexitat amortitzada d'O(n). Un cop consumit completament, es lliuren els búfers que superin quatre blocs de lectura; els búfers d'escriptura es retornen immediatament després de fer flush, i les connexions inactives no ocupen búfers en espai d'usuari.

L'escriptura s'acumula per lots segons les trames. Si un lot supera la capacitat del primer segment, s'obre un segon segment sense copiar tot el primer en un búfer més gran. En fer flush, `hio_buf::IoPair` lliura tots dos segments a una única `writev`; en condicions normals, la resposta en cadena només genera una crida al sistema.

La configuració TLS és mantinguda per rustls mitjançant `Arc`, que constitueix l'única frontera de compartició d'aquest crate; un cop establerta la connexió, cada nucli només conserva un `Rc<TlsAcceptor>` i un `Rc<BufPool>`.

Les peticions de cancel·lació poden arribar a qualsevol nucli; `CancelHub` només selecciona la safata d'entrada per pid, sense introduir bloquejos; el nucli destinatari verifica mitjançant una comparació en temps constant el MAC de 16 bytes o la clau derivada, i només un cop superada la verificació, l'`AbortSource` del nucli actual notifica la sessió.

TLS directe utilitza `MSG_PEEK` per sondejar només un byte, sense consumir la cua de recepció; el procediment de negociació, l'autenticació i els fotogrames de replicació reutilitzen el mateix conjunt de `PgStream` i el mateix grup de búfers per nucli.
