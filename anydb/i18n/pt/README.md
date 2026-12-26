<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/pt/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/pt/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/pt/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/pt/mobile.24.svg" width="100%" alt="Clique para experimentar o banco de dados distribuído multiprotocolo AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB é um banco de dados distribuído multiprotocolo escrito inteiramente em Rust. Ele é baseado em [TiKV](https://github.com/tikv/tikv) chave

Ele integra múltiplos protocolos em uma base unificada de armazenamento distribuído, multi-inquilino e medição de uso, sem necessidade de manter clusters independentes para cada engine. Suporta escalonamento horizontal suave, em escala de dezenas de milhões, e sustenta milhões de conexões ociosas.

Além de operar como banco de dados primário independente, o AnyDB também pode ser montado diretamente como réplica de um primário PostgreSQL (PG) ou Valkey (Redis) existente, para backup geodispersado, offload de análises somente leitura e migração incremental. As capacidades equivalentes para MariaDB e Oracle ainda estão no roadmap.

## Suporte a protocolos

PostgreSQL e Valkey estão habilitados por padrão no lado do servidor e podem ser recortados conforme a necessidade via flags de feature do Cargo. MariaDB e Oracle não fazem parte do conjunto de features padrão e devem ser ativados explicitamente. Cada protocolo escuta em uma porta independente e isola seu próprio espaço de chaves por meio de um prefixo configurável, permitindo que um único cluster TiKV hospede múltiplas instâncias do AnyDB sem interferência mútua.

| Protocolo | Porta padrão | Flag de feature | Estado padrão | Alcance de compatibilidade e réplica |
| --- | --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | Habilitado | Protocolo PostgreSQL 19 e réplica lógica bidirecional baseada em `pgoutput` |
| Valkey (Redis) | `6379` | `valkey` | Habilitado | Protocolo Valkey 9.2 (RESP2 por padrão, upgrade para RESP3 via `HELLO 3`), Lua 5.1/funções (RESP2 por padrão, RESP3 via `setresp(3)`) e réplica `PSYNC2`/AOF |
| MariaDB (MySQL) | `3306` | `mariadb` | Desabilitado, roadmap | Protocolo MariaDB 13.2 e réplica bidirecional de Binlog |
| Oracle (IvorySQL) | `1521` | `oracle` | Desabilitado, roadmap | Semântica baseada em [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocolo TNS e fluxo de alterações lógicas |

Testes de regressão ponta a ponta cobrindo compatibilidade com fluxos de trabalho centrais de aplicações e ferramentas de administração de código aberto; ver [compat](https://atomgit.com/anydb/compat).

## Réplicas e backup geodispersado

Ao consumir os fluxos de réplica nativos de cada protocolo, o AnyDB é capaz de sincronizar dados como réplica, sem modificar bancos de dados primários existentes ou código de aplicação:

- Backup de desastre geodispersado: assina alterações de primários upstream em data centers distintos e as persiste centralmente no mesmo cluster TiKV.
- Desvio de carga somente leitura e relatórios: processa consultas de negócio somente leitura, exportações estatísticas e requisições de backup, aliviando a carga do primário de origem.
- Prevenção de loop bidirecional e corte em fases: utiliza identificadores de origem de transação para prevenir loops de réplica, suportando comparação de escrita dupla e ensaios de corte durante migrações.

## Multilocação e governança

- Isolamento de organização e banco de dados: suporta identificadores de organização `u64` e identificadores de banco de dados `u64`. Organizações ociosas consomem apenas ~1 KB de metadados, sem alocar threads dedicados ou Regions vazios.
- Ajuste de conexões e desidratação de estado: com base em [hio](https://crates.io/crates/hio), implementa vínculo por core e loop de eventos de rede sem bloqueio. O estado de conexões ociosas pode ser desidratado e suspenso para manter a linha de base de memória em níveis razoáveis.
- Governança de timeout em quatro níveis: adota o menor valor não nulo entre os níveis de organização, banco de dados, usuário e sessão como limite de timeout, impondo restrição unificada a consultas lentas e transações longas.
- Medição de uso e rateio de custos: estatísticas em tempo real de leituras, escritas, computação e armazenamento por organização, banco de dados e usuário, facilitando a construção de sistemas de cobrança multi-organização.

## Containers de ultra-escala e segmentação de palavras em chinês

- Armazenamento de containers em escala de centenas de milhões: containers Hash, Set, ZSet, List, Stream e Bitmap no Valkey (Redis) são divididos em sub-chaves versionadas e armazenados no TiKV. Containers de grande porte são excluídos por meio de alternância de versão combinada com limpeza assíncrona em segundo plano, enquanto o despertar de filas bloqueantes é dirigido por fluxos de alteração e notificações inter-core.
- Segmentação de palavras em chinês e busca full-text: a busca full-text SQL e o Valkey Search utilizam o [mcut](https://crates.io/crates/mcut) para segmentação de palavras em chinês e o [lexf](https://crates.io/crates/lexf) para normalização léxica na construção do índice invertido.

## Roadmap: MariaDB e Oracle

O escopo de entrega desta fase para o usuário inclui PostgreSQL, Valkey e os componentes de base compartilhados. Os protocolos, dialetos, vistas do sistema, réplica e suítes de compatibilidade do MariaDB e Oracle permanecem no repositório e nas portas de regressão, mas não estão incluídos na versão padrão de distribuição:

- As features padrão do Cargo para `app/srv` e `app/embed` incluem apenas `pg`, `valkey`, `builtin_all` e `pg_abi`; para compilar MariaDB ou Oracle é necessário ativar explicitamente as features `mariadb` ou `oracle`.
- As configurações de container e de desenvolvimento local definem `mariadb.enabled` e `oracle.enabled` como `false` por padrão; configurações de integração dedicadas podem reativá-las.
- Os cards de tarefa relacionados estão no diretório `issue/next/`, agrupados por categoria (suítes de compatibilidade, administração, réplica, ecossistema de aplicações e desempenho). A linha principal atual não alocou canais de desenvolvimento paralelos para eles.
- `./test.sh` e `./sh/clippy.sh` ainda utilizam `--all-features`, de modo que os testes existentes para as duas engines continuam a servir como portas de regressão, em vez de serem o atual objetivo de aceitação.

Para reativá-las, é necessário primeiro concluir as pendências P0/P1 do PostgreSQL, Valkey e dos componentes de base compartilhados, fornecer ao menos um caminho de aceitação reproduzível com aplicação real, e confirmar que elas não voltarão a ocupar o executor compartilhado nem o caminho de protocolo.

## Estrutura de módulos

| Diretório | Responsabilidade |
| --- | --- |
| `core/` | Tipos independentes de protocolo, codificação e decodificação de frames, codificação aritmética, serialização de tuplas, estrutura de base full-text e avaliação vetorial de expressões |
| `net/` | Primitivas e montagem de listeners de rede compartilhados entre protocolos |
| `kv/` | Camada de transporte gRPC do TiKV, coprocessadores, controle de fluxo, alças de Keyspace e coordenação de transações |
| `engine/` | Metadados de diretório, AutoID, índices, armazenamento transacional, DDL online, partição, busca full-text, diretório de organizações, medição de uso e captura de alterações |
| `sql/` | Dialetos SQL, representação intermediária, otimização de planos, executor, máquina virtual e gatilhos |
| `db/pg/` | Protocolo PostgreSQL, análise, ligação, acesso de rede, mecanismo, visões do sistema e replicação lógica |
| `db/valkey/` | Protocolo Valkey, armazenamento, servidor, replicação, filas, Lua, JSON e busca |
| `db/mariadb/`, `db/oracle/` | Protocolos e implementações de MariaDB e Oracle no roteiro |
| `plugin/` | Plugins de extensão integrados e adaptadores compatíveis com a ABI C do PG |
| `app/` | Tempo de execução embutido, processo daemon de serviço, interface de administração e ferramentas de linha de comando |
| `dev/` | Test doubles e tempo de execução de apoio ao desenvolvimento |
| `tests/` | Casos de teste para avaliação de compatibilidade essencial e validação ponta a ponta |

## Introdução rápida com contêineres

Clone o [repositório de implantação de contêineres do AnyDB](https://github.com/anydb-run/docker) de forma independente para iniciar com um clique um cluster de demonstração ou um ambiente de desenvolvimento local com console integrado:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cluster mínimo do núcleo (dados persistidos montados em ./data/pd e ./data/tikv)
./up.js

# Ou inicie o ambiente de desenvolvimento local com um clique, que inclui consoles do pgAdmin 4 e phpMyAdmin sem senha
./dev.js
```

Para redes na China continental, é possível usar o endereço do AtomGit `https://atomgit.com/anydb/docker.git` como alternativa; para mais informações sobre opções de configuração e parâmetros, consulte [docker](https://atomgit.com/anydb/docker).

## Compilação e execução

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Executar testes

No diretório raiz do repositório, execute `./test.sh` com todas as funcionalidades habilitadas para rodar os testes padrão e resumir os itens com falha. Durante o desenvolvimento, use `-p` para selecionar o pacote e `--test` para selecionar o grupo de testes, evitando a compilação de testes irrelevantes. No final, é possível adicionar um fragmento do nome do caso.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Os casos de teste de permissões, comandos, rede, pipeline e armazenamento do Valkey estão em `access`, `command`, `network`, `pipeline` e `storage`, respectivamente. Novos casos devem ser adicionados no diretório correspondente e o módulo registrado em `main.rs`. Testes que exigem um alocador global independente são compilados separadamente.

A interface de administração possui um workspace independente; execute `./app/admin/test.sh` para verificar a leitura e gravação de permissões e uso locais. Adicione `--all` para validar simultaneamente a criação de banco real, grupos de computação e o fluxo de medição; é necessário compilar `anydbd` antes.

### Configuração

O arquivo de configuração utiliza o formato [NestedText](https://nestedtext.org/) e é analisado por [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: prefixo do espaço de chaves da API v2 compartilhado por todos os mecanismos.
- `node_id`: identificador globalmente único do nó de computação.
- `auto_create_keyspace`: se o espaço de chaves não existir, se ele deve ser criado automaticamente via PD.
- `worker_core_cnt`: número de núcleos de trabalho. O sistema aloca automaticamente um núcleo de infraestrutura adicional para CDC e GC.
- `admin_listen`: endereço de escuta da interface de administração e dos indicadores de monitoramento.
- `default_org_timeout`: modelo de tempo limite padrão para organizações recém-criadas, em milissegundos (`0` indica sem limite).
- `tls_mode`: modo de segurança de transporte; suporta `disabled`, `allow` e `require`; nos dois últimos, é necessário configurar simultaneamente `tls_cert` e `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: seções de configuração independentes para cada mecanismo; `enabled` controla a alternância de escuta e `plain_listen` configura o endereço de escuta em texto plano.
- `valkey.inline_value_max_byte`: limite de armazenamento inline de valores; ao excedê-lo, o fluxo é transferido para o caminho de blocos.
- `tikv.pd_endpoint_li`: lista de endereços dos nós PD separados por vírgulas.

## Pré-compilação de releases e construção multiplataforma

Sempre que for feito o push da tag `pg-v*`, o pipeline construirá em paralelo, em um contêiner Linux, os pacotes de release para os seis alvos (Linux, macOS e Windows (MSVC)) (`anydb.pg-<os>-<arch>.tar.zst` e `SHA256SUMS.txt`) e os publicará no GitHub Releases.

Fluxo local de compilação de ensaio, validação e publicação em um clique:

```bash
# Compilação cruzada local via Docker e validação de todos os alvos (usa por padrão as fontes de imagem em ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Previsualizar ou executar a publicação em um clique (atualiza VERSION, faz commit, marca a tag e envia para o GitHub via SSH)
./dist.js --dry-run
./dist.js
```

Variáveis de ambiente em camadas (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), atualizações periódicas de imagens e documentação dos scripts de pipeline — consulte [Publicação multiplataforma e integração contínua](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Para mais informações sobre testes de estresse de desempenho e resultados comparativos, consulte [bench](https://atomgit.com/anydb/bench).
