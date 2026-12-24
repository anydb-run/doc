# anydb_pg_net

Camada de acesso à rede do anydb: cada núcleo de trabalho do hio monitora de forma independente sockets TCP e de domínio Unix, conclui a negociação de inicialização do PostgreSQL e a atualização para TLS, e fornece fluxos frameados reutilizáveis, roteamento de cancelamento entre núcleos e capacidade de desligamento elegante.

Tempo de execução de núcleo único baseado em [hio](https://atomgit.com/net3/hio); o caminho quente não compartilha nenhum estado entre as threads. O desligamento é acionado por monitoramento de sinais e transmissão de fechamento com buffer zero — sem necessidade de polling periódico.

## Recursos

- Cada núcleo monitora o mesmo endereço TCP por meio de `bind_reused`; o kernel distribui as conexões para as filas de cada núcleo. A mesma interface também suporta sockets locais no formato `/tmp/.s.PGSQL.<port>`.
- O pacote de inicialização aceita qualquer subversão da versão principal 3; subversões superiores a 3.2 são tratadas por meio de fallback pelo servidor, que enviará `NegotiateProtocolVersion`. A camada de transporte não rejeita antecipadamente.
- O `SSLRequest` é atualizado no local para [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); as conexões compartilham o pool de buffers `NetCore::shared_pool()` de cada núcleo.
- Quando o primeiro byte é `0x16`, trata-se de TLS direto (`sslnegotiation=direct`): primeiro ocorre um peek, mantendo esses bytes na fila de recebimento do kernel; a camada TLS lê diretamente o ClientHello, sem necessidade de concatenar prefixos ou aguardar o `SSLRequest`.
- Após ativar a feature `tls` do `hio`, o tráfego passa pelo kTLS: ao concluir o handshake, a chave de tráfego é entregue ao kernel e o estado TLS do espaço do usuário é zerado; o `-EIO` reportado pelo kernel nas fronteiras de registro (`close_notify` do par) é normalizado como um EOF limpo.
- `NetCfg::tls_mode` oferece `Disabled`, `Allow` e `Require`: quando nenhum certificado está configurado, `Allow` faz downgrade para `Disabled`, permitindo inicialização sem certificados; para `StartupMessage` em texto simples, `Require` retorna o SQLSTATE `28000`.
- Os certificados TLS são substituídos a quente por núcleo por meio de `TlsAcceptorSlot`; o SIGHUP aciona a releitura dos arquivos, enquanto os handshakes em andamento continuam usando o certificado antigo.
- O `PgStream` empresta um bloco de 4 KiB do pool de buffers apenas na primeira leitura; frames comuns não são copiados. Em estado ocioso, não mantém nenhum buffer de leitura ou escrita; a espera ociosa envolve apenas `AsyncReadable::readable()`, e o timeout não cancela um `io.read` em andamento.
- Tanto conexões em texto simples quanto conexões kTLS podem ser desidratadas para `IdleState` por meio de `into_idle` e estacionadas em `hio::idle::IdleTcpSet`; `from_idle` retoma as leituras subsequentes e, se ainda houver bytes no buffer, retorna `WouldBlock`. A primeira leitura em texto simples passa por `recv_managed()`.
- O `CancelHub` roteia `CancelReq` para o núcleo da sessão por meio de `pid % core_cnt`; o `CancelRegistry` armazena apenas um MAC de 16 bytes com chave, enquanto `derive_cancel_secret` deriva a chave de forma sem estado a partir do `pid`, da geração da conexão e da versão do protocolo.
- O `Shutdown` é despertado pela transmissão de fechamento de `watch_shutdown_with` e `hio::chan`; `wait()` não utiliza intervalos de polling.
- O cliente unificou a lógica de dial de `connect_tcp` (Happy Eyeballs v2) e `connect_uds`; o `PgReplClient` fornece uma conexão de réplica lógica de saída.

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
    // Quando não houver dados pendentes para leitura, escreva imediatamente para evitar atrasos na confirmação.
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

Para um tempo de execução multinúcleo, use `#[hio::main(core_cnt = 2, mode = "each")]`; cada núcleo executa a mesma lógica de bind para compartilhar o endereço. Consulte `examples/echo.rs` para um exemplo completo.

## API

### Escuta

- `Listener::bind_tcp`: faz o bind em TCP por meio de `bind_reused`; vários núcleos podem fazer o bind no mesmo endereço.
- `Listener::bind_uds`: faz o bind em um socket de domínio Unix; `uds_path(port)` gera o caminho padrão do PostgreSQL.
- `Listener::accept`: aceita uma conexão e conclui a negociação de `SSLRequest`/TLS conforme necessário, retornando `Incoming::Conn` ou `Incoming::Cancel`.
- `Listener::serve`: processa as sessões em sequência; as sessões concorrentes são todas distribuídas para `anydb_net::CoreServer`.
- `NetCfg`: configura o canal de frames, TLS, `TlsMode`, roteamento de cancelamento, timeout de inicialização e `TCP_NODELAY` (ativado por padrão); `tcp_defer_accept`, `keep_alive` e `tcp_user_timeout` correspondem, respectivamente, a `TCP_DEFER_ACCEPT`, `TCP_KEEP*` e `TCP_USER_TIMEOUT`, e todos são desativados por padrão — se o backend não suportar alguma opção, apenas um log de depuração é registrado, sem interromper a aceitação de conexões; `effective_tls_mode` informa a política efetivamente aplicada.
- O listener não define `SO_RCVBUF`/`SO_SNDBUF`; os buffers de recebimento e envio são ajustados automaticamente pelo kernel.

### Sessões

- `Conn::read_startup`: lê o pacote de dados de inicialização.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O de frames com tipo.
- `PgStream::buffered_in`: número de bytes de requisição já bufferizados, mas ainda não processados.
- `PgStream::pending_out`: número de bytes de resposta aguardando a gravação.
- `Conn::into_idle` / `Conn::from_idle`: extrai e restaura o estado da conexão ociosa; quando ainda houver dados residuais nos buffers de envio ou recebimento, `PgStream::into_idle` retorna `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: texto simples, modo híbrido e TLS obrigatório; `Require` recusa a inicialização em modo texto simples e mapeia para `28000`.
- `TlsSource::pem` / `der`: origem do certificado, suportando arquivos PEM ou DER gerados em tempo de execução.
- `TlsAcceptorSlot::new` / `with_pool`: cria um aceitador TLS para este núcleo, compartilhando um pool de buffers.
- `TlsAcceptorSlot::reload` / `install`: recarrega ou substitui os certificados.
- `TlsAcceptorSlot::arm_reload`: realiza substituição a quente automática ao receber SIGHUP.

### Cancelamento e encerramento

- `CancelReq`: POD de tamanho fixo, contendo pid, comprimento da chave e um buffer de chave de 256 bytes; `new` valida de 4 a 256 bytes, e `secret_slice` retorna o prefixo válido.
- `CancelHub::new`: cria uma caixa de entrada sem bloqueio para cada núcleo.
- `CancelHub::pid_for` / `owner_of` / `route`: aloca, localiza e roteia um `CancelReq` completo com base no pid; `route_u32` é compatível com chamadas antigas sem chave.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registra a sessão neste núcleo, com verificação em tempo constante; as entradas armazenam apenas um MAC de 16 bytes; `register_u32` é compatível com chamadas antigas.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: deriva um `CancelKey` de forma sem estado a partir de `pid`, `conn_epoch` e da versão do protocolo; sessões ociosas não precisam armazenar chave.
- `is_ktls_close_notify`: detecta `EIO` em limites de registro kTLS.
- `serve_cancel`: processa a solicitação de cancelamento no núcleo onde a sessão está localizada; falha de verificação não aciona `AbortToken`.
- `Shutdown`: clona o ferrolho compartilhado de SIGINT/SIGTERM e a difusão de encerramento; `wait` bloqueia de forma orientada a eventos, `trigger` aciona manualmente.

### Cliente

- `connect_tcp`: Happy Eyeballs v2, resolve primeiro o nome de host para suportar pilha dupla e, em seguida, estabelece conexões de forma intercalada.
- `connect_uds`: conecta-se a um socket local.
- `dial`: seleciona uniformemente com base no `Endpoint`.
- `ReplCfg`, `PgReplClient`: inicia com `replication=database`, usa autenticação SCRAM-SHA-256 e suporta opcionalmente TLS no espaço do usuário (sem extração de chaves); `start_replication` envia `START_REPLICATION` e consome até `CopyBothResponse`, trocando em seguida `XLogData`, `PrimaryKeepalive` e `StandbyStatusUpdate`; `stream_mut` permite que outros comandos de replicação reutilizem o mesmo canal de quadros.

## Destaques do design

Os buffers de leitura são alugados do `BufPool`: o primeiro bloco tem tamanho fixo de 4 KiB e, se o quadro chegar em uma ou duas leituras, é emprestado diretamente, sem copiar quadro a quadro. Quadros que excedem o limite de 64 KiB do pool fazem fallback para um buffer de heap, cuja capacidade dobra a cada vez com base no tamanho atual, resultando em complexidade amortecida de O(n) para leitura; após o consumo total, buffers com mais de 4 blocos de leitura são liberados. Os buffers de escrita são devolvidos imediatamente após o flush, e conexões ociosas não mantêm nenhum buffer no espaço do usuário.

A escrita é processada em lotes por quadro. Quando um lote excede a capacidade do primeiro segmento, alocase um segundo segmento em vez de copiar todo o primeiro para um buffer maior; o flush entrega ambos os segmentos a um único `writev` por meio de `hio_buf::IoPair`, de modo que respostas em pipeline geralmente exigem apenas uma chamada de sistema.

A configuração TLS é mantida por rustls em um `Arc` — esta é a única fronteira de compartilhamento neste crate; após o estabelecimento da conexão, cada núcleo mantém apenas `Rc<TlsAcceptor>` e `Rc<BufPool>`.

Solicitações de cancelamento podem chegar a qualquer núcleo; o `CancelHub` seleciona a caixa de entrada apenas com base no pid, sem introduzir nenhum bloqueio. O núcleo de destino valida um MAC de 16 bytes ou uma chave derivada por comparação em tempo constante e, somente após a validação bem-sucedida, notifica a sessão por meio do `AbortSource` desse núcleo.

O TLS direto usa `MSG_PEEK` para sondar um único byte sem consumir a fila de recebimento; handshakes, autenticação e quadros de replicação reutilizam o mesmo `PgStream` e o pool de buffers por núcleo.
