# anydb_pg_net

Camada de acesso de rede do anydb: cada núcleo de trabalho do hio escuta de forma independente sockets TCP e de domínio Unix, conclui a negociação de inicialização do PostgreSQL e a atualização para TLS, e fornece fluxos de quadros reutilizáveis, roteamento de cancelamento entre núcleos e desligamento elegante.

Tempo de execução mononúcleo baseado em [hio](https://atomgit.com/net3/hio), em que o caminho quente não compartilha estado entre threads. O desligamento é acionado por watch de sinal e broadcast de fechamento com buffer zero, sem polling periódico.

## Recursos

- Cada núcleo usa `bind_reused` para escutar o mesmo endereço TCP; o kernel distribui as conexões entre as filas dos núcleos. A mesma interface também suporta sockets locais no formato `/tmp/.s.PGSQL.<port>`.
- O pacote de inicialização aceita qualquer subversão da versão principal 3; subversões superiores a 3.2 são delegadas ao servidor para fallback, que envia `NegotiateProtocolVersion`; a camada de transporte não rejeita antecipadamente.
- `SSLRequest` é atualizado in-place para [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); a conexão compartilha o pool de buffers `NetCore::shared_pool()` do próprio núcleo.
- Quando o primeiro byte é `0x16`, o tratamento segue TLS direto (`sslnegotiation=direct`): primeiro é feito um peek de sondagem, os bytes permanecem na fila de recebimento do kernel e a camada TLS lê diretamente o ClientHello, sem necessidade de concatenar prefixos ou aguardar `SSLRequest`.
- Com a feature `tls` do `hio` habilitada, o fluxo passa a usar kTLS: após a conclusão do handshake, as chaves de tráfego são entregues ao kernel e o estado TLS no espaço do usuário é zerado; o `-EIO` (do `close_notify` do par) reportado pelo kernel nas fronteiras dos registros é normalizado como EOF normal.
- `NetCfg::tls_mode` oferece `Disabled`, `Allow` e `Require`: sem certificado configurado, `Allow` degrada para `Disabled`, permitindo iniciar sem certificados; `Require` retorna SQLSTATE `28000` para `StartupMessage` em texto simples.
- Os certificados TLS são substituídos a quente por núcleo via `TlsAcceptorSlot`; SIGHUP aciona a relitura dos arquivos, enquanto os handshakes em andamento continuam usando o certificado antigo.
- `PgStream` só aluga um bloco de 4 KiB do pool de buffers na primeira leitura; quadros normais não são copiados. Em ociosidade, não mantém buffers de leitura ou escrita; a espera ociosa envolve apenas `AsyncReadable::readable()`, e o timeout não cancela um `io.read` em andamento.
- Conexões em texto simples e com kTLS podem ser desidratadas para `IdleState` via `into_idle` e inseridas no `hio::idle::IdleTcpSet`; `from_idle` retoma as leituras subsequentes e, se ainda houver bytes em buffer, retorna `WouldBlock`. A primeira leitura em texto simples utiliza `recv_managed()`.
- `CancelHub` roteia `CancelReq` para o núcleo da sessão com base em `pid % core_cnt`; `CancelRegistry` armazena apenas um MAC com chave de 16 bytes, e `derive_cancel_secret` pode derivar a chave de forma stateless a partir do `pid`, da geração da conexão e da versão do protocolo.
- `Shutdown` é despertado por `watch_shutdown_with` e pelo broadcast de fechamento de `hio::chan`; `wait()` não define intervalo de polling.
- O cliente usa de forma unificada `connect_tcp` (Happy Eyeballs v2) e `connect_uds` para conexão; `PgReplClient` fornece conexões de replicação lógica de saída.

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
    // Quando não há solicitações pendentes de leitura, escreve de volta imediatamente para evitar ACKs atrasados.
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

Em um ambiente multicore, use `#[hio::main(core_cnt = 2, mode = "each")]`; cada núcleo executa o mesmo trecho de lógica de binding, permitindo reutilizar o endereço. Veja `examples/echo.rs` para um exemplo completo.

## Interfaces

### Escuta

- `Listener::bind_tcp`: vincula TCP com `bind_reused`, permitindo que vários núcleos vinculem o mesmo endereço.
- `Listener::bind_uds`: vincula um socket de domínio Unix; `uds_path(port)` fornece o caminho padrão do PostgreSQL.
- `Listener::accept`: aceita conexões e, conforme necessário, conclui a negociação de `SSLRequest`/TLS, retornando `Incoming::Conn` ou `Incoming::Cancel`.
- `Listener::serve`: processa cada sessão inline; as sessões concorrentes são agendadas uniformemente por `anydb_net::CoreServer`.
- `NetCfg`: configura o canal de quadros, TLS, `TlsMode`, roteamento de cancelamento, timeout de inicialização e `TCP_NODELAY` (habilitado por padrão); `tcp_defer_accept`, `keep_alive` e `tcp_user_timeout` mapeiam, respectivamente, para `TCP_DEFER_ACCEPT`, `TCP_KEEP*` e `TCP_USER_TIMEOUT`, e ficam desativados por padrão. Se a opção não for suportada pelo backend, apenas um log de depuração é registrado, sem interromper o recebimento; `effective_tls_mode` indica a política efetivamente aplicada.
- A escuta não define `SO_RCVBUF`/`SO_SNDBUF`, deixando os buffers de envio e recebimento para o ajuste automático do kernel.

### Sessões

- `Conn::read_startup`: lê o pacote de inicialização.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: leitura e escrita de quadros tipados.
- `PgStream::buffered_in`: quantidade de bytes de solicitação já bufferizados, mas ainda não consumidos.
- `PgStream::pending_out`: quantidade de bytes de resposta aguardando flush.
- `Conn::into_idle` / `Conn::from_idle`: desidratação e recuperação de conexões ociosas; `PgStream::into_idle` retorna `Error::IdleWouldBlock` se ainda houver buffers de envio ou recebimento.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: texto simples, misto e TLS obrigatório; `Require` rejeita inicializações em texto simples e mapeia para `28000`.
- `TlsSource::pem` / `der`: fonte do certificado, suporta arquivo PEM ou DER gerado em tempo de execução.
- `TlsAcceptorSlot::new` / `with_pool`: cria o acceptor deste núcleo, compartilhando o pool de buffers.
- `TlsAcceptorSlot::reload` / `install`: recarrega ou substitui o certificado.
- `TlsAcceptorSlot::arm_reload`: troca a quente automática via SIGHUP.

### Cancelamento e desligamento

- `CancelReq`: POD de tamanho fixo, contendo pid, comprimento da chave e buffer de chave de 256 bytes; `new` valida de 4 a 256 bytes, e `secret_slice` obtém o prefixo válido.
- `CancelHub::new`: cria uma caixa de entrada sem bloqueio para cada núcleo.
- `CancelHub::pid_for` / `owner_of` / `route`: atribui, localiza e roteia o `CancelReq` completo com base no pid; `route_u32` é compatível com chamadas antigas sem chave.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registro da sessão deste núcleo e verificação de tempo constante; as entradas armazenam apenas um MAC de 16 bytes; `register_u32` é compatível com chamadas antigas.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: deriva de forma stateless um `CancelKey` com base em `pid`, `conn_epoch` e versão do protocolo; sessões ociosas não precisam armazenar a chave.
- `is_ktls_close_notify`: identifica o `EIO` nos limites dos registros kTLS.
- `serve_cancel`: consome a solicitação de cancelamento no núcleo onde a sessão está; falha de validação não aciona o `AbortToken`.
- `Shutdown`: clona a trava compartilhada de SIGINT/SIGTERM e o broadcast de desligamento; `wait` aguarda de forma orientada a eventos, e `trigger` aciona manualmente.

### Cliente

- `connect_tcp`: Happy Eyeballs v2, com resolução de nome em pilha dupla seguida de corrida intercalada.
- `connect_uds`: conexão por socket local.
- `dial`: seleção unificada com base no `Endpoint`.
- `ReplCfg`, `PgReplClient`: inicia com `replication=database` e autenticação SCRAM-SHA-256, com TLS opcional no espaço do usuário (sem habilitar extração de chaves); `start_replication` envia `START_REPLICATION` e consome até `CopyBothResponse`, trocando em seguida `XLogData`, `PrimaryKeepalive` e `StandbyStatusUpdate`; `stream_mut` permite que outros comandos de replicação reutilizem o mesmo canal de quadros.

## Pontos-chave do projeto

O buffer de leitura é alugado do `BufPool`: o primeiro bloco tem 4 KiB fixos e, quando um quadro chega em uma ou duas leituras, é emprestado diretamente, sem cópias por quadro. Quadros que excedem o limite de 64 KiB do pool recuam para um buffer de heap, cuja capacidade é dobrada em relação ao tamanho atual, com leitura em O(n) amortizado; após o consumo total, buffers com mais de 4 blocos de leitura são liberados, e os buffers de escrita são devolvidos imediatamente após o flush; conexões ociosas não consomem buffers no espaço do usuário.

O lado da escrita acumula dados em lotes por quadro. Quando um lote excede a capacidade do primeiro segmento, um segundo segmento é aberto, sem copiar todo o primeiro segmento para um buffer maior; o flush entrega os dois segmentos a uma única `writev` por meio de `hio_buf::IoPair`, de modo que a resposta em pipeline geralmente gera apenas uma chamada de sistema.

A configuração TLS é mantida pelo rustls em um `Arc`, que é a única fronteira de compartilhamento deste crate; após a criação da conexão, cada núcleo mantém apenas um `Rc<TlsAcceptor>` e um `Rc<BufPool>`.

Solicitações de

O TLS direto usa `MSG_PEEK` para sondar apenas um byte, sem consumir a fila de recebimento; o handshake, a autenticação e os quadros de replicação reutilizam o mesmo conjunto de `PgStream` e o pool de buffers por núcleo.
