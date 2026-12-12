# anydbd

`anydbd` é o daemon de serviço do anydb: vincula listeners do PostgreSQL em `N` núcleos de trabalho, enquanto um núcleo Infra independente hospeda o CDC do catálogo, o GC e a faturação, fornecendo simultaneamente o endpoint de administração do Prometheus.

Destina-se a cenários que exigem a execução de serviços compatíveis com PostgreSQL multi-inquilino em uma única máquina ou contêiner. Cada núcleo de trabalho vincula seu próprio listener `SO_REUSEPORT`, sem agendamento centralizado; cada sessão pertence a apenas um núcleo.

A inicialização de um cluster real usa `server::run_topology`: `anydb::run_topology` estabelece uma topologia de vínculo `N + 1` (núcleo Infra + núcleos de trabalho), em que cada núcleo de trabalho vincula seu próprio listener e o primeiro núcleo de trabalho também hospeda o endpoint de administração. A configuração `--mock` ainda usa o `serve` de thread única, para condução direta de testes determinísticos.

Ao habilitar simultaneamente múltiplos recursos de motor, o mesmo núcleo de trabalho, além de vincular o listener do PostgreSQL, também vincula as portas padrão dos demais motores conforme o descritor `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`); todos os protocolos compartilham o mesmo loop de eventos `hio`. O tratamento de protocolos de motores não-PostgreSQL será integrado pelos respectivos crates de serviço; a montagem atual é responsável pela escuta, pelo número de núcleos de trabalho e pela parada graciosa.

A funcionalidade `pg` ativa simultaneamente o serviço Wire e o endpoint de gerenciamento; ao ativar apenas `mariadb`, `oracle` ou `valkey`, o `serve` vincula-se somente à porta padrão do respectivo motor e o endpoint de gerenciamento fica indisponível. Cada funcionalidade individual pode ser compilada de forma independente, sem importar pilhas de protocolo irrelevantes.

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
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

O `--mock` utiliza um cluster determinístico em processo, adequado para desenvolvimento e testes de integração. Sem esse parâmetro, o sistema lê `--pd-endpoint-li`, resolve o keyspace via PD, descobre os stores e estabelece um cliente TiKV real.

Para encerrar o processo, use `SIGTERM` ou `SIGINT`: o serviço deixa de aceitar novas conexões, as conexões ociosas são encerradas após receberem `FATAL 57P01`; sessões ainda ativas aguardam no máximo `--shutdown-grace-ms` e, em caso de tempo esgotado, são revertidas por meio de um token de cancelamento e liberadas.

Os valores `anydb_conn{state="active"|"idle"}` em `/metrics` são obtidos de cada `ServerStat` e refletem o número atual de sessões e conexões estacionadas, e não a contagem de execuções de instruções.

## Linha de comando

- `--config <PATH>`: Lê o arquivo de configuração `.nt`.
- `--keyspace <NAME>`: Nome do keyspace da API v2; o padrão é `anydb`.
- `--keyspace-id <24-BIT>`: Identificador explícito do keyspace.
- `--auto-create-keyspace <true|false>`: Cria o keyspace via API v2 do PD caso ele não exista; o padrão é ativo; `false` explícito sobrescreve o valor padrão.
- `--worker-core-cnt <N>`: Número de núcleos de trabalho SQL; há ainda 1 núcleo Infra.
- `--pin-cpu-li <0,2,4>`: Lista explíc
- `--default-tenant-timeout <MS>`: modelo do período de criação para `CREATE TENANT`; o valor padrão `0` indica ausência de limite.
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
- `--mock`: utiliza um cluster determinístico dentro do processo.

A prioridade é fixa: linha de comando > arquivo `.nt` > padrão integrado.

## Arquivo de configuração

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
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
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` e `autoid.max_entry` são ambos utilizáveis e equivalentes.

`default_tenant_timeout` afeta apenas o modelo do período de criação quando o limite não é especificado explicitamente em `CREATE TENANT`, não sendo um teto rígido em tempo de execução.

## Interface de gerenciamento

- `GET /healthz`: verificação de prontidão, retorna `ok`.
- `GET /livez`: verificação de atividade, retorna `ok`.
- `GET /metrics`: dados em texto para Prometheus, incluindo número de conexões, latência do TSO, `slow_score` do TiKV, latência do CDC, escrita de faturamento, retrocesso de paging/bucket, resolução de bloqueios, retentativas de Region e latência de replicação. O número de conexões e a contagem de requisições vêm de contadores em tempo real dos núcleos de trabalho e mudam imediatamente após a consulta.

Cada conexão da interface de gerenciamento é processada em uma tarefa independente; a leitura do cabeçalho tem limite de tempo, o número de requisições simultâneas é limitado e clientes lentos não bloqueiam `/metrics`, `/healthz` ou `/livez`.

## Rede e kernel

O listener habilita `SO_REUSEPORT` e `TCP_DEFER_ACCEPT`, além de configurar keep-alive e, na medida do possível, `TCP_USER_TIMEOUT` para as conexões. Depende apenas do ajuste automático dos sysctls `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, sem restringir `SO_RCVBUF`, evitando desativar o ajuste automático da janela de recebimento.
