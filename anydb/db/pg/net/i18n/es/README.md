# anydb_pg_net

La capa de acceso a red de anydb: cada núcleo de trabajo de hio escucha de forma independiente en sockets TCP y de dominio Unix, completa la negociación de inicio de PostgreSQL y la actualización a TLS, y proporciona flujos enmarcados reutilizables, enrutamiento de cancelación entre núcleos y capacidad de apagado elegante.

Runtime monocúcleo basado en [hio](https://atomgit.com/net3/hio); las rutas calientes no comparten ningún estado entre hilos. El apagado se impulsa mediante la escucha de señales y una difusión de cierre con búferes en cero —sin necesidad de sondeo periódico.

## Características

- Cada núcleo escucha la misma dirección TCP mediante `bind_reused`; el kernel distribuye las conexiones en las colas de cada núcleo. La misma interfaz también admite sockets locales con la forma `/tmp/.s.PGSQL.<port>`.
- El paquete de inicio acepta cualquier versión secundaria del mayor 3; las versiones secundarias superiores a 3.2 se delegan al proceso de retroceso del servidor, que enviará `NegotiateProtocolVersion`. La capa de transporte no rechaza con anticipación.
- `SSLRequest` se actualiza in situ a [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); las conexiones comparten la piscina de búferes de `NetCore::shared_pool()` de cada núcleo.
- Cuando el primer byte es `0x16`, se trata de TLS directo (`sslnegotiation=direct`): primero se realiza una asomada (peek) para que estos bytes se mantengan en la cola de recepción del kernel; la capa TLS lee directamente el ClientHello, sin preámbulo concatenado ni espera a `SSLRequest`.
- Con el rasgo `tls` de `hio` habilitado, el tráfico usa kTLS: al completar el apretón de manos, las claves de tráfico se entregan al kernel y el estado TLS en espacio de usuario se pone a cero; el `-EIO` reportado por el kernel en el límite de registro (`close_notify` del extremo remoto) se normaliza como un EOF limpio.
- `NetCfg::tls_mode` ofrece `Disabled`, `Allow` y `Require`: si no hay certificados configurados, `Allow` degrada a `Disabled`, lo que permite un arranque sin certificados; para un `StartupMessage` en texto plano, `Require` devuelve SQLSTATE `28000`.
- Los certificados TLS se reemplazan en caliente por núcleo mediante `TlsAcceptorSlot`; SIGHUP dispara la relectura de archivos, mientras que los apretones de manos en curso continúan usando el certificado anterior.
- `PgStream` solo presta un bloque de 4 KiB del pool de buffers en la primera lectura; los marcos ordinarios no se copian. En estado inactivo no se retiene ningún buffer de lectura ni escritura; la espera inactiva solo envuelve `AsyncReadable::readable()` y el agotamiento del tiempo no cancela el `io.read` en curso.
- Tanto las conexiones en texto plano como las de kTLS pueden deshidratarse a `IdleState` mediante `into_idle` y estacionarse en `hio::idle::IdleTcpSet`; `from_idle` reanuda las lecturas posteriores y devuelve `WouldBlock` si aún hay bytes en el buffer. La primera lectura en texto plano pasa por `recv_managed()`.
- `CancelHub` enruta `CancelReq` al núcleo de sesión mediante `pid % core_cnt`; `CancelRegistry` solo almacena un MAC con clave de 16 bytes, mientras que `derive_cancel_secret` deriva la clave sin estado a partir de `pid`, la generación de conexión y la versión del protocolo.
- `Shutdown` se despierta mediante `watch_shutdown_with` y el cierre de broadcast de `hio::chan`; `wait()` no usa un intervalo de sondeo.
- El cliente unifica la lógica de marcado de `connect_tcp` (Happy Eyeballs v2) y `connect_uds`; `PgReplClient` proporciona conexiones de replicación lógica saliente.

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
    // Si no hay datos pendientes de lectura, confirmar de inmediato para evitar retrasos.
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

Para un runtime multinúcleo, use `#[hio::main(core_cnt = 2, mode = "each")]`; cada núcleo ejecuta la misma lógica de enlace para compartir la dirección. Vea el ejemplo completo en `examples/echo.rs`.

## API

### Escucha

- `Listener::bind_tcp`: enlaza TCP mediante `bind_reused`; varios núcleos pueden enlazar la misma dirección.
- `Listener::bind_uds`: enlaza un socket de dominio Unix; `uds_path(port)` genera la ruta predeterminada de PostgreSQL.
- `Listener::accept`: acepta una conexión y completa la negociación de `SSLRequest`/TLS según sea necesario, devolviendo `Incoming::Conn` o `Incoming::Cancel`.
- `Listener::serve`: procesa cada sesión en orden; las sesiones concurrentes se despachan de forma unificada a `anydb_net::CoreServer`.
- `NetCfg`: configura el canal de marcos, TLS, `TlsMode`, enrutamiento de cancelación, tiempo de espera de arranque y `TCP_NODELAY` (habilitado por defecto); `tcp_defer_accept`, `keep_alive` y `tcp_user_timeout` corresponden a `TCP_DEFER_ACCEPT`, `TCP_KEEP*` y `TCP_USER_TIMEOUT`, todos deshabilitados por defecto; si el backend no soporta una opción, solo se registra un log de depuración sin interrumpir la aceptación de conexiones; `effective_tls_mode` informa la política efectivamente vigente.
- El listener no establece `SO_RCVBUF`/`SO_SNDBUF`; los buffers de recepción y envío se dejan al ajuste automático del kernel.

### Sesiones

- `Conn::read_startup`: lee el paquete de arranque.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: E/S de cuadros con tipo.
- `PgStream::buffered_in`: número de bytes de petición ya búferizados pero aún no procesados.
- `PgStream::pending_out`: número de bytes de respuesta pendientes de volcar.
- `Conn::into_idle` / `Conn::from_idle`: extraer y restaurar el estado de conexión inactiva; si el búfer de envío o recepción aún contiene datos residuales, `PgStream::into_idle` devuelve `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: TLS en texto plano, mixto y obligatorio; `Require` rechaza el arranque en texto plano y se mapea a `28000`.
- `TlsSource::pem` / `der`: origen del certificado, compatible con archivos PEM o DER generados en tiempo de ejecución.
- `TlsAcceptorSlot::new` / `with_pool`: crea un aceptador TLS para este núcleo y comparte el pool de búferes.
- `TlsAcceptorSlot::reload` / `install`: recarga o sustituye los certificados.
- `TlsAcceptorSlot::arm_reload`: sustitución en caliente automática al recibir SIGHUP.

### Cancelación y cierre

- `CancelReq`: POD de tamaño fijo que contiene pid, la longitud de la clave y un búfer de clave de 256 bytes; `new` valida de 4 a 256 bytes y `secret_slice` devuelve el prefijo válido.
- `CancelHub::new`: crea una bandeja de entrada sin bloqueo para cada núcleo.
- `CancelHub::pid_for` / `owner_of` / `route`: asigna, localiza y enruta una `CancelReq` completa por pid; `route_u32` es compatible con llamadas antiguas sin clave.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registra la sesión en el núcleo actual con verificación en tiempo constante; la entrada solo almacena un MAC de 16 bytes; `register_u32` es compatible con llamadas antiguas.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: deriva `CancelKey` de forma sin estado a partir de `pid`, `conn_epoch` y la versión de protocolo; las sesiones inactivas no requieren almacenar la clave.
- `is_ktls_close_notify`: detecta `EIO` en los límites de registros kTLS.
- `serve_cancel`: procesa la solicitud de cancelación en el núcleo donde reside la sesión; un fallo de verificación no desencadena `AbortToken`.
- `Shutdown`: clona el cerrojo y la transmisión de cierre compartidos de SIGINT/SIGTERM; `wait` bloquea de forma basada en eventos y `trigger` lo dispara manualmente.

### Cliente

- `connect_tcp`: Happy Eyeballs v2; resuelve el nombre de host primero para soportar doble pila y luego establece las conexiones de forma intercalada.
- `connect_uds`: conecta al socket local.
- `dial`: selección uniforme basada en `Endpoint`.
- `ReplCfg`, `PgReplClient`: se inicia con `replication=database`, usa autenticación SCRAM-SHA-256, TLS opcional en espacio de usuario (sin extracción de claves); `start_replication` envía `START_REPLICATION` y consume hasta `CopyBothResponse`, luego intercambia `XLogData`, `PrimaryKeepalive` y `StandbyStatusUpdate`; `stream_mut` permite que otros comandos de replicación reutilicen el mismo canal de tramas.

## Puntos destacados del diseño

El búfer de lectura se alquila de `BufPool`: el primer bloque es fijo de 4 KiB; si la trama llega en uno o dos reads, se toma directamente sin copia por trama. Las tramas que superan el límite de 64 KiB del pool se reenvían a un búfer de pila, cuya capacidad crece al doble del tamaño actual, con una complejidad amortizada de O(n) en las lecturas; una vez consumido por completo, los búferes que exceden 4 bloques de lectura se liberan. El búfer de escritura se devuelve inmediatamente tras el refresco, y las conexiones inactivas no retienen ningún búfer de usuario.

La escritura se procesa en lotes por trama. Cuando un lote supera la capacidad del primer segmento, se abre un segundo segmento en lugar de copiar el primero en su totalidad a un búfer mayor; la operación de refresco entrega ambos segmentos a un único `writev` a través de `hio_buf::IoPair`, de modo que las respuestas en pipeline generalmente requieren una sola llamada al sistema.

La configuración TLS la mantiene rustls mediante `Arc` —este es el único punto de compartición en este crate; una vez establecida la conexión, cada core retiene solo `Rc<TlsAcceptor>` y `Rc<BufPool>`.

Una petición de cancelación puede caer en cualquier core; `CancelHub` selecciona la bandeja de entrada únicamente por pid, sin introducir ningún lock. El core de destino verifica el MAC o la clave derivada de 16 bytes mediante una comparación en tiempo constante, y solo tras la verificación exitosa el `AbortSource` de ese core notifica a la sesión.

El TLS directo usa `MSG_PEEK` para inspeccionar un solo byte sin consumir la cola de recepción; el handshake, la autenticación y las tramas de replicación reutilizan el mismo `PgStream` y el pool de búferes por core.
