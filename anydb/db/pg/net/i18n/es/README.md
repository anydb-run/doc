# anydb_pg_net

Capa de acceso de red de anydb: cada núcleo de trabajo de hio escucha de forma independiente sockets TCP y de dominio Unix, completa la negociación de arranque de PostgreSQL y la actualización a TLS, y proporciona flujos de fragmentos reutilizables, enrutamiento de cancelación entre núcleos y apagado elegante.

Entorno de ejecución de un solo núcleo basado en [hio](https://atomgit.com/net3/hio): la ruta crítica no comparte estado entre hilos. El apagado se activa mediante un watch de señales y una difusión de cierre con búfer cero, sin sondeo por temporizador.

## Características

- Cada núcleo escucha la misma dirección TCP con `bind_reused` y el kernel distribuye las conexiones entre las colas de los distintos núcleos; la misma interfaz también admite sockets locales en el formato `/tmp/.s.PGSQL.<port>`.
- El paquete de arranque acepta cualquier subversión de la versión principal 3; las subversiones superiores a 3.2 se delegan al servidor, que retrocede y envía `NegotiateProtocolVersion`; la capa de transporte no las rechaza anticipadamente.
- `SSLRequest` se actualiza in situ a [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); la conexión comparte el grupo de búferes `NetCore::shared_pool()` de su núcleo.
- Cuando el primer byte es `0x16`, se procesa como TLS directo (`sslnegotiation=direct`): primero se realiza una inspección con peek, los bytes permanecen en la cola de recepción del kernel y la capa TLS lee directamente el ClientHello, sin necesidad de concatenar prefijos ni esperar a `SSLRequest`.
- Al activar la característica `tls` de `hio`, se utiliza kTLS: una vez completado el handshake, las claves de tráfico se entregan al kernel y el estado TLS del modo usuario se reinicia; el kernel normaliza a un EOF habitual los `-EIO` notificados en los límites de registro (`close_notify` del par).
- `NetCfg::tls_mode` ofrece `Disabled`, `Allow` y `Require`: si no se configura ningún certificado, `Allow` degrada a `Disabled`, permitiendo iniciar sin certificados; `Require` devuelve el SQLSTATE `28000` para los `StartupMessage` en texto plano.
- Los certificados TLS se sustituyen en caliente por núcleo mediante `TlsAcceptorSlot`; SIGHUP activa la recarga de los archivos y los handshakes en curso continúan utilizando el certificado antiguo.
- `PgStream` solo alquila un bloque de 4 KiB del grupo de búferes en la primera lectura; los cuadros normales no se copian. En reposo no mantiene búferes de lectura ni escritura; la espera en reposo solo envuelve `AsyncReadable::readable()` y el tiempo de espera no cancela un `io.read` en curso.
- Las conexiones en texto plano y con kTLS pueden deshidratarse mediante `into_idle` hasta pasar a `IdleState` y estacionarse en `hio::idle::IdleTcpSet`; `from_idle` reanuda las lecturas posteriores y, si aún hay bytes en búfer, devuelve `WouldBlock`. La primera lectura en texto plano utiliza `recv_managed()`.
- `CancelHub` enruta los `CancelReq` al núcleo correspondiente a la sesión mediante `pid % core_cnt`; `CancelRegistry` solo conserva un MAC con clave de 16 bytes y `derive_cancel_secret` puede derivar de forma sin estado la clave a partir del `pid`, la generación de la conexión y la versión del protocolo.
- `Shutdown` se activa mediante `watch_shutdown_with` y la difusión de cierre de `hio::chan`; `wait()` no establece ningún intervalo de sondeo.
- Los clientes utilizan de forma unificada `connect_tcp` (Happy Eyeballs v2) y `connect_uds` para establecer la conexión; `PgReplClient` proporciona conexiones de replicación lógica salientes.

## Uso

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Eco de cada cuadro del protocolo tras el paquete de arranque.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Si no hay solicitudes pendientes de lectura, se responde inmediatamente para evitar retrasos en el ACK.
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

En un entorno multinúcleo, utilice `#[hio::main(core_cnt = 2, mode = "each")]`; cada núcleo ejecuta el mismo bloque de lógica de enlace y puede reutilizar la dirección. El ejemplo completo está en `examples/echo.rs`.

## Interfaz

### Escucha

- `Listener::bind_tcp`: enlaza TCP con `bind_reused`; varios núcleos pueden enlazar la misma dirección.
- `Listener::bind_uds`: enlaza un socket de dominio Unix; `uds_path(port)` proporciona la ruta predeterminada de PostgreSQL.
- `Listener::accept`: acepta conexiones y, si es necesario, completa la negociación de `SSLRequest`/TLS; devuelve `Incoming::Conn` o `Incoming::Cancel`.
- `Listener::serve`: gestiona cada sesión de forma integrada; las sesiones concurrentes se delegan a `anydb_net::CoreServer` para su planificación.
- `NetCfg`: configura el canal de cuadros, TLS, `TlsMode`, el enrutamiento de cancelación, el tiempo de espera de arranque y `TCP_NODELAY` (activado por defecto); `tcp_defer_accept`, `keep_alive` y `tcp_user_timeout` se mapean respectivamente a `TCP_DEFER_ACCEPT`, `TCP_KEEP*` y `TCP_USER_TIMEOUT`. Están desactivados por defecto y, si el backend no admite alguna opción, solo se registra un mensaje de depuración sin interrumpir la aceptación; `effective_tls_mode` indica la política realmente aplicada.
- La escucha no establece `SO_RCVBUF`/`SO_SNDBUF`; deja que el kernel ajuste automáticamente los búferes de recepción y envío.

### Sesión

- `Conn::read_startup`: lee el paquete de arranque.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: lectura y escritura de cuadros tipificados.
- `PgStream::buffered_in`: número de bytes de solicitud ya almacenados en búfer pero no consumidos.
- `PgStream::pending_out`: número de bytes de respuesta pendientes de flush.
- `Conn::into_idle` / `Conn::from_idle`: deshidratación y recuperación de conexiones inactivas; `PgStream::into_idle` devuelve `Error::IdleWouldBlock` si aún hay búferes de envío o recepción.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: texto plano, mixto y TLS obligatorio; `Require` rechaza el arranque en texto plano y mapea `28000`.
- `TlsSource::pem` / `der`: origen del certificado; admite archivos PEM o DER generados en tiempo de ejecución.
- `TlsAcceptorSlot::new` / `with_pool`: crea el acceptor de este núcleo y comparte el pool de búferes.
- `TlsAcceptorSlot::reload` / `install`: vuelve a leer o reemplaza el certificado.
- `TlsAcceptorSlot::arm_reload`: recarga en caliente automática mediante SIGHUP.

### Cancelación y apagado

- `CancelReq`: POD de tamaño fijo que incluye el pid, la longitud de la clave y un búfer de clave de 256 bytes; `new` valida entre 4 y 256 bytes, y `secret_slice` obtiene el prefijo válido.
- `CancelHub::new`: crea una bandeja de entrada sin bloqueos para cada núcleo.
- `CancelHub::pid_for` / `owner_of` / `route`: asigna, localiza y enruta un `CancelReq` completo según el pid; `route_u32` es compatible con las llamadas antiguas sin clave.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registro de la sesión de este núcleo y verificación de tiempo constante; las entradas almacenan únicamente un MAC de 16 bytes; `register_u32` es compatible con las llamadas antiguas.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: deriva sin estado un `CancelKey` a partir de `pid`, `conn_epoch` y la versión del protocolo; las sesiones inactivas no necesitan almacenar la clave.
- `is_ktls_close_notify`: identifica el `EIO` en los límites de los registros kTLS.
- `serve_cancel`: procesa las solicitudes de cancelación en el núcleo donde se encuentra la sesión; los fallos de validación no activan `AbortToken`.
- `Shutdown`: clona los cerrojos compartidos de SIGINT/SIGTERM y la difusión de cierre; `wait` espera de forma impulsada por eventos, mientras que `trigger` lo activa manualmente.

### Cliente

- `connect_tcp`: Happy Eyeballs v2; primero resuelve el nombre en ambos protocolos y luego compite de forma alternada.
- `connect_uds`: conexión mediante sockets locales.
- `dial`: selecciona de forma unificada según el `Endpoint`.
- `ReplCfg`, `PgReplClient`: se inicia con `replication=database` y autenticación SCRAM-SHA-256; admite opcionalmente TLS en modo usuario (sin habilitar la extracción de claves). `start_replication` envía `START_REPLICATION` y consume hasta `CopyBothResponse`; posteriormente envía y recibe `XLogData`, `PrimaryKeepalive` y `StandbyStatusUpdate`. `stream_mut` permite que otros comandos de replicación reutilicen el mismo canal de tramas.

## Puntos clave del diseño

El búfer de lectura se alquila a `BufPool`: el primer bloque es fijo y tiene 4 KiB. Cuando una trama llega en una o dos lecturas, se toma prestado directamente, sin generar copias por trama. Las tramas que superen el límite de 64 KiB del pool recurren a un búfer de heap, cuya capacidad se duplica según el tamaño actual; la lectura tiene un coste amortizado de O(n). Una vez consumido por completo, se liberan los búferes que excedan 4 bloques de lectura. Los búferes de escritura se devuelven inmediatamente después del flush, y las conexiones inactivas no consumen búferes en modo usuario.

El lado de escritura acumula datos por lotes según las tramas. Cuando un lote supera la capacidad del primer segmento, se abre un segundo segmento sin copiar el primero en su totalidad dentro de un búfer más grande. Al hacer flush, `hio_buf::IoPair` entrega ambos segmentos a una única llamada a `writev`; las respuestas en pipeline suelen generar solo una llamada al sistema.

La configuración de TLS es gestionada por rustls mediante `Arc`, que constituye el único límite de compartición de este crate. Una vez establecida la conexión, cada núcleo solo conserva un `Rc<TlsAcceptor>` y un `Rc<BufPool>`.

Las solicitudes de cancelación pueden llegar a cualquier núcleo. `CancelHub` solo selecciona la bandeja de entrada según el pid, sin introducir bloqueos. El núcleo de destino verifica mediante una comparación de tiempo constante un MAC de 16 bytes o una clave derivada; solo si la verificación tiene éxito, el `AbortSource` de ese núcleo notifica a la sesión.

El TLS directo utiliza `MSG_PEEK` para sondear únicamente un byte, sin consumir la cola de recepción. El handshake, la autenticación y las tramas de replicación reutilizan el mismo `PgStream` y el pool de búferes por núcleo.
