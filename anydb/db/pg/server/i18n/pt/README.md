# anydb_pg_server

Máquina de estados de sessão do PostgreSQL 19 no anydb: autenticação e login, encaminhamento dos protocolos SQL e de replicação, cinco tipos de timeout e suspensão de conexões ociosas.

## Que problema resolve

`pg/net` é responsável apenas pela troca de bytes e pelo handshake TLS; o motor expõe somente as interfaces SQL e de replicação, e entre os dois falta ainda uma camada de máquina de estados de protocolo. Este crate completa essa camada: ele interpreta `StartupMessage` como uma solicitação de login, conclui a autenticação SCRAM-SHA-256 por meio do roteamento por organização e, em seguida, despacha as mensagens subsequentes, conforme a sintaxe, para `SqlSessionSpi` ou `ReplHandlerSpi`.

A sessão permanece sempre no núcleo `hio` que aceitou a conexão. Em tempo de execução, não há travamentos entre núcleos, contadores atômicos nem estado de sessão compartilhado; conexões ociosas não mantêm nem tarefas nem temporizadores.

## Arquitetura

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> metadados de organização, banco de dados e papel
      |
      +-- SqlSessionSpi      consultas simples, consultas estendidas, execução e rollback
      +-- ReplHandlerSpi     comandos replication=database e fluxos CopyBoth
```

`Server<S, R, A>` parametriza três SPIs: `S` executa SQL, `R` processa replicação e `A` interpreta metadados de login e valida a cota de conexões. Além disso, `SessionOpenSpi` cria as instâncias de `S` e `R` após a autenticação bem-sucedida.

`Server::stat()` retorna o `ServerStat` deste núcleo, no qual `active()` indica o número de sessões registradas e `idle()` o número de conexões suspensas; ambos são contadores do tipo `Cell`, que o componente de gerenciamento no mesmo reactor pode ler diretamente.

## Desligamento elegante

Após a chegada de `stop`, a tarefa de aceitação encerra e `Server::run` executa as seguintes etapas:

1. retira cada conexão da tabela de conexões ociosas, envia `FATAL 57P01` (`terminating connection due to administrator command`), fecha a conexão e libera a vaga;
2. aguarda, durante `ServerCfg::shutdown_grace` (padrão de 30 segundos), que as sessões ativas concluam suas operações;
3. após o timeout, chama `CancelRegistry::abort_all` nas sessões ainda registradas para que o executor realize o rollback;
4. quando as sessões aguardam entre quadros, elas também escutam o token de cancelamento; assim, o desligamento ou o cancelamento podem despertar a leitura e forçar o rollback primeiro; as sessões que continuarem bloqueadas são canceladas pelo manipulador de tarefas, garantindo que o desligamento não aguarde indefinidamente.

## Uso

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// Construído uma vez por núcleo; CancelCfg é opcional e serve para CancelRequest entre núcleos.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_org: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // O listener é configurado e vinculado pelo chamador usando net; consulte examples e os testes de integração.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` transforma `Disabled` em "sem certificado, com resposta `N` a `SSLRequest`" e adia o rejeitamento de `Require` para a fase do pacote de inicialização, permitindo retornar `28000` ao cliente em vez de encerrar a conexão imediatamente.

## Inicialização e login

`StartupMessage` suporta `user`, `database`, `options`, `org` e `replication=database`.

A versão principal deve ser 3; se a versão secundária for superior a 3.2, ocorre um fallback para 3.2, seguido pelo envio de `NegotiateProtocolVersion`. Parâmetros de inicialização desconhecidos que começam com `_pq_.` também são respondidos por meio dessa mensagem, permitindo que o cliente identifique quais extensões de protocolo não foram aceitas.

A origem da organização é resolvida por prioridade:

1. `<org>.domain` do SNI TLS;
2. `options -c org=...` ou `-c anydb.org=...`;
3. nome de papel composto `<role>@<org>`;
4. organização padrão de uma implantação com organização única ou embarcada.

`EngineAuthSpi` retorna, por `(org_id, name)`, os papéis, bancos de dados e limites de tempo isolados por organização; em seguida, valida `min_nonzero(org.max_conn, database.max_conn, role.conn_limit)` e, em caso de excedente, retorna `53300`.

A autenticação utiliza sempre SCRAM-SHA-256; o verificador provém de `OrgRole.credential` do papel. Se o `rolvaliduntil` do papel (`OrgRole.valid_until_us`) já estiver expirado, a conexão é igualmente rejeitada com `28P01`; o cliente não consegue, com base nisso, distinguir entre senha incorreta e credencial expirada. Após o sucesso, são enviados, na sequência do PG 19, `server_version=19.0`, `server_version_num=190000`, a codificação, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` e `is_superuser`; em seguida, são enviados `BackendKeyData` e o primeiro `ReadyForQuery`.

`SessionIdentity` é escrito uma única vez durante a autenticação e compartilhado entre sessões ativas e suspensas por meio de `Rc<SessionIdentity>`; o nome do banco de dados nele contido é um nome simples, correspondente a `pg_database.datname` no diretório.

## Protocolo de consulta

Consultas simples são divididas pelos pontos e vírgulas de nível superior usando o analisador léxico de `anydb_parser`; assim, pontos e vírgulas dentro de aspas, referências com cifrão, comentários e strings com escape não são divididos incorretamente. Um erro em uma única instrução interrompe a execução das demais.

Consultas estendidas suportam `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` e `Sync`. Após um erro, as mensagens são ignoradas até que chegue um `Sync`; se `Execute` atingir `max_row`, retorna-se `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` retorna `25001` fora de um bloco de transação e, dentro de um bloco, encaminha a solicitação ao executor para associar o snapshot de todo o cluster.

## Encaminhamento de replicação

A conexão `replication=database` não é transferida integralmente para a camada de replicação. Cada fragmento de consulta simples é primeiro verificado quanto a ser um comando de replicação: `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION` e outros entram no `ReplHandlerSpi`, enquanto os demais permanecem como SQL. A mesma conexão pode executar sequencialmente `BEGIN`, `COPY ... TO STDOUT` e `START_REPLICATION`, adaptando-se ao `CreateSubscription` e ao tablesync do PG 19.

O fluxo retornado por `START_REPLICATION` é codificado como `CopyBothResponse`, `CopyData`, `CopyDone` e `CommandComplete`, sendo simultaneamente lido o `StandbyStatusUpdate` enviado pelo lado da assinatura.

## Limite de tempo

Os cinco GUCs são calculados por `EffectiveTimeout::resolve(session, org, database, role)`, adotando-se em cada camada o menor valor não nulo. `0` indica apenas que a camada não possui configuração e não pode desativar o limite de uma camada superior; não há um teto rígido global em tempo de execução.

| GUC | SQLSTATE | Nível |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, cronometrado apenas durante a espera real por bloqueio; em caso de expiração simultânea com a instrução, tem prioridade |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Limite de tempo, cancelamento e desconexão acionam primeiro o `AbortToken` e, em seguida, chamam `abort_and_rollback()` para liberar bloqueios pessimistas e transações não confirmadas.

Os limites de organização, banco de dados e papel são gravados em `SessionIdentity`, que é imutável, durante o login; após cada `SET`, são recalculados com base nesses limites. Uma conexão já autenticada precisa se reconectar para perceber reduções posteriores nos limites dos metadados.

A sessão também expõe `anydb.on_conflict_defer_autoid` (padrão `on`), respondido diretamente por `SET`, `SHOW` e `RESET`.

## Conexões ociosas

A sessão é desidratada quando está em `ReadyForQuery('I')` e os buffers de leitura e escrita estão vazios:

- O socket, juntamente com um `PgIdleSession` compacto, é armazenado no `anydb_net::IdleConnPool`; essa estrutura tem um limite máximo de 112 bytes, e as informações de autenticação são compartilhadas via `Rc<SessionIdentity>`, sem copiar a identidade;
- As conexões armazenadas não mantêm tarefas do executor, temporizadores ou registros de cancelamento ativos; apenas a origem do cancelamento e uma chave de comprimento fixo são mantidas em `IdleCancel`;
- `GucDelta` e `PrepTable` são mantidos sob demanda usando `Box`; em estado de hibernação profunda, são serializados como `DehydratedOverlay` e decodificados no momento da restauração;
- Uma varredura grosseira é executada uma vez por segundo para aplicar o `idle_session_timeout`; ao encontrar uma correspondência, a conexão é recuperada e um `FATAL 57P05` é enviado;
- Quando a conexão se torna legível novamente, ela é retirada do conjunto de conexões ociosas, o executor é reaberto, os GUCs e as instruções preparadas nomeadas são restaurados, e o processamento de mensagens é retomado. Os caminhos de recuperação e fechamento reutilizam o `StreamCfg` do listener, sem retornar à configuração padrão.

Sockets locais não possuem um caminho de armazenamento, portanto `ServerCfg.idle_park` é desativado automaticamente para eles, mantendo as sessões ativas.

## Cancelamento

Conexões ativas armazenam no `CancelRegistry` um MAC de comprimento fixo da chave. O protocolo 3.0 usa uma chave de 4 bytes, enquanto o protocolo 3.2 usa uma chave derivada de 16 bytes; a verificação é sempre realizada em tempo constante.

Conexões ociosas não mantêm entradas no `CancelRegistry`, apenas um item armazenado contendo a origem do cancelamento e uma chave de comprimento fixo: quando um `CancelRequest` chega, a chave é derivada novamente com base em `pid`, `conn_epoch` e versão do protocolo, e então comparada. O cancelamento é entregue ao núcleo ao qual a conexão pertence através do `CancelHub`, despertando a instrução em espera; conexões armazenadas recebem `57014` na próxima varredura e são fechadas.

## Segurança da transmissão

- `Disabled`: sem certificado, o `SSLRequest` responde com `N` e aceita texto simples.
- `Allow`: o mesmo listener aceita simultaneamente texto simples e TLS, suportando o início com `0x16` do TLS direto do PG 17 e o descarregamento de TLS pelo kernel.
- `Require`: a inicialização sem criptografia retorna `28000`; o `require_tls` da organização também retorna `28000`.

O SNI é passado pelo componente de integração de transporte durante `serve_conn`. O listener atual de `pg/net` não expõe o SNI; em produção, a entrada utiliza a organização padrão ou `options`/nome de papel composto para realizar o roteamento; nos testes, o SNI é passado diretamente para sobrescrever a prioridade.

## Testes

Os testes de integração usam conexões TCP e TLS reais de loopback e implementam executores simulados para três SPIs:

- Inicialização, picos de parâmetros, `user@org`, `options`, SNI, SCRAM e `28P01`;
- Parada em erro com múltiplas instruções, campos completos de `ErrorResponse`, estado de consulta estendida `'E'` e recuperação com `Sync`, `PortalSuspended`;
- Mistura de SQL e comandos de replicação na mesma conexão com `replication=database`;
- Cinco limites de tempo, limites organizacionais e contorno de valores nulos, fechamento com FATAL;
- Os dois caminhos de `CancelRequest` — ativo e armazenado —, chaves incorretas, protocolos 3.0 e 3.2;
- Armazenamento/recuperação no `IdleTcpSet`, restauração de GUCs e instruções preparadas, serialização da página de hibernação profunda;
- Upgrade para TLS, TLS direto e resposta `N` com `Disabled`.

Executar:

```text
cargo nextest run -p anydb_pg_server
```
