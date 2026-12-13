# AnyDB

O AnyDB é um banco de dados distribuído multiprotocolo escrito inteiramente em Rust, construído sobre o armazenamento de chave-valor [TiKV](https://github.com/tikv/tikv) e um agendamento sem bloqueios por núcleo, com compatibilidade nativa com os quatro protocolos PostgreSQL(PG), MariaDB(MySQL), Oracle(IvorySQL) e Valkey(Redis).

Ele converge múltiplos protocolos em uma única base de armazenamento distribuído, multilocatário e de medição de uso, eliminando a necessidade de manter clusters separados para diferentes motores; suporta, ao mesmo tempo, expansão horizontal suave em escalas de até dezenas de milhões e o gerenciamento de milhões de conexões ociosas.

Além de operar como instância primária independente, o AnyDB também pode ser montado diretamente como réplica de instâncias primárias existentes de PostgreSQL(PG), MariaDB(MySQL), Oracle e Valkey(Redis), para backup geográfico, balanceamento de consultas somente leitura e migração progressiva.

## Suporte a protocolos

O servidor habilita todos os protocolos por padrão, que podem ser selecionados conforme a necessidade por meio de recursos do Cargo; cada protocolo escuta em uma porta independente e isola seu próprio Keyspace por meio de um prefixo configurável, permitindo que um único cluster TiKV hospede várias instâncias AnyDB sem interferência mútua.

| Protocolo | Porta padrão | Recurso | Escopo de compatibilidade e replicação |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Protocolo PostgreSQL 19 e replicação lógica bidirecional com `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Protocolo MariaDB 11.8 e replicação bidirecional com Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Semântica conforme [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocolo TNS e fluxo de alterações lógicas |
| Valkey(Redis) | `6379` | `valkey` | Protocolo Valkey 9.2 (padrão RESP2, com suporte a `HELLO 3` para atualização a RESP3), Lua 5.1/Function (padrão RESP2, com suporte a `setresp(3)` para habilitar RESP3) e replicação `PSYNC2`/AOF |

Os testes de regressão ponta a ponta de compatibilidade do fluxo principal com aplicações de código aberto e ferramentas de administração estão localizados em [compat](https://atomgit.com/anydb/compat).

## Réplicas e backup geográfico

Por meio do acesso aos fluxos de replicação nativos de cada protocolo, o AnyDB pode sincronizar dados como réplica sem modificar a instância primária de negócio existente nem o código da aplicação:

- Backup e recuperação de desastres geográficos: assina as alterações da instância primária upstream entre datacenters e as persiste centralmente em um único cluster TiKV.
- Balanceamento de consultas somente leitura e relatórios: assume consultas de negócio somente leitura, exportações estatísticas e extração de backups, reduzindo a carga sobre a instância primária de origem.
- Prevenção de loops bidirecional e alternância gradual: evita replicação em loop por meio da identificação da origem das transações e suporta comparação de gravação dupla e simulações de alternância durante a migração.

## Multilocação e governança

- Isolamento de locatários e bancos de dados: suporta identificadores de locatário e de banco de dados em nível de `u64`; locatários ociosos ocupam apenas cerca de 1 KB de metadados, sem alocar threads independentes ou Regions vazias.
- Agendamento de conexões e desidratação: implementa, com base no [hio](https://crates.io/crates/hio), a vinculação por núcleo e um loop de eventos de rede sem bloqueios; o estado das conexões ociosas pode ser desidratado e suspenso para controlar o piso de uso de memória.
- Governança de tempo limite em quatro níveis: considera o menor valor não nulo entre os quatro níveis — locatário, banco de dados, usuário e sessão — como o limite máximo de tempo, aplicando-o de forma unificada a consultas lentas e transações longas.
- Rateio de uso: monitora em tempo real o consumo de leitura, escrita, computação e armazenamento por locatário, banco de dados e usuário, facilitando a implementação de um sistema de cobrança multilocatário.

## Containers massivos e segmentação de texto em chinês

- Armazenamento de centenas de milhões de containers: no Valkey(Redis), Hash, Set, ZSet, List, Stream e Bitmap são divididos em subchaves versionadas e armazenados no TiKV; a exclusão de containers grandes é realizada por meio da troca de versões e de uma limpeza assíncrona em segundo plano, enquanto as filas de bloqueio são despertadas por fluxos de alterações e notificações entre núcleos.
- Segmentação de texto em chinês e busca em texto integral: a busca em texto integral via SQL e a busca do Valkey compartilham o [mcut](https://crates.io/crates/mcut) para segmentação de texto em chinês e o [lexf](https://crates.io/crates/lexf) para unificação de formas lexicais, construindo índices invertidos.

## Estrutura de módulos

| Diretório | Responsabilidade |
| --- | --- |
| `core/` | Tipos independentes de protocolo, codificação aritmética, serialização de tuplas e avaliação de expressões vetorizadas |
| `codec/` | Codificação binária e ferramentas de geração de código |
| `kv/` | Camada de transporte gRPC do TiKV, controle de fluxo, handles de Keyspace e coordenação de transações |
| `engine/` | Metadados de diretório, AutoID, índices, armazenamento de transações, DDL online, particionamento e busca em texto integral |
| `pg/` | Protocolo de linha do PostgreSQL, acesso de rede, SPI, replicação lógica e servidor |
| `sql/` | Análise SQL, otimizador, geração de planos de execução, visões do sistema, linguagens procedimentais e gatilhos |
| `plugin/` | Plugins de extensão integrados e adaptação compatível com a ABI C do PG |
| `app/` | Tempo de execução embarcado, daemons de serviço e ferramentas de linha de comando |
| `tests/` | Avaliação de compatibilidade principal e casos de verificação ponta a ponta |

## Inicialização rápida do contêiner

Clone o [repositório independente de implantação de contêineres do AnyDB](https://github.com/anydb-run/docker) para experimentar com um clique um cluster de demonstração ou um ambiente de desenvolvimento local com console integrado:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cluster de demonstração mínimo (dados persistentes montados em ./data/pd e ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Ou inicie um ambiente de desenvolvimento local com um clique, com console pgAdmin sem senha
cd dev && ./up.js
```

Para redes na China, utilize o endereço do AtomGit `https://atomgit.com/anydb/docker.git`; para mais configurações e parâmetros, consulte [docker](https://atomgit.com/anydb/docker).

## Compilação e execução

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

O arquivo de configuração utiliza o formato [NestedText](https://nestedtext.org/) (analisado pelo [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: nome do Keyspace da API v2.
- `auto_create_keyspace`: indica se o Keyspace deve ser criado automaticamente pelo PD quando não existir.
- `worker_core_cnt`: número de núcleos de trabalho; adicionalmente, 1 núcleo de infraestrutura é alocado automaticamente para CDC e GC.
- `plain_listen`: endereço de escuta do serviço em texto simples.
- `admin_listen`: endereço de escuta do painel de administração e das métricas de monitoramento.
- `default_tenant_timeout`: modelo de tempo limite padrão para novos locatários (em milissegundos; `0` indica sem limite).
- `tls_mode`: modo de segurança de transporte, com suporte a `disabled`, `allow` e `require`.
- `tikv.pd_endpoint_li`: lista de endereços dos nós do PD, separados por vírgulas.

Os resultados de testes de estresse e comparação de desempenho estão em [bench](https://atomgit.com/anydb/bench).
