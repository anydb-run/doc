# anydb_pg_net

Capa de acceso a red de anydb: cada núcleo de trabajador hio escucha de forma independiente en sockets TCP y de dominio Unix, completa la negociación de inicio de PostgreSQL y la actualización a TLS, y proporciona flujos enmarcados reutilizables, enrutamiento de cancelación entre núcleos y un cierre ordenado.

Entorno de ejecución de un solo núcleo basado en [hio](https://atomgit.com/net3/hio); las rutas críticas no comparten estado entre hilos. El cierre se gestiona mediante la supervisión de señales y una difusión de cierre con búfer cero, sin sondeo periódico.

## Características

- Cada núcleo escucha en la misma dirección TCP mediante `bind_reused`; el kernel distribuye las conexiones a las colas de cada núcleo. La misma interfaz también admite sockets locales con el formato `/tmp/.s.PGSQL.<port>`.
- El paquete de inicio acepta cualquier versión menor de la versión mayor 3; las versiones menores superiores a 3.2 se remiten al servidor para su retroalimentación, que envía `NegotiateProtocolVersion`. La capa de transporte no rechaza la conexión de forma prematura.
- `SSLRequest` se actualiza in situ a [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); las conexiones comparten el grupo de búferes `NetCore::shared_pool()` de cada núcleo.
- Cuando el primer byte es `0x16`, se aplica TLS directo (`sslnegotiation=direct`): se realiza una inspección previa para que los bytes permanezcan en la cola de recepción del kernel; la capa TLS lee ClientHello directamente, sin concatenar prefijos ni esperar a `SSLRequest`.
- Con la característica `tls` de `hio` activada, el tráfico pasa por kTLS: una vez completado el intercambio de claves, las claves de tráfico se entregan al kernel y el estado TLS en espacio de usuario se pone a cero; el `-EIO` reportado por el kernel en los límites de registro (`close_notify` del par) se normaliza como un EOF limpio.
- `NetCfg::tls_mode` ofrece `Disabled`, `Allow` y `Require`: cuando no se ha configurado ningún certificado, `Allow` degrada a `Disabled`, permitiendo el inicio sin certificado; `Require` devuelve el SQLSTATE `28000` para un `StartupMessage` en texto plano.
- Los certificados TLS se sustituyen dinámicamente por núcleo mediante `TlsAcceptorSlot`; SIGHUP activa la relectura del archivo, mientras que los intercambios de claves en curso continúan con el certificado anterior.
- `PgStream` toma prestado un bloque de 4 KiB del grupo de búferes solo en la primera lectura; los marcos normales no se copian. No se mantienen búferes de lectura/escritura en estado inactivo; la espera inactiva envuelve únicamente `AsyncReadable::readable()`, y un tiempo de espera no cancela una `io.read` en curso.
- Tanto las conexiones en texto plano como las de kTLS pueden deshidratarse a `IdleState` mediante `into_idle` y estacionarse en `hio::idle::IdleTcpSet`; `from_idle` reanuda las lecturas posteriores y devuelve `WouldBlock` cuando quedan bytes en el búfer. La primera lectura en texto plano pasa por `recv_managed()`.
- `CancelHub` redirige `CancelReq` al núcleo de la sesión mediante `pid % core_cnt`; `CancelRegistry` almacena únicamente un MAC con clave de 16 bytes, y `derive_cancel_secret` deriva claves de forma sin estado a partir de `pid`, la generación de la conexión y la versión del protocolo.
- `Shutdown` se activa mediante `watch_shutdown_with` y la difusión de cierre de `hio::chan`; `wait()` no utiliza ningún intervalo de sondeo.
- El cliente unifica el establecimiento de conexiones mediante `connect_tcp` (Happy Eyeballs v2) y `connect_uds`; `PgReplClient` proporciona conexiones salientes de replicación lógica.

## Uso

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Ecos cada trama de protocolo después del paquete de inicio.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Escribe de inmediato cuando no hay lecturas pendientes, evitando ACKs retardados.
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

Para entornos de ejecución multinúcleo, utilice `#[hio::main(core_cnt = 2, mode = "each")]`; cada núcleo ejecuta la misma lógica de vinculación para compartir la dirección. Consulte `examples/echo.rs` para un ejemplo completo.

## API

### Escucha

- `Listener::bind_tcp`: vincula TCP mediante `bind_reused`; varios núcleos pueden vincular la misma dirección.
- `Listener::bind_uds`: vincula un socket de dominio Unix; `uds_path(port)` devuelve la ruta predeterminada de PostgreSQL.
- `Listener::accept`: acepta una conexión y completa la negociación de `SSLRequest`/TLS según sea necesario, devolviendo `Incoming::Conn` o `Incoming::Cancel`.
- `Listener::serve`: gestiona cada sesión de forma síncrona; las sesiones concurrentes se distribuyen uniformemente a `anydb_net::CoreServer`.
- `NetCfg`: configura los canales de tramas, TLS, `TlsMode`, enrutamiento de cancelación, tiempo de espera de inicio y `TCP_NODELAY` (activado por defecto); `tcp_defer_accept`, `keep_alive` y `tcp_user_timeout` se corresponden con `TCP_DEFER_ACCEPT`, `TCP_KEEP*` y `TCP_USER_TIMEOUT` respectivamente, todos desactivados por defecto—si el backend no admite una opción, se registra un log de depuración sin interrumpir las aceptaciones; `effective_tls_mode` informa la política real de aplicación.
- Los listeners no establecen `SO_RCVBUF`/`SO_SNDBUF`; los búferes de recepción y envío se dejan al ajuste automático del kernel.

### Sesiones

- `Conn::read_startup`: lee el paquete de inicio.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: E/S de tramas tipadas.
- `PgStream::buffered_in`: número de bytes de solicitud almacenados en búfer pero aún no consumidos.
- `PgStream::pending_out`: número de bytes de respuesta pendientes de vaciado.
- `Conn::into_idle` / `Conn::from_idle`: deshidrata y restaura las conexiones inactivas; `PgStream::into_idle` devuelve `Error::IdleWouldBlock` cuando todavía hay búferes de envío o recepción.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: TLS en texto plano, mixto y forzado; `Require` rechaza el inicio en texto plano y se mapea a `28000`.
- `TlsSource::pem` / `der`: origen del certificado, compatible con archivos PEM o DER generados en tiempo de ejecución.
- `TlsAcceptorSlot::new` / `with_pool`: crea un aceptador para este núcleo, compartiendo un grupo de búferes.
- `TlsAcceptorSlot::reload` / `install`: recarga o reemplaza el certificado.
- `TlsAcceptorSlot::arm_reload`: reemplazo en caliente automático al recibir SIGHUP.

### Cancelación y cierre

- `CancelReq`: un POD de tamaño fijo que contiene un pid, la longitud de la clave y un búfer de clave de 256 bytes; `new` valida entre 4 y 256 bytes, `secret_slice` devuelve el prefijo válido.
- `CancelHub::new`: crea una bandeja de entrada sin bloqueo para cada núcleo.
- `CancelHub::pid_for` / `owner_of` / `route`: asigna, localiza y enruta un `CancelReq` completo mediante pid; `route_u32` es compatible con llamadas antiguas de clave nula.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registra una sesión en este núcleo con validación de tiempo constante; las entradas almacenan solo un MAC de 16 bytes; `register_u32` es compatible con llamadas antiguas.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: deriva sin estado una `CancelKey` a partir de `pid`, `conn_epoch` y la versión del protocolo; las sesiones inactivas no necesitan almacenar claves.
- `is_ktls_close_notify`: detecta `EIO` en los límites de los registros kTLS.
- `serve_cancel`: consume las solicitudes de cancelación en el núcleo donde reside la sesión; los fallos de validación no activan `AbortToken`.
- `Shutdown`: clona el cierre compartido de SIGINT/SIGTERM y la difusión de cierre; `wait` bloquea de forma impulsada por eventos, `trigger` lo inicia manualmente.

### Cliente

- `connect_tcp`: Happy Eyeballs v2, resuelve primero el nombre de host para pila dual y luego intercala las conexiones.
- `connect_uds`: se conecta a un socket local.
- `dial`: selecciona uniformemente según `Endpoint`.
- `ReplCfg`, `PgReplClient`: inicio con `replication=database`, autenticación SCRAM-SHA-256, TLS de espacio de usuario opcional (sin extracción de clave); `start_replication` envía `START_REPLICATION` y consume hasta `CopyBothResponse`, luego intercambia `XLogData`, `PrimaryKeepalive` y `StandbyStatusUpdate`; `stream_mut` permite que otros comandos de replicación reutilicen el mismo canal de marcos.

## Puntos destacados del diseño

Los búferes de lectura se toman en préstamo desde `BufPool`: el primer bloque es fijo de 4 KiB y, cuando un marco llega dentro de una o dos lecturas, se toma en préstamo directamente sin copia por marco. Los marcos que exceden el límite de 64 KiB del pool recurren a un búfer de pila, cuya capacidad se duplica en función del tamaño actual y las lecturas tienen un coste amortizado O(n); tras el consumo completo, los búferes que superan 4 bloques de lectura se liberan. Los búferes de escritura se devuelven inmediatamente después del flush y las conexiones en estado inactivo no retienen búferes de espacio de usuario.

Las escrituras se agrupan por marco. Cuando un lote excede la capacidad del primer segmento, se abre un segundo segmento en lugar de copiar todo el primer segmento a un búfer más grande; el flush pasa ambos segmentos a una sola llamada `writev` mediante `hio_buf::IoPair`, de modo que las respuestas por tuberización suelen dar lugar a una sola llamada al sistema.

Las configuraciones de TLS se mantienen en rustls detrás de un `Arc`—el único límite compartido en este crate; una vez establecida la conexión, cada núcleo solo retiene `Rc<TlsAcceptor>` y `Rc<BufPool>`.

Las solicitudes de cancelación pueden llegar a cualquier núcleo; `CancelHub` selecciona una bandeja de entrada únicamente por pid, sin introducir bloqueos. El núcleo destino valida una MAC de 16 bytes o una clave derivada mediante comparación en tiempo constante, y solo tras la validación el `AbortSource` de este núcleo notifica a la sesión.

TLS directo usa `MSG_PEEK` para sondear un solo byte sin consumir la cola de recepción; handshakes, autenticación y marcos de replicación reutilizan todos el mismo `PgStream` y el pool de búferes por núcleo.
