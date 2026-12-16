# anydb_pg_net

Camada de acesso à rede do anydb: cada núcleo de worker hio escuta independentemente em sockets TCP e de domínio Unix, conclui a negociação de inicialização do PostgreSQL e a atualização para TLS, e fornece fluxos encapsulados reutilizáveis, roteamento de cancelamento entre núcleos e desligamento gracioso.

Um runtime de núcleo único baseado em [hio](https://atomgit.com/net3/hio); os caminhos críticos não compartilham estado entre threads. O desligamento é acionado por monitoramento de sinais e uma transmissão de fechamento com buffer zero — sem polling periódico.

## Recursos

- Cada núcleo escuta no mesmo endereço TCP por meio de `bind_reused`; o kernel distribui as conexões para as filas por núcleo. A mesma interface também suporta sockets locais no formato `/tmp/.s.PGSQL.<port>`.
- O pacote de inicialização aceita qualquer versão menor da versão principal 3; versões menores acima de 3.2 são encaminhadas ao servidor para fallback, que envia `NegotiateProtocolVersion`. A camada de transporte não rejeita conexões precoces.
- `SSLRequest` é atualizado in loco para [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); as conexões compartilham o pool de buffers `NetCore::shared_pool()` por núcleo.
- Quando o primeiro byte é `0x16`, o TLS direto (`sslnegotiation=direct`) está em vigor: realiza-se uma inspeção antecipada para que os bytes permaneçam na fila de recebimento do kernel; a camada TLS lê o ClientHello diretamente, sem concatenar prefixos ou aguardar o `SSLRequest`.
- Com o recurso `tls` do `hio` ativado, o tráfego passa pelo kTLS: após a conclusão do handshake, as chaves de tráfego são repassadas ao kernel e o estado TLS do espaço do usuário é zerado; `-EIO` reportado pelo kernel em limites de registro (`close_notify` do par) é normalizado para um EOF limpo.
- `NetCfg::tls_mode` oferece `Disabled`, `Allow` e `Require`: quando nenhum certificado está configurado, `Allow` degrada para `Disabled`, permitindo a inicialização sem certificado; `Require` retorna o SQLSTATE `28000` para uma `StartupMessage` em texto simples.
- Os certificados TLS são trocados dinamicamente por núcleo por meio de `TlsAcceptorSlot`; SIGHUP aciona a re-leitura do arquivo, enquanto os handshakes em andamento continuam com o certificado antigo.
- `PgStream` retira um bloco de 4 KiB do pool de buffers apenas na primeira leitura; quadros normais não são copiados. Nenhum buffer de leitura/escrita é mantido em estado ocioso; a espera ociosa envolve apenas `AsyncReadable::readable()`, e um timeout não cancela um `io.read` em andamento.
- Tanto conexões em texto simples quanto via kTLS podem ser desidratadas para `IdleState` por meio de `into_idle` e estacionadas em `hio::idle::IdleTcpSet`; `from_idle` retoma as leituras subsequentes e retorna `WouldBlock` quando ainda há bytes em buffer. A primeira leitura em texto simples passa por `recv_managed()`.
- O `CancelHub` encaminha `CancelReq` para o núcleo da sessão via `pid % core_cnt`; o `CancelRegistry` armazena apenas um MAC com chave de 16 bytes, e `derive_cancel_secret` deriva chaves de forma stateless a partir de `pid`, geração da conexão e versão do protocolo.
- O `Shutdown` é acionado por `watch_shutdown_with` e pela transmissão de fechamento do `hio::chan`; `wait()` não utiliza intervalo de polling.
- O cliente unifica as chamadas de `connect_tcp` (Happy Eyeballs v2) e `connect_uds`; o `PgReplClient` fornece conexões de replicação lógica de saída.

## Uso

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Ecoa cada quadro de protocolo após o pacote de inicialização.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Escreve de volta imediatamente quando não há leituras pendentes, evitando ACK atrasado.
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

Para runtimes multi-core, use `#[hio::main(core_cnt = 2, mode = "each")]`; cada núcleo executa a mesma lógica de bind para compartilhar o endereço. Consulte `examples/echo.rs` para um exemplo completo.

## API

### Escuta

- `Listener::bind_tcp`: faz o bind TCP via `bind_reused`; múltiplos núcleos podem fazer o bind no mesmo endereço.
- `Listener::bind_uds`: faz o bind de um socket de domínio Unix; `uds_path(port)` retorna o caminho padrão do PostgreSQL.
- `Listener::accept`: aceita uma conexão e conclui a negociação de `SSLRequest`/TLS conforme necessário, retornando `Incoming::Conn` ou `Incoming::Cancel`.
- `Listener::serve`: lida com cada sessão de forma síncrona; as sessões simultâneas são uniformemente encaminhadas para `anydb_net::CoreServer`.
- `NetCfg`: configura canais de quadros, TLS, `TlsMode`, roteamento de cancelamento, timeout de inicialização e `TCP_NODELAY` (habilitado por padrão); `tcp_defer_accept`, `keep_alive` e `tcp_user_timeout` mapeiam-se para `TCP_DEFER_ACCEPT`, `TCP_KEEP*` e `TCP_USER_TIMEOUT`, respectivamente, todos desativados por padrão — se o backend não suportar uma opção, um log de depuração é registrado sem interromper os accepts; `effective_tls_mode` informa a política de aplicação efetiva.
- Os listeners não definem `SO_RCVBUF`/`SO_SNDBUF`; os buffers de recebimento e envio são deixados para o ajuste automático do kernel.

### Sessões

- `Conn::read_startup`: lê o pacote de inicialização.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: E/S de frames tipados.
- `PgStream::buffered_in`: número de bytes de solicitação armazenados em buffer, mas ainda não consumidos.
- `PgStream::pending_out`: número de bytes de resposta aguardando flush.
- `Conn::into_idle` / `Conn::from_idle`: desidrata e restaura conexões ociosas; `PgStream::into_idle` retorna `Error::IdleWouldBlock` quando os buffers de envio ou recebimento ainda contêm dados.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: TLS em texto simples, misto e forçado; `Require` rejeita inicializações em texto simples e mapeia para `28000`.
- `TlsSource::pem` / `der`: origem do certificado, suportando arquivos PEM ou DER gerados em tempo de execução.
- `TlsAcceptorSlot::new` / `with_pool`: cria um acceptor para este core, compartilhando um pool de buffers.
- `TlsAcceptorSlot::reload` / `install`: recarrega ou substitui o certificado.
- `TlsAcceptorSlot::arm_reload`: substituição a quente automática ao receber SIGHUP.

### Cancelamento e desligamento

- `CancelReq`: um POD de tamanho fixo que carrega um pid, o comprimento da chave e um buffer de chave de 256 bytes; `new` valida de 4 a 256 bytes, e `secret_slice` retorna o prefixo válido.
- `CancelHub::new`: cria uma caixa de entrada sem bloqueio para cada core.
- `CancelHub::pid_for` / `owner_of` / `route`: aloca, localiza e roteia um `CancelReq` completo pelo pid; `route_u32` é compatível com chamadas mais antigas sem chave.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registra uma sessão neste core com validação de tempo constante; as entradas armazenam apenas um MAC de 16 bytes; `register_u32` é compatível com chamadas mais antigas.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: deriva sem estado um `CancelKey` a partir de `pid`, `conn_epoch` e da versão do protocolo; sessões ociosas não precisam armazenar chaves.
- `is_ktls_close_notify`: detecta `EIO` nos limites dos registros kTLS.
- `serve_cancel`: consome solicitações de cancelamento no core onde a sessão reside; falhas de validação não acionam `AbortToken`.
- `Shutdown`: clona o latch compartilhado de SIGINT/SIGTERM e a transmissão de desligamento; `wait` bloqueia de forma orientada a eventos, e `trigger` inicia manualmente.

### Cliente

- `connect_tcp`: Happy Eyeballs v2, resolve o hostname para pilha dupla primeiro e, em seguida, intercala as conexões.
- `connect_uds`: conecta-se a um socket local.
- `dial`: seleciona uniformemente com base no `Endpoint`.
- `ReplCfg`, `PgReplClient`: iniciam com `replication=database`, autenticação SCRAM-SHA-256 e TLS opcional no espaço do usuário (sem extração de chaves); `start_replication` envia `START_REPLICATION` e consome até `CopyBothResponse`, em seguida troca `XLogData`, `PrimaryKeepalive` e `StandbyStatusUpdate`; `stream_mut` permite que outros comandos de replicação reutilizem o mesmo canal de quadros.

## Destaques do projeto

Os buffers de leitura são locados a partir de `BufPool`: o primeiro bloco é fixo em 4 KiB e, quando um quadro chega dentro de uma ou duas leituras, é emprestado diretamente, sem cópia por quadro. Quadros que excedem o limite de 64 KiB do pool recorrem a um buffer de heap, com capacidade dobrando com base no tamanho atual e leituras em O(n) amortizado; após o consumo total, buffers com mais de 4 blocos de leitura são liberados. Os buffers de escrita são devolvidos imediatamente após o flush, e conexões ociosas não mantêm buffers no espaço do usuário.

As escritas são agrupadas por quadro. Quando um lote excede a capacidade do primeiro segmento, um segundo segmento é aberto em vez de copiar todo o primeiro para um buffer maior; o flush encaminha ambos os segmentos para um único `writev` por meio de `hio_buf::IoPair`, de modo que respostas em pipeline geralmente resultam em uma única chamada de sistema.

As configurações de TLS são mantidas pelo rustls atrás de um `Arc` — a única fronteira compartilhada neste crate; após a conexão ser estabelecida, cada núcleo retém apenas `Rc<TlsAcceptor>` e `Rc<BufPool>`.

Solicitações de cancelamento podem cair em qualquer núcleo; `CancelHub` seleciona uma caixa de entrada apenas pelo pid, sem introduzir travas. O núcleo de destino valida um MAC de 16 bytes ou uma chave derivada por meio de comparação de tempo constante e, somente após a validação, o `AbortSource` desse núcleo notifica a sessão.

O TLS direto usa `MSG_PEEK` para sondar um único byte sem consumir a fila de recebimento; handshakes, autenticação e quadros de replicação reutilizam todos o mesmo `PgStream` e o pool de buffers por núcleo.
