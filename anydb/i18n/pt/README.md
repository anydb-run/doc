<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/pt/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/pt/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/pt/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/pt/mobile.24.svg" width="100%" alt="Clique para experimentar o AnyDB, banco de dados distribuído multi-protocolo" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB é um banco de dados multi-protocolo escrito integralmente em Rust, construído sobre uma interface unificada de armazenamento chave-valor, um runtime compartilhado sem locks de núcleo único e um mecanismo de armazenamento local de alta densidade.

Ele integra múltiplos protocolos sobre um mecanismo de armazenamento unificado com suporte a multi-inquilino e medição de uso, eliminando a necessidade de manter instâncias independentes para cada engine. Suporta escala gradual e suspensão por desidratação de milhões de conexões ociosas.

Além de operar como banco de dados primário independente, o AnyDB também pode ser montado diretamente como réplica de um primário PostgreSQL (PG) ou Valkey (Redis) existente, para backup geodispersado, offload de análises somente leitura e migração incremental. As capacidades equivalentes para MariaDB e Oracle ainda estão no roadmap.

## Suporte a protocolos

PostgreSQL e Valkey são habilitados por padrão no servidor e podem ser recortados via feature flags do Cargo conforme a necessidade. MariaDB e Oracle não pertencem ao conjunto de recursos padrão e exigem ativação explícita. Cada protocolo escuta em uma porta dedicada e isola sua faixa de dados exclusiva por meio de prefixo de espaço de chaves, permitindo que uma única instância hospede múltiplos espaços de trabalho sem interferência mútua.

- PostgreSQL (`pg`, habilitado por padrão, porta padrão `5432`): protocolo PostgreSQL 19 e replicação lógica bidirecional baseada em `pgoutput`.
- Valkey (`valkey`, habilitado por padrão, porta padrão `6379`): protocolo Valkey 9.2 (RESP2 por padrão, upgrade para RESP3 via `HELLO 3`), Lua 5.1/funções (RESP2 por padrão, RESP3 habilitado via `setresp(3)`) e replicação `PSYNC2`/AOF.
- MariaDB (`mariadb`, desabilitado por padrão, em roadmap, porta padrão `3306`): protocolo MariaDB 13.2 e replicação bidirecional de Binlog.
- Oracle (`oracle`, desabilitado por padrão, em roadmap, porta padrão `1521`): semântica baseada em [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocolo TNS e fluxo de alterações lógicas.

Testes de regressão ponta a ponta cobrindo compatibilidade com fluxos de trabalho centrais de aplicações e ferramentas de administração de código aberto; ver [compat](https://atomgit.com/anydb/compat).

## Réplicas e backup geodispersado

Ao consumir os fluxos de réplica nativos de cada protocolo, o AnyDB é capaz de sincronizar dados como réplica, sem modificar bancos de dados primários existentes ou código de aplicação:

- Backup de desastres em região remota: assina alterações do banco principal upstream em outros datacenters e as persiste no armazenamento chave-valor unificado.
- Desvio de carga somente leitura e relatórios: processa consultas de negócio somente leitura, exportações estatísticas e requisições de backup, aliviando a carga do primário de origem.
- Prevenção de loop bidirecional e corte em fases: utiliza identificadores de origem de transação para prevenir loops de réplica, suportando comparação de escrita dupla e ensaios de corte durante migrações.

## Multilocação e governança

- Isolamento de organizações e bancos de dados: suporta identificadores de organização `u64` e identificadores de banco `u64`. Uma organização ociosa consome apenas cerca de 1 KB de metadados, sem alocar threads dedicadas ou espaços vazios.
- Ajuste de conexões e desidratação de estado: com base em [hio](https://crates.io/crates/hio), implementa vínculo por core e loop de eventos de rede sem bloqueio. O estado de conexões ociosas pode ser desidratado e suspenso para manter a linha de base de memória em níveis razoáveis.
- Governança de timeout em quatro níveis: adota o menor valor não nulo entre os níveis de organização, banco de dados, usuário e sessão como limite de timeout, impondo restrição unificada a consultas lentas e transações longas.
- Medição de uso e rateio de custos: estatísticas em tempo real de leituras, escritas, computação e armazenamento por organização, banco de dados e usuário, facilitando a construção de sistemas de cobrança multi-organização.

## Containers de ultra-escala e segmentação de palavras em chinês

- Armazenamento de containers em escala de centenas de milhões: containers Hash, Set, ZSet, List, Stream e Bitmap no Valkey (Redis) são fragmentados em subchaves versionadas e gravadas no armazenamento chave-valor. Containers grandes são removidos por alternância de versão combinada com limpeza assíncrona em segundo plano, enquanto a retomada de filas bloqueadas é acionada por fluxos de alteração e notificações entre núcleos.
- Segmentação de palavras em chinês e busca full-text: a busca full-text SQL e o Valkey Search utilizam o [mcut](https://crates.io/crates/mcut) para segmentação de palavras em chinês e o [lexf](https://crates.io/crates/lexf) para normalização léxica na construção do índice invertido.

## Roadmap: MariaDB e Oracle

O escopo de entrega desta fase para o usuário inclui PostgreSQL, Valkey e os componentes de base compartilhados. Os protocolos, dialetos, vistas do sistema, réplica e suítes de compatibilidade do MariaDB e Oracle permanecem no repositório e nas portas de regressão, mas não estão incluídos na versão padrão de distribuição:

- As features padrão do Cargo para `app/srv` e `app/embed` incluem apenas `pg`, `valkey`, `builtin_all` e `pg_abi`; para compilar MariaDB ou Oracle é necessário ativar explicitamente as features `mariadb` ou `oracle`.
- As configurações de container e de desenvolvimento local definem `mariadb.enabled` e `oracle.enabled` como `false` por padrão; configurações de integração dedicadas podem reativá-las.
- Os cards de tarefa relacionados estão no diretório `issue/next/`, agrupados por categoria (suítes de compatibilidade, administração, réplica, ecossistema de aplicações e desempenho). A linha principal atual não alocou canais de desenvolvimento paralelos para eles.
- `./test.sh` e `./sh/clippy.sh` ainda utilizam `--all-features`, de modo que os testes existentes para as duas engines continuam a servir como portas de regressão, em vez de serem o atual objetivo de aceitação.

Para reativá-las, é necessário primeiro concluir as pendências P0/P1 do PostgreSQL, Valkey e dos componentes de base compartilhados, fornecer ao menos um caminho de aceitação reproduzível com aplicação real, e confirmar que elas não voltarão a ocupar o executor compartilhado nem o caminho de protocolo.

## Estrutura de módulos

- `core/`: tipos básicos independentes de protocolo, codificação aritmética, serialização de tuplas, estruturas básicas de busca full-text e avaliação vetorial de expressões.
- `net/`: primitivas de rede e montagem de listeners compartilhadas entre protocolos.
- `kv/`: interface de armazenamento unificado (`spi`), formatos compactos, engine local LSM, transações MVCC, roteamento por sharding, RPC e compressão assíncrona.
- `engine/`: metadados de diretório, AutoID, índices, armazenamento transacional, DDL online, particionamento, busca full-text, diretório de organizações, medição de uso e captura de alterações.
- `sql/`: dialetos SQL, representação intermediária, otimização de planos, executor, máquina virtual e triggers.
- `db/pg/`: protocolo PostgreSQL, parsing, binding, acesso de rede, engine, system views e replicação lógica.
- `db/valkey/`: protocolo Valkey, armazenamento, servidor, replicação, filas, Lua, JSON e busca.
- `db/mariadb/`, `db/oracle/`: protocolos e implementações MariaDB e Oracle no roadmap.
- `plugin/`: plugins de extensão integrados e adaptador compatível com PG C ABI.
- `app/`: runtime embutido, daemon de serviço, interface de administração e ferramentas de linha de comando.
- `dev/`: stubs de teste e runtime de apoio ao desenvolvimento.
- `tests/`: casos de teste para avaliação de compatibilidade do núcleo e verificação ponta a ponta.

## Introdução rápida com contêineres

Clone o repositório de deploy em contêiner [AnyDB](https://github.com/anydb-run/docker) para iniciar com um clique um ambiente de desenvolvimento local em nó único ou com console embutido:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Serviço de nó único mínimo (dados persistidos montados em ./data/anydb)
./up.js

# Ou inicie o ambiente de desenvolvimento local com um clique, que inclui consoles pgAdmin 4, phpMyAdmin e DbGate sem senha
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
```

- `keyspace_prefix`: prefixo de espaço de chaves compartilhado por todas as engines.
- `node_id`: número de nó globalmente único.
- `auto_create_keyspace`: se o espaço de chaves deve ser criado automaticamente quando não existir.
- `worker_core_cnt`: número de núcleos de trabalho. O sistema aloca automaticamente um núcleo de infraestrutura adicional para CDC e GC.
- `admin_listen`: endereço de escuta da interface de administração e dos indicadores de monitoramento.
- `default_org_timeout`: modelo de tempo limite padrão para organizações recém-criadas, em milissegundos (`0` indica sem limite).
- `tls_mode`: modo de segurança de transporte; suporta `disabled`, `allow` e `require`; nos dois últimos, é necessário configurar simultaneamente `tls_cert` e `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: seções de configuração independentes para cada mecanismo; `enabled` controla a alternância de escuta e `plain_listen` configura o endereço de escuta em texto plano.
- `valkey.inline_value_max_byte`: limite de armazenamento inline de valores; ao excedê-lo, o fluxo é transferido para o caminho de blocos.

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
