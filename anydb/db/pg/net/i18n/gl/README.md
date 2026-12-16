# A capa de acceso á rede de anydb: cada núcleo de traballador de hio escoita de forma independente en sockets TCP e de dominio Unix, completa a negociación de arranque de PostgreSQL e a actualización a TLS, e fornece fluxos empaquetados reutilizables, enrutamento de cancelación entre núcleos e apagado ordenado.

A capa de acceso á rede de anydb: cada núcleo de traballador de hio escoita de forma independente en sockets TCP e de dominio Unix, completa a negociación de arranque de PostgreSQL e a actualización a TLS, e fornece fluxos empaquetados reutilizables, enrutamento de cancelación entre núcleos e apagado ordenado.

Un tempo de execución de núcleo único baseado en [hio](https://atomgit.com/net3/hio); as rutas críticas non comparten estado entre fíos. O apagado está dirixido por observacións de sinais e unha difusión de peche sen búfer—sen sondeamento periódico.

## Características

- Cada núcleo escoita na mesma dirección TCP mediante `bind_reused`; o núcleo distribúe as conexións en colas por núcleo. A mesma interface tamén admite sockets locais da forma `/tmp/.s.PGSQL.<port>`.
- O paquete de arranque acepta calquera versión menor da versión maior 3; as versións menores superiores a 3.2 pásanse ao servidor como retiro, que envía `NegotiateProtocolVersion`. A capa de transporte non rexeita de antemán.
- `SSLRequest` actualízase no propio lugar a [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); as conexións comparten a piscina de búferes `NetCore::shared_pool()` por núcleo.
- Cando o primeiro byte é `0x16`, o TLS directo (`sslnegotiation=direct`) está en efecto: espéiase primeiro para que os bytes permanezan na cola de recepción do núcleo; a capa TLS lém o ClientHello directamente sen costura de prefixo nin agardando por `SSLRequest`.
- Coa funcionalidade `tls` de `hio` activada, o tráfico pasa por kTLS: cando a negociación está completada, as claves de tráfico pásanse ao núcleo e o estado TLS do espazo de usuario púñese a cero; o `-EIO` reportado polo núcleo nas fronteiras de rexistro (`close_notify` do par) normalízase a un EOF limpo.
- `NetCfg::tls_mode` ofrece `Disabled`, `Allow` e `Require`: cando non hai certificado configurado, `Allow` degrada a `Disabled`, permitindo un arranque sen certificados; `Require` devolve SQLSTATE `28000` para un `StartupMessage` en texto plano.
- Os certificados TLS cámbiense en quente por núcleo mediante `TlsAcceptorSlot`; SIGHUP activa unha relectura do ficheiro mentres que as negociacións en curso continúan co certificado antigo.
- `PgStream` toma prestado un bloco de 4 KiB da piscina de búferes só na primeira lectura; os marcos normais non se copian. Non se manteñen búferes de lectura/escritura en ociosidade; a espera ociosa envolve só `AsyncReadable::readable()`, e un tempo de espera non cancela un `io.read` en progreso.
- Tanto as conexións en texto plano como as kTLS poden deshidratarse a `IdleState` mediante `into_idle` e estacionarse en `hio::idle::IdleTcpSet`; `from_idle` retoma as lecturas seguintes e devolve `WouldBlock` cando queden bytes en búfer. A primeira lectura en texto plano pasa por `recv_managed()`.
- `CancelHub` enruta `CancelReq` ao núcleo da sesión mediante `pid % core_cnt`; `CancelRegistry` almacena unicamente un MAC con clave de 16 bytes, e `derive_cancel_secret` deriva as claves de forma sen estado a partir de `pid`, da xeración da conexión e da versión do protocolo.
- `Shutdown` actívase mediante `watch_shutdown_with` e a difusión de pechadura de `hio::chan`; `wait()` non utiliza ningún intervalo de sondeo.
- O cliente unifica as chamadas de `connect_tcp` (Happy Eyeballs v2) e `connect_uds`; `PgReplClient` proporciona conexións de replicación lóxica de saída.

## Uso

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Ecoa cada fotograma do protocolo despois do paquete de inicio.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Escribe de inmediato cando non hai lecturas pendentes, evitando un ACK atrasado.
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

Para entornos de execución multinúcleo, utilice `#[hio::main(core_cnt = 2, mode = "each")]`; cada núcleo executa a mesma lóxica de vinculación para compartir o enderezo. Consulte `examples/echo.rs` para ver un exemplo completo.

## API

### Escucha

- `Listener::bind_tcp`: vincula TCP mediante `bind_reused`; varios núcleos poden vincular o mesmo enderezo.
- `Listener::bind_uds`: vincula un socket de dominio Unix; `uds_path(port)` proporciona o enderezo predeterminado de PostgreSQL.
- `Listener::accept`: acepta unha conexión e completa a negociación de `SSLRequest`/TLS segundo sexa necesario, devolvendo `Incoming::Conn` ou `Incoming::Cancel`.
- `Listener::serve`: xestiona cada sesión de forma síncrona; as sesións concurrentes enrútanse uniformemente a `anydb_net::CoreServer`.
- `NetCfg`: configura os canles de fotogramas, TLS, `TlsMode`, o enrutamento de cancelación, o tempo de espera de inicio e `TCP_NODELAY` (activado por defecto); `tcp_defer_accept`, `keep_alive` e `tcp_user_timeout` correspóndense con `TCP_DEFER_ACCEPT`, `TCP_KEEP*` e `TCP_USER_TIMEOUT`, respectivamente, e están desactivados por defecto. Se o backend non admite unha opción, rexístrase un aviso de depuración sen interromper as aceptacións; `effective_tls_mode` indica a política de aplicación real.
- Os listeners non establecen `SO_RCVBUF`/`SO_SNDBUF`; os búferes de recepción e envío déixanse ao axuste automático do kernel.

### Sesións

- `Conn::read_startup`: le o paquete de inicio.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: E/S de fotogramas tipados.
- `PgStream::buffered_in`: número de bytes de solicitude almacenados en búfer pero aínda non consumidos.
- `PgStream::pending_out`: número de bytes de resposta pendentes de liberación.
- `Conn::into_idle` / `Conn::from_idle`: deshidrata e restaura as conexións inactivas; `PgStream::into_idle` devolve `Error::IdleWouldBlock` cando aínda hai bytes nos búferes de envío ou recepción.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: TLS en texto plano, mixto e obrigatorio; `Require` rexeita o inicio en texto plano e mapea a `28000`.
- `TlsSource::pem` / `der`: orixe do certificado, compatible con ficheiros PEM ou DER xerados en tempo de execución.
- `TlsAcceptorSlot::new` / `with_pool`: crea un aceptador para este núcleo, compartindo un conxunto de búferes.
- `TlsAcceptorSlot::reload` / `install`: recarga ou substitúe o certificado.
- `TlsAcceptorSlot::arm_reload`: substitución en quente automática ao recibir SIGHUP.

### Cancelación e peche

- `CancelReq`: un POD de tamaño fixo que contén un pid, a lonxitude da clave e un búfer de clave de 256 bytes; `new` valida entre 4 e 256 bytes, e `secret_slice` devolve o prefixo válido.
- `CancelHub::new`: crea unha caixa de entrada sen bloqueo para cada núcleo.
- `CancelHub::pid_for` / `owner_of` / `route`: asigna, localiza e encamiña un `CancelReq` completo mediante o pid; `route_u32` é compatible coas chamadas antigas sen clave.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: rexistra unha sesión neste núcleo con validación de tempo constante; as entradas almacenan unicamente un MAC de 16 bytes; `register_u32` é compatible coas chamadas antigas.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: deriva sen estado unha `CancelKey` a partir de `pid`, `conn_epoch` e a versión do protocolo; as sesións inactivas non necesitan almacenar claves.
- `is_ktls_close_notify`: detecta `EIO` nos límites dos rexistros de kTLS.
- `serve_cancel`: consome as solicitudes de cancelación no núcleo onde reside a sesión; os erros de validación non activan `AbortToken`.
- `Shutdown`: clona o interruptor compartido SIGINT/SIGTERM e a difusión de peche; `wait` bloquea de forma impulsada por eventos, mentres que `trigger` iníciase manualmente.

### Cliente

- `connect_tcp`: Happy Eyeballs v2; resolve primeiro o nome de host para pilas duais e, a continuación, intercala as conexións.
- `connect_uds`: conéctase a un socket local.
- `dial`: selecciona uniformemente segundo `Endpoint`.
- `ReplCfg`, `PgReplClient`: comezan con `replication=database`, autenticación SCRAM-SHA-256 e TLS opcional no espazo de usuario (sen extracción de claves); `start_replication` envía `START_REPLICATION` e consome ata `CopyBothResponse`, despois intercambia `XLogData`, `PrimaryKeepalive` e `StandbyStatusUpdate`; `stream_mut` permite que outros comandos de replicación reutilicen o mesmo canle de tramas.

## Aspectos destacados do deseño

Os búferes de lectura arrendanse a `BufPool`: o primeiro bloque está fixado en 4 KiB e, cando chega unha trama no prazo dunha ou dúas lecturas, empréstase directamente sen copiar por trama. As tramas que superen o límite de 64 KiB do conxunto recórrense a un búfer do montón, duplicando a capacidade segundo o tamaño actual e as lecturas consumindo O(n) amortizado; tras o consumo completo, libéranse os búferes que superen 4 bloques de lectura. Os búferes de escritura devólvense inmediatamente despois da descarga, e as conexións inactivas non conservan búferes no espazo de usuario.

As escrituras agrúpanse por trama. Cando un lote supera a capacidade do primeiro segmento, ábrese un segundo segmento en lugar de copiar todo o primeiro nun búfer máis grande; a descarga entrega ambos os segmentos a un único `writev` mediante `hio_buf::IoPair`, polo que as respostas encadeadas adoitan traducirse nunha única chamada ao sistema.

As configuracións TLS xéstanas rustls detrás dun `Arc`—o único límite compartido neste crate; unha vez establecida a conexión, cada núcleo conserva unicamente `Rc<TlsAcceptor>` e `Rc<BufPool>`.

As solicitudes de cancelación poden chegar a calquera núcleo; `CancelHub` selecciona unha caixa de entrada unicamente polo pid, sen introducir bloqueos. O núcleo de destino valida un MAC de 16 bytes ou unha clave derivada mediante comparación de tempo constante, e só tras a validación o `AbortSource` dese núcleo notifica a sesión.

O TLS directo emprega `MSG_PEEK` para sondar un único byte sen consumir a cola de recepción; os manexos de conexión, a autenticación e as tramas de replicación reutilizan o mesmo `PgStream` e o conxunto de búferes por núcleo.
