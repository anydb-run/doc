# A capa de acceso á rede de anydb: cada núcleo de traballador de hio escoita de forma independente en sockets TCP e de dominio Unix, completa a negociación de arranque de PostgreSQL e a actualización a TLS, e fornece fluxos empaquetados reutilizables, enrutamento de cancelación entre núcleos e apagado ordenado.

Capa de acceso de rede de anydb: cada núcleo de traballo de hio escoita de forma independente sockets TCP e de dominio Unix, completa a negociación de inicio de PostgreSQL e a actualización a TLS, e fornece fluxos enmarcados reutilizables, enrutamento de cancelación entre núcleos e capacidade de apagado elegante.

Tempo de execución de un só núcleo baseado en [hio](https://atomgit.com/net3/hio); na ruta quente non se comparte ningún estado entre fíos. O apagado impúlsoa-se pola escuta de sinais e por unha difusión de peche de búfer baleiro — sen necesidade de sondeo periódico.

## Características

- Cada núcleo escoita a mesma dirección TCP mediante `bind_reused`; o kernel distribúe as conexións entre as colas dos distintos núcleos. A mesma interface tamén admite sockets locais do tipo `/tmp/.s.PGSQL.<port>`.
- O paquete de inicio acepta calquera subversión da versión principal 3; as subversións superiores a 3.2 entréganse ao servidor para retroceso, que enviará `NegotiateProtocolVersion`. A capa de transporte non as rexeitará por adiantado.
- `SSLRequest` actualízase in situ a [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); a conexión comparte o conxunto de búferes `NetCore::shared_pool()` de cada núcleo.
- Cando o primeiro byte é `0x16`, trátase de TLS directo (`sslnegotiation=direct`): primeiro faise unha inspección previa (`peek`) para que eses bytes permanezan na cola de recepción do kernel; a capa TLS le directamente o ClientHello, sen necesidade de xuntar un prefixo nin agardar por `SSLRequest`.
- Ao activar a funcionalidade `tls` de `hio`, o tráfico pasa por kTLS: unha vez completado o pregoamento, as claves de cifrado do tráfico entréganse ao kernel e límpase o estado TLS do espazo de usuario; o `-EIO` sinalado polo kernel nos límites dos rexistros (ante un `close_notify` do par) normalízase como un EOF limpo.
- `NetCfg::tls_mode` ofrece `Disabled`, `Allow` e `Require`: cando non se configuran certificados, `Allow` degrádase a `Disabled`, o que permite unha arrincada sen certificados; para un `StartupMessage` en texto claro, `Require` devolve o SQLSTATE `28000`.
- Os certificados TLS substitúense en quente por núcleo mediante `TlsAcceptorSlot`; SIGHUP obriga a volver ler os ficheiros, mentres que os pregoamentos en curso continúan empregando os certificados antigos.
- `PgStream` só toma un bloque de 4 KiB do conxunto de búferes na primeira lectura; as tramas habituais non se copian. En repouso non se conserva ningún búfer de lectura nin escritura; a espera en repouso só envolve `AsyncReadable::readable()`, e o esgotamento do tempo de espera non cancela ningún `io.read` en curso.
- Tanto as conexións en texto claro como as de kTLS poden deshidratarse mediante `into_idle` ata pasar a `IdleState` e quedar suspendidas en `hio::idle::IdleTcpSet`; `from_idle` reanuda as lecturas posteriores e, se aínda hai bytes nos búferes, devolve `WouldBlock`. A primeira lectura en texto claro pasa por `recv_managed()`.
- `CancelHub` encamiña os `CancelReq` ao núcleo da sesión mediante `pid % core_cnt`; `CancelRegistry` só almacena un MAC de 16 bytes con clave, mentres que `derive_cancel_secret` deriva a clave de forma sen estado a partir do `pid`, da xeración da conexión e da versión do protocolo.
- `Shutdown` é activado por `watch_shutdown_with` e pola difusión de peche de `hio::chan`; `wait()` non emprega intervalos de sondeo.
- O cliente unificou a lóxica de conexión de `connect_tcp` (Happy Eyeballs v2) e `connect_uds`; `PgReplClient` ofrece unha conexión de réplica lóxica de saída.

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
    // Cando non hai datos pendentes de lectura, escríbese de inmediato para evitar atrasos na confirmación.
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

Para un tempo de execución en varios núcleos, empregue `#[hio::main(core_cnt = 2, mode = "each")]`; cada núcleo executa a mesma lóxica de vinculación para compartir a dirección. Para un exemplo completo, consulte `examples/echo.rs`.

## API

### Escucha

- `Listener::bind_tcp`: vincula TCP mediante `bind_reused`; varios núcleos poden vincularse á mesma dirección.
- `Listener::bind_uds`: vincula un socket de dominio Unix; `uds_path(port)` xera o camiño predeterminado de PostgreSQL.
- `Listener::accept`: acepta unha conexión e completa a negociación de `SSLRequest`/TLS segundo sexa necesario, devolvendo `Incoming::Conn` ou `Incoming::Cancel`.
- `Listener::serve`: procesa as sesións por orde; as sesións concurrentes distribúense todas a `anydb_net::CoreServer`.
- `NetCfg`: configura o canle de tramas, TLS, `TlsMode`, o encamiñamento de cancelación, o tempo de espera de inicio e `TCP_NODELAY` (activado por defecto); `tcp_defer_accept`, `keep_alive` e `tcp_user_timeout` corresponden, respectivamente, a `TCP_DEFER_ACCEPT`, `TCP_KEEP*` e `TCP_USER_TIMEOUT`, e están desactivados por defecto. Se o backend non admite algunha opción, só rexístrase un log de depuración sen interromper a aceptación de conexións; `effective_tls_mode` informa da política realmente aplicada.
- O escoitador non establece `SO_RCVBUF`/`SO_SNDBUF`; os búferes de recepción e envío déixanse á optimización automática do kernel.

### Sesións

- `Conn::read_startup`: le o paquete de datos de inicio.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: E/S de tramas con tipo.
- `PgStream::buffered_in`: número de bytes de solicitudes xa almacenados no búfer pero aínda non procesados.
- `PgStream::pending_out`: número de bytes de resposta pendentes de ser enviados.
- `Conn::into_idle` / `Conn::from_idle`: extrae e recupera o estado dunha conexión inactiva; se aínda quedan datos nos búferes de envío ou recepción, `PgStream::into_idle` devolve `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: texto claro, mixto e TLS obrigatorio; `Require` rexeita o inicio en texto claro e mapea o erro a `28000`.
- `TlsSource::pem` / `der`: orixe do certificado, compatible con ficheiros PEM ou DER xerados en tempo de execución.
- `TlsAcceptorSlot::new` / `with_pool`: crea un aceptador TLS para este núcleo, compartindo o conxunto de búferes.
- `TlsAcceptorSlot::reload` / `install`: recarga ou substitúe os certificados.
- `TlsAcceptorSlot::arm_reload`: realiza unha substitución en quente automática ao recibir SIGHUP.

### Cancelación e peche

- `CancelReq`: POD de tamaño fixo que contén o pid, a lonxitude da clave e un búfer de clave de 256 bytes; `new` valida entre 4 e 256 bytes, e `secret_slice` devolve o prefixo válido.
- `CancelHub::new`: crea unha caixa de entrada sen bloqueos para cada núcleo.
- `CancelHub::pid_for` / `owner_of` / `route`: asigna, localiza e enruta un `CancelReq` completo segundo o pid; `route_u32` é compatible coas chamadas antigas sen clave.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: rexistra a sesión neste núcleo mediante unha comprobación de tempo constante; as entradas só almacenan un MAC de 16 bytes; `register_u32` é compatible coas chamadas antigas.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: deriva un `CancelKey` a partir de `pid`, `conn_epoch` e a versión do protocolo sen manter estado; as sesións inactivas non necesitan almacenar claves.
- `is_ktls_close_notify`: detecta `EIO` nos límites dos rexistros de kTLS.
- `serve_cancel`: procesa as solicitudes de cancelación no núcleo onde se atopa a sesión; as comprobacións fallidas non activan `AbortToken`.
- `Shutdown`: clona o pestillo compartido de SIGINT/SIGTERM e a difusión de peche; `wait` bloquea de maneira impulsada por eventos, mentres que `trigger` actívase manualmente.

### Cliente

- `connect_tcp`: Happy Eyeballs v2: primeiro resolve o nome de host para compatibilizarse con pilas duais e, a continuación, establece as conexións de maneira alternada.
- `connect_uds`: conéctase a un zócalo local.
- `dial`: selecciona de maneira uniforme segundo `Endpoint`.
- `ReplCfg`, `PgReplClient`: iníciase con `replication=database` e usa autenticación SCRAM-SHA-256, con TLS no espazo de usuario opcional (sen extracción de claves); `start_replication` envía `START_REPLICATION` e consome ata `CopyBothResponse`, tras o cal intercambia `XLogData`, `PrimaryKeepalive` e `StandbyStatusUpdate`; `stream_mut` permite que outros comandos de replicación reutilicen o mesmo canle de fotogramas.

## Aspectos destacados do deseño

Os búferes de lectura aréndanse a `BufPool`: o primeiro bloque ten un tamaño fixo de 4 KiB; se o fotograma chega tras unha ou dúas lecturas, empréstase directamente sen necesidade de copialo fotograma a fotograma. Os fotogramas que superen o límite de 64 KiB do conxunto recurren a búferes do montón, cuxa capacidade se duplica segundo o tamaño actual, cunha complexidade amortizada de lectura de O(n); unha vez consumidos por completo, libéranse os búferes que superen os 4 bloques de lectura. Os búferes de escritura devólvense inmediatamente despois de actualizarse, e as conexións inactivas non conservan ningún búfer no espazo de usuario.

A escritura procesase por lotes segundo fotogramas. Cando un lote supera a capacidade do primeiro segmento, ábrese un segundo en lugar de copiar o primeiro por completo a un búfer maior; a actualización entrega ambos os segmentos a un único `writev` mediante `hio_buf::IoPair`, polo que as respostas encadeadas adoitan requirir só unha chamada ao sistema.

A configuración de TLS é mantida por rustls mediante `Arc`, que constitúe a única fronteira de compartición deste crate; unha vez establecida a conexión, cada núcleo só conserva `Rc<TlsAcceptor>` e `Rc<BufPool>`.

As solicitudes de cancelación poden caer en calquera núcleo; `CancelHub` selecciona a caixa de entrada unicamente segundo o pid, sen introducir ningún bloqueo. O núcleo de destino comprueba mediante comparacións de tempo constante o MAC de 16 bytes ou a clave derivada, e só se a comprobación é correcta o `AbortSource` dese núcleo notifica a sesión.

O uso directo de TLS emprega `MSG_PEEK` para sondear un único byte sen consumir a cola de recepción; os manexos de conexión, a autenticación e os fotogramas de replicación reutilizan o mesmo `PgStream` e o conxunto de búferes por núcleo.
