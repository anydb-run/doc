# anydbd

`anydbd` é o daemon de serviço do anydb: vincula listeners do PostgreSQL em `N` núcleos de trabalho, enquanto um núcleo Infra independente hospeda o CDC do catálogo, o GC e a faturação, fornecendo simultaneamente o endpoint de administração do Prometheus.

Destina-se a cenários em que é necessário executar, em uma máquina única ou dentro de um contêiner, um serviço compatível com PostgreSQL para múltiplas organizações. Cada núcleo de trabalho está associado ao seu próprio listener `SO_REUSEPORT`, sem agendamento central; cada sessão pertence a apenas um núcleo.

Na inicialização de um cluster real, o fluxo passa por `server::run_topology`: `anydb::run_topology` estabelece uma topologia de binding `N + 1` (núcleo Infra + núcleos de trabalho), em que cada núcleo de trabalho está associado ao seu próprio listener e o primeiro núcleo de trabalho também suporta a extremidade de administração.

Ao habilitar simultaneamente múltiplos recursos de motor, o mesmo núcleo de trabalho, além de vincular o listener do PostgreSQL, também vincula as portas padrão dos demais motores conforme o descritor `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`); todos os protocolos compartilham o mesmo loop de eventos `hio`. O tratamento de protocolos de motores não-PostgreSQL será integrado pelos respectivos crates de serviço; a montagem atual é responsável pela escuta, pelo número de núcleos de trabalho e pela parada graciosa.

A funcionalidade `pg` ativa simultaneamente o serviço Wire e o endpoint de gerenciamento; ao ativar apenas `mariadb`, `oracle` ou `valkey`, o `serve` vincula-se somente à porta padrão do respectivo motor e o endpoint de gerenciamento fica indisponível. Cada funcionalidade individual pode ser compilada de forma independente, sem importar pilhas de protocolo irrelevantes.

## Gestão de organizações e grupos de computação

Em implantações dedicadas, é possível definir `ANYDB_VALKEY_PLANE=sys` para abrir o diretório de organizações ou defini-lo como `usage` para abrir a consulta de uso da própria organização. As duas funcionalidades são implantadas separadamente, com espaços de chaves e credenciais independentes. Na inicialização, é obrigatório fornecer `ANYDB_VALKEY_PASSWORD`. Sem um uso definido, os listeners comuns não expõem esses comandos. `SELECT` não pode alternar o uso. Consulte a [interface de administração](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) para mais detalhes.

O estado de desativação da organização é armazenado no espaço de chaves do sistema. Quando os diretórios do PostgreSQL e do sistema estão separados, os nós de trabalho assinam adicionalmente os metadados das organizações e retomam a assinatura conforme o próprio progresso. O Valkey reutiliza o fluxo de alterações do sistema. Após o envio da desativação, cada nó fecha as conexões antigas somente ao receber a notificação. As contas de administração e de leitura de uso implantadas separadamente exigem revogação de privilégios em separado.

O protótipo utiliza novos formatos de registro de organizações e bancos de dados. Ao alternar de versão, é utilizado um espaço de chaves vazio para reinicializar os grupos de computação e as permissões das contas. O serviço não migra dados antigos automaticamente.

Defina simultaneamente `ANYDB_POLICY_SOCKET` e `ANYDB_POLICY_PASSWORD` para permitir que os núcleos de trabalho do PostgreSQL e do Valkey leiam o banco de administração via socket local. Primeiro, use `anydb_admin::AdminExt::set_policy_password` para habilitar a conta de somente leitura do serviço. A ausência de uma variável ou valor vazio resultará em erro. Se nenhuma das duas for definida, o grupo padrão local será usado, com um limite de tempo de CPU de 1 s por solicitação.

Cada núcleo de trabalho mantém um cache de limites de tempo por organização e por usuário vinculado. Usuários não vinculados pertencem ao grupo de somente leitura 1. A plataforma usa o número do grupo (numérico) para configurar o hash `group`, e as contas de organização são de somente leitura. Na primeira leitura, as solicitações concorrentes são consolidadas; em acerto de cache, não é necessário aguardar o banco de administração. Usuários ativos disparam uma atualização em segundo plano após o cache atingir 2,5 s e devem obter um novo valor após 5 s. Usuários inativos não disparam polling.

A leitura de grupo inclui espera na fila de até 2 s; a espera não conta para o CPU de negócio. Na ausência de uma política válida, a execução é recusada e o PostgreSQL faz rollback das transações abertas. Solicitações já iniciadas continuam usando o orçamento original. A configuração de grupos não altera as permissões do banco nem o histórico de uso.

## Plugins personalizados

O `ServerApp` carrega por padrão todas as extensões integradas ativadas pela funcionalidade atual e permite sobrepor extensões personalizadas. Plugins sem estado são instalados automaticamente no início pelo `with_auto_plugin`, enquanto o `with_plugin` apenas registra a extensão e aguarda o `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Exemplo de extensão personalizada")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Plugins que mantêm estado intra-núcleo, como `Rc` e `Cell`, devem usar `with_plugin_factory` ou `with_auto_plugin_factory`; a closure da fábrica é transmitida entre núcleos, a instância do plugin em si não exige `Send` e é reconstruída por cada núcleo de trabalho:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Um exemplo completo está em `examples/custom_plugin.rs`.

Extensões integradas desnecessárias podem ser removidas no `Cargo.toml`, mantendo-se as funcionalidades dos motores necessários:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Somente as extensões ativadas entre `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` e `hstore` são compiladas; as extensões não ativadas e suas dependências não são incluídas no binário.

## Compilação e execução

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Inicie o PD e o TiKV primeiro. Especifique o endereço do PD por meio de `--pd-endpoint-li` ou do arquivo de configuração. O serviço usa o PD para resolver o espaço de chaves e se conectar ao TiKV; na primeira criação do espaço de chaves, é necessário ativar `--auto-create-keyspace`.

Para encerrar o processo, use `SIGTERM` ou `SIGINT`: o serviço deixa de aceitar novas conexões, as conexões ociosas são encerradas após receberem `FATAL 57P01`; sessões ainda ativas aguardam no máximo `--shutdown-grace-ms` e, em caso de tempo esgotado, são revertidas por meio de um token de cancelamento e liberadas.

Os valores `anydb_conn{state="active"|"idle"}` em `/metrics` são obtidos de cada `ServerStat` e refletem o número atual de sessões e conexões estacionadas, e não a contagem de execuções de instruções.

### Compilação de depuração

Na área de trabalho, as compilações de desenvolvimento e teste de `anydb_srv` ativam otimização de nível 1, preservando as asserções de depuração e o unwind de exceção. Isso reduz a tabela de unwind da pilha na compilação de protocolo completo, evitando exceder o intervalo de deslocamento do formato compacto de unwind do macOS.

É possível compilar o servidor com `cargo build -p anydb_srv --all-features --bin anydbd` e, em seguida, executar `size -m target/debug/anydbd` para verificar o tamanho de `__eh_frame`.

## Linha de comando

- `--config <PATH>`: Lê o arquivo de configuração `.nt`.
- `--keyspace <NAME>`: Nome do keyspace da API v2; o padrão é `anydb`.
- `--keyspace-id <24-BIT>`: Identificador explícito do keyspace.
- `--auto-create-keyspace <true|false>`: Cria o keyspace via API v2 do PD caso ele não exista; o padrão é ativo; `false` explícito sobrescreve o valor padrão.
- `--worker-core-cnt <N>`: Número de núcleos de trabalho SQL; há ainda 1 núcleo Infra.
- `--pin-cpu-li <0,2,4>`: Lista explíc
- `--default-org-timeout <MS>`: modelo do período de criação para `CREATE ORG`; o valor padrão `0` indica sem limite.
- `--tls-mode <disabled|allow|require>`: modo de segurança de transporte; um valor explícito `disabled` não será reescrito como `allow` por um par de certificados.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: certificado e chave privada do servidor.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: endereços de escuta para tráfego em texto simples e TLS dedicado; ambos entram em vigor simultaneamente.
- `--admin-listen <ADDR>`: endereço do ponto de administração, padrão `127.0.0.1:9187`.
- `--pg-port <PORT>`: porta no nome do arquivo de socket local.
- `--uds-dir <DIR>`: diretório do socket local; ao ser definido, escuta adicionalmente em `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: período de tolerância para desligamento, padrão `30000`.
- `--grpc-compression <none|gzip>` e `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: compressão gRPC do TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: cache do AutoID.
- `--pd-endpoint-li <A,B>`: endereços do PD separados por vírgula.

A prioridade é fixa: linha de comando > arquivo `.nt` > padrão integrado.

## Arquivo de configuração

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` e `autoid.max_entry` são ambos utilizáveis e equivalentes.

`default_org_timeout` afeta apenas o modelo do período de criação quando `CREATE ORG` não especifica explicitamente um limite; não é um teto rígido em tempo de execução.

## Gravação em lote de uso

`usage.flush_interval_ms` controla o intervalo de escrita de uso no TiKV em segundo plano; o valor padrão é 60 s. As consultas verificam em tempo real o limite de CPU por grupo de computação. As duas configurações são independentes.

O banco de negócios agrega os nanossegundos de CPU das threads por número de usuário estável; usuários não identificados são listados separadamente. O armazenamento é calculado com base na variação líquida local de cada processo; a cada minuto, verifica-se se a variação atingiu 128 MB, e o saldo é submetido no início da hora UTC. O diretório de organizações e o banco dedicado à consulta de uso não são conectados à fila de faturamento. As estatísticas de diagnóstico exibidas pela interface de administração por papel não são mais gravadas no banco de faturamento.

O mesmo coletor consolida os incrementos de cada organização e inicia a contagem ao receber o primeiro. Consultas contínuas não adiam a submissão. Em inatividade, o uso do banco de dados não é gravado; cada nó de cada motor atualiza e envia o progresso de submissão apenas no início da hora. Quando os itens pendentes de escrita atingem metade da capacidade, em uma atualização explícita ou em desligamento normal, é tentada uma submissão antecipada. Cada atualização é dividida em blocos por espaço de chaves de destino; em caso de falha, o número do lote é reutilizado para nova tentativa.

O serviço PostgreSQL de um único loop de eventos coleta incrementos a cada 10 s junto com o heartbeat e verifica se o prazo foi atingido. Com a configuração padrão, um incremento que acabou de perder o heartbeat pode ter de aguardar cerca de 70 s antes de começar a ser gravado. O serviço multinúcleo desperta o coletor ao receber um incremento.

Na parada do PostgreSQL multinúcleo, os núcleos de trabalho aguardam a conclusão e recebem os incrementos restantes. O Valkey aguarda o registro da extremidade de escrita antes de iniciar o listener de negócios; na parada normal, aguarda no máximo 1 s para esvaziar a fila. Em caso de tempo limite excedido, ainda assim tenta submeter os dados recebidos e preserva o estado de relatório pendente. A saída anormal do processo pode resultar na perda de incrementos não submetidos. Reduzir o intervalo diminui a janela de risco durante a operação normal, mas também aumenta o número de escritas.

## Publicação de uso por banco

Um backend confiável chama `server::ledger::publish_database`, passando o armazenamento de uso do espaço de chaves de negócios, a conexão com o banco de faturamento, o comprovante de criação do banco verificado pelo diretório e `end_hour`. Cada banco é processado por uma tarefa de publicação em ordem cronológica. Consultas comuns não se conectam ao banco de faturamento.

- `end_hour` é a hora limite excluída da estatística. A acumulação é feita por mês natural UTC; a meia-noite do dia 1 do mês seguinte é usada para o fechamento contábil do mês anterior.
- O progresso dos nós é lido automaticamente a partir de uma instantânea do TiKV do motor de negócios. Nós em registro, ativos e com relatório pendente participam todos da verificação. A publicação é recusada quando a hora limite da solicitação excede o horário de confirmação do nó mais lento. Use `TiKvUsageStore::source_progress` para investigação. O agendamento automático em segundo plano e a correção de relatórios pendentes ainda estão pendentes de integração.
- O usuário padrão mantém valor zero mesmo em inatividade. Uso não atribuído é listado separadamente como número de usuário zero. O agregado e os detalhes de todo o banco provêm da mesma leitura e não podem ser cobrados em duplicidade. Em caso de falha na publicação, primeiro o mesmo lote é reenviado.

Execute `./app/admin/test.sh --ledger` na raiz do repositório. São necessárias a imagem de teste do Docker, o `valkey-server` e o `valkey-cli`. O caminho do programa pode ser especificado com `VALKEY_SERVER`. O script inicia instâncias temporárias do TiKV e do Valkey, valida a reprodução em nós duplos, a capacidade entre meses, a recusa de relatórios ausentes e as consultas somente leitura, e realiza a limpeza ao sair. Se `ANYDB_TEST_PD` for especificado, um cluster de teste externo será reutilizado e os dados de teste nele contidos serão mantidos.

## Validação da coleta de lixo em segundo plano do Valkey

Execute `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` e verifique se as tarefas acumuladas são esvaziadas após a reinicialização, se o processamento pode continuar imediatamente após cada rodada atingir o limite e se a varredura é interrompida em períodos de inatividade. Dados de pequeno volume são excluídos chave a chave; dados de grande volume podem ser consolidados na coleta. O teste deve verificar a fila de itens pendentes de coleta — não é possível deduzir o número de tarefas processadas nem o uso de armazenamento a partir da contagem de exclusões em lotes.

## Interface de gerenciamento

- `GET /healthz`: verificação de prontidão, retorna `ok`.
- `GET /livez`: verificação de atividade, retorna `ok`.
- `GET /metrics`: dados em texto para Prometheus, incluindo número de conexões, latência do TSO, `slow_score` do TiKV, latência do CDC, escrita de faturamento, retrocesso de paging/bucket, resolução de bloqueios, retentativas de Region e latência de replicação. O número de conexões e a contagem de requisições vêm de contadores em tempo real dos núcleos de trabalho e mudam imediatamente após a consulta.

Cada conexão da interface de gerenciamento é processada em uma tarefa independente; a leitura do cabeçalho tem limite de tempo, o número de requisições simultâneas é limitado e clientes lentos não bloqueiam `/metrics`, `/healthz` ou `/livez`.

## Rede e kernel

O listener habilita `SO_REUSEPORT` e `TCP_DEFER_ACCEPT`, além de configurar keep-alive e, na medida do possível, `TCP_USER_TIMEOUT` para as conexões. Depende apenas do ajuste automático dos sysctls `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, sem restringir `SO_RCVBUF`, evitando desativar o ajuste automático da janela de recebimento.
