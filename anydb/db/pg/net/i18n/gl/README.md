# anydb_pg_net

Capa de acceso de rede de anydb: cada núcleo de traballo de hio escoita de forma independente sockets TCP e de dominio Unix, completa a negociación de inicio de PostgreSQL e a actualización a TLS, e proporciona fluxos reutilizables con fragmentación, cancelación de rutas entre núcleos e apagado elegante.

Tempo de execución dun só núcleo baseado en [hio](https://atomgit.com/net3/hio), no que a ruta quente non comparte estado entre fíos. O apagado é impulsado por unha observación de sinais e unha difusión de peche con búfer cero, sen sondeo por temporización.

## Características

- Cada núcleo escoita a mesma dirección TCP con `bind_reused`, e o kernel distribúe as conexións entre as colas dos distintos núcleos; a mesma interface tamén admite sockets locais no formato `/tmp/.s.PGSQL.<port>`.
- O paquete de inicio acepta calquera subversión da versión principal 3; as subversións superiores a 3.2 déixanse ao servidor para que retroceda e envíe `NegotiateProtocolVersion`, sen que a capa de transporte o rexeite por adiantado.
- `SSLRequest` actualízase in situ a [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), e a conexión comparte o conxunto de búferes `NetCore::shared_pool()` deste núcleo.
- Cando o primeiro byte é `0x16`, trátase como TLS directo (`sslnegotiation=direct`): primeiro faise un peek para detectar, os bytes permanecen na cola de recepción do kernel e a capa TLS le directamente o ClientHello, sen necesidade de xuntar un prefixo nin agardar por `SSLRequest`.
- Ao activar a característica `tls` de `hio`, utilízase kTLS: unha vez completado o pregoamento, as claves de cifrado do tráfico pásanse ao kernel e o estado TLS do espazo de usuario redúzese a cero; o `-EIO` notificado polo kernel nos límites dos rexistros (o `close_notify` do extremo oposto) normalízase como un EOF normal.
- `NetCfg::tls_mode` ofrece `Disabled`, `Allow` e `Require`: cando non se configuran certificados, `Allow` degrádase a `Disabled` e permite iniciar sen ningún certificado; `Require` responde ao `StartupMessage` en texto plano con SQLSTATE `28000`.
- O certificado TLS pódese substituír en quente nun só núcleo mediante `TlsAcceptorSlot`; SIGHUP activa a relectura dos ficheiros, mentres que os pregoamentos en curso continúan usando o certificado anterior.
- `PgStream` só arrenda un bloque de 4 KiB do conxunto de búferes na primeira lectura; os fotogramas normais non se copian. En repouso non mantén búferes de lectura nin escritura, e a espera en repouso só envolve `AsyncReadable::readable()`; o tempo de espera esgotado non cancela un `io.read` en curso.
- As conexións en texto plano e con kTLS poden deshidratarse mediante `into_idle` ata `IdleState` e aparcarse en `hio::idle::IdleTcpSet`; `from_idle` reanuda as lecturas posteriores e, se aínda hai bytes no búfer, retorna `WouldBlock`. A primeira lectura dunha conexión en texto plano pasa por `recv_managed()`.
- `CancelHub` encamiña `CancelReq` ao núcleo no que se atopa a sesión mediante `pid % core_cnt`; `CancelRegistry` só conserva un MAC con clave de 16 bytes, e `derive_cancel_secret` pode derivar de forma sen estado a clave a partir do `pid`, da xeración da conexión e da versión do protocolo.
- `Shutdown` é activado por `watch_shutdown_with` e pola difusión de peche de `hio::chan`; `wait()` non establece ningún intervalo de sondeo.
- O cliente utiliza de forma unificada `connect_tcp` (Happy Eyeballs v2) e `connect_uds` para establecer a conexión; `PgReplClient` proporciona conexións de réplica lóxica de saída.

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
    // Se non hai solicitudes pendentes de lectura, escríbese a resposta de inmediato para evitar atrasar o ACK.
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

Nun tempo de execución multinúcleo, úsase `#[hio::main(core_cnt = 2, mode = "each")]`; cada núcleo executa o mesmo código de vinculación, o que permite reutilizar a dirección. O exemplo completo está en `examples/echo.rs`.

## Interfaces

### Escoita

- `Listener::bind_tcp`: vincula TCP con `bind_reused`; varios núcleos poden vincular a mesma dirección.
- `Listener::bind_uds`: vincula un socket de dominio Unix; `uds_path(port)` proporciona o camiño predeterminado de PostgreSQL.
- `Listener::accept`: acepta conexións e completa, se é necesario, a negociación de `SSLRequest`/TLS; retorna `Incoming::Conn` ou `Incoming::Cancel`.
- `Listener::serve`: procesa cada sesión de forma inline; as sesións concurrentes son xestionadas de maneira unificada por `anydb_net::CoreServer`.
- `NetCfg`: configura o canal de fotogramas, TLS, `TlsMode`, o encamiñamento de cancelación, o tempo de espera de inicio e `TCP_NODELAY` (activado por defecto); `tcp_defer_accept`, `keep_alive` e `tcp_user_timeout` mapean respectivamente `TCP_DEFER_ACCEPT`, `TCP_KEEP*` e `TCP_USER_TIMEOUT`. Están desactivados por defecto e, se o backend non admite a opción, só rexístrase un aviso de depuración sen interromper a aceptación; `effective_tls_mode` indica a política realmente aplicada.
- A escoita non establece `SO_RCVBUF`/`SO_SNDBUF`, senón que deixa que o kernel axuste automaticamente os búferes de envío e recepción.

### Sesións

- `Conn::read_startup`: le o paquete de inicio.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: lectura e escritura de fotogramas tipados.
- `PgStream::buffered_in`: número de bytes de solicitude xa almacenados no búfer pero aínda non consumidos.
- `PgStream::pending_out`: número de bytes de resposta pendentes de flush.
- `Conn::into_idle` / `Conn::from_idle`: deshidratación e recuperación de conexións inactivas; `PgStream::into_idle` retorna `Error::IdleWouldBlock` se aínda hai búferes de envío ou recepción.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: texto plano, mixto e TLS obrigatorio; `Require` rexeita o inicio en texto plano e mapea `28000`.
- `TlsSource::pem` / `der`：orixe do certificado; admite ficheiros PEM ou DER xerado en tempo de execución.
- `TlsAcceptorSlot::new` / `with_pool`：crea o acceptor deste núcleo e comparte o conxunto de búferes.
- `TlsAcceptorSlot::reload` / `install`：volve ler ou substitúe o certificado.
- `TlsAcceptorSlot::arm_reload`：recarga en quente automática mediante SIGHUP.

### Cancelación e apagado

- `CancelReq`：POD de tamaño fixo que inclúe o pid, a lonxitude da clave e un búfer de clave de 256 bytes; `new` valida entre 4 e 256 bytes, e `secret_slice` obtén o prefixo válido.
- `CancelHub::new`：crea unha caixa de entrada sen bloqueos para cada núcleo.
- `CancelHub::pid_for` / `owner_of` / `route`：asigna, localiza e enruta un `CancelReq` completo segundo o pid; `route_u32` é compatible coas chamadas antigas sen clave.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：rexistro de sesións deste núcleo e validación en tempo constante; as entradas almacenan unicamente un MAC de 16 bytes; `register_u32` é compatible coas chamadas antigas.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：xera sen estado un `CancelKey` a partir de `pid`, `conn_epoch` e a versión do protocolo; as sesións inactivas non necesitan gardar a clave.
- `is_ktls_close_notify`：identifica o `EIO` que marca os límites dos rexistros kTLS.
- `serve_cancel`：consome as solicitudes de cancelación no núcleo onde se atopa a sesión; unha validación fallida non activa `AbortToken`.
- `Shutdown`：clona o pestillo compartido de SIGINT/SIGTERM e a difusión de peche; `wait` agarda mediante eventos, mentres que `trigger` actívaos manualmente.

### Cliente

- `connect_tcp`：Happy Eyeballs v2; primeiro resólvese o nome mediante ambas as pilas e despois compáranse as conexións de forma alternada.
- `connect_uds`：conéctase mediante un socket local.
- `dial`：selecciona de maneira unificada segundo o `Endpoint`.
- `ReplCfg`, `PgReplClient`：iníciase con `replication=database` e autenticación SCRAM-SHA-256; admite opcionalmente TLS no espazo de usuario, sen activar a extracción de claves; `start_replication` envía `START_REPLICATION` e consome ata `CopyBothResponse`; despois intercambia `XLogData`, `PrimaryKeepalive` e `StandbyStatusUpdate`; `stream_mut` permite que outros comandos de replicación reutilicen o mesmo canle de tramas.

## Aspectos clave do deseño

O búfer de lectura empréstase de `BufPool`: o primeiro bloque ten un tamaño fixo de 4 KiB; cando unha trama chega nunha ou dúas lecturas, empréstase directamente sen copiala por trama. As tramas que superen o límite de 64 KiB do conxunto recurren a un búfer de montón, cuxa capacidade se duplica segundo o tamaño actual, cunha lectura de custo amortizado O(n); unha vez consumido por completo, libéranse os búferes con máis de 4 bloques de lectura; os búferes de escritura devólvense inmediatamente despois do flush, e as conexións inactivas non ocupan búferes no espazo de usuario.

O lado de escritura acumula datos por lotes segundo as tramas. Cando un lote supera a capacidade do primeiro segmento, ábrese un segundo segmento sen copiar o primeiro por completo a un búfer maior; flush entrega ambos os segmentos a `hio_buf::IoPair` para realizar unha única `writev`, polo que a resposta en liña de montaxe adoita xerar só unha chamada ao sistema.

A configuración de TLS é mantida por rustls mediante `Arc`, que constitúe a única fronteira de compartición deste crate; unha vez establecida a conexión, cada núcleo conserva unicamente `Rc<TlsAcceptor>` e `Rc<BufPool>`.

As solicitudes de cancelación poden chegar a calquera núcleo; `CancelHub` selecciona a caixa de entrada unicamente segundo o pid, sen introducir bloqueos; o núcleo de destino valida en tempo constante o MAC de 16 bytes ou a clave derivada e, só se a validación é correcta, o `AbortSource` dese núcleo notifica a sesión.

O TLS directo usa `MSG_PEEK` para sondar unicamente un byte, sen consumir a cola de recepción; o manexo de man, a autenticación e as tramas de replicación reutilizan o mesmo `PgStream` e o conxunto de búferes por núcleo.
