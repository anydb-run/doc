# AnyDB

O AnyDB é um banco de dados distribuído, multiprotocolar, escrito inteiramente em Rust. Baseado no armazém chave-valor [TiKV](https://github.com/tikv/tikv) e no agendamento sem bloqueio por núcleo, ele atualmente oferece PostgreSQL (PG) e Valkey (Redis) como linha principal, enquanto continua a fortalecer a base compartilhada de organização, catálogo, transações, índices e coleta de lixo. O MariaDB (MySQL) e o Oracle (IvorySQL) mantêm suas implementações e testes, mas estão desabilitados por padrão e foram movidos para o roadmap.

Ele consolida múltiplos protocolos em uma única base de armazenamento distribuído, multitenância e medição, eliminando a necessidade de manter clusters separados para diferentes mecanismos. Também suporta escalonamento horizontal suave até a escala de dezenas de milhões e pode hospedar milhões de conexões ociosas.

Além de funcionar como um banco de dados primário independente, o AnyDB pode ser acoplado diretamente como réplica de um banco de dados primário existente do PostgreSQL (PG) ou Valkey (Redis) para backup externo, deslocamento de análises somente de leitura e migração incremental. As mesmas capacidades para o MariaDB e o Oracle permanecem no roadmap.

## Suporte a Protocolos

O PostgreSQL e o Valkey estão habilitados no servidor por padrão e podem ser reduzidos seletivamente usando as flags de recursos do Cargo. O MariaDB e o Oracle não fazem parte do conjunto de recursos padrão e requerem ativação explícita. Cada protocolo escuta em uma porta separada e isola seu próprio Keyspace usando um prefixo configurável, permitindo que um único cluster do TiKV hospede múltiplas instâncias do AnyDB sem interferência.

| Protocolo | Porta Padrão | Flag de Recurso | Estado Padrão | Escopo de Compatibilidade e Replicação |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Habilitado | Protocolo PostgreSQL 19 e replicação lógica bidirecional via `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Habilitado | Protocolo Valkey 9.2 (RESP2 por padrão, com upgrade para RESP3 via `HELLO 3`), Lua 5.1/Function (RESP2 por padrão, com RESP3 habilitado via `setresp(3)`) e replicação `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Desabilitado, roadmap | Protocolo MariaDB 11.8 e replicação bidirecional de Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Desabilitado, roadmap | Semânticas baseadas no [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocolo TNS e streams de alterações lógicos |

Testes de regressão de ponta a ponta que cobrem a compatibilidade dos fluxos de trabalho principais com aplicações e ferramentas de administração de código aberto estão disponíveis em [compat](https://atomgit.com/anydb/compat).

## Réplicas e Backup Externo

Ao ingerir o fluxo de replicação nativo de cada protocolo, o AnyDB pode sincronizar dados como réplica sem modificar os bancos de dados primários existentes nem o código da aplicação:

- Backup de recuperação de desastres em local remoto: assine alterações de um primário upstream entre centros de dados e persista-as centralmente no mesmo cluster TiKV.
- Descarga de consultas de somente leitura e relatórios: processe consultas de negócios de somente leitura, exportações estatísticas e extrações de backup para reduzir a carga sobre o primário de origem.
- Prevenção de loops bidirecionais e transição faseada: use identificadores de origem de transação para evitar loops de replicação, com suporte a comparações de escrita dupla e simulações de transição durante a migração.

## Multilocação e Governança

- Isolamento de organização e banco de dados: suporta identificadores de organização `u64` e identificadores de banco de dados `u64`. Uma organização inativa consome apenas cerca de 1 KB de metadados e não recebe threads dedicados nem Regiões vazias.
- Agendamento de conexões e desidratação: implementa fixação por núcleo e loops de eventos de rede sem bloqueio usando [hio](https://crates.io/crates/hio). O estado de conexões inativas pode ser desidratado e pausado para manter o consumo mínimo de memória sob controle.
- Governança de tempo limite em quatro níveis: o menor valor não nulo entre os níveis de organização, banco de dados, usuário e sessão é usado como limite de tempo, impondo restrições uniformes a consultas lentas e transações de longa duração.
- Medição de uso e alocação de custos: fornece estatísticas em tempo real sobre leituras e gravações, uso de computação e armazenamento por organização, banco de dados e usuário, facilitando a criação de um sistema de faturamento multilocação.

## Contêineres em Escala Maciça e Segmentação de Palavras em Chinês

- Armazenamento para centenas de milhões de contêineres: contêineres Hash, Set, ZSet, List, Stream e Bitmap no Valkey (Redis) são divididos em subchaves versionadas e armazenados no TiKV. Contêineres grandes são excluídos por meio da alternância de versões combinada com limpeza assíncrona em segundo plano, enquanto as ativações de filas bloqueadas são impulsionadas por fluxos de alterações e notificações entre núcleos.
- Segmentação de palavras em chinês e busca em texto integral: tanto a busca em texto integral do SQL quanto o Valkey Search usam [mcut](https://crates.io/crates/mcut) para segmentação de palavras em chinês e [lexf](https://crates.io/crates/lexf) para normalização de formas de palavras, a fim de construir índices invertidos.

## Roteiro: MariaDB e Oracle

O escopo de entrega visível ao usuário para esta fase é PostgreSQL, Valkey e a base compartilhada. Os protocolos, dialetos, visões de sistema, replicação e suítes de compatibilidade do MariaDB e Oracle permanecem no repositório e no gate de regressão, mas não fazem parte da distribuição padrão:

- Os recursos padrão do Cargo de `app/srv` e `app/embed` contêm apenas `pg`, `valkey`, `builtin_all` e `pg_abi`; compilar o MariaDB ou Oracle requer um recurso explícito de `mariadb` ou `oracle`.
- As configurações de contêiner e de desenvolvimento local definem `mariadb.enabled` e `oracle.enabled` como `false` por padrão; configurações de integração dedicadas podem reativá-los.
- Suas cartas de tarefa estão localizadas em `issue/next/`, agrupadas por suíte de compatibilidade, administração, replicação, aplicações do ecossistema e desempenho. A linha principal atual não despacha faixas concorrentes para elas.
- `./test.sh` e `./sh/clippy.sh` continuam usando `--all-features`, portanto, os testes existentes para ambos os motores permanecem como um gate de não regressão, e não como um alvo de aceitação atual.

Reativá-los exige esvaziar o backlog P0/P1 do PostgreSQL, Valkey e da base compartilhada, fornecer pelo menos um caminho de aceitação reproduzível com aplicação real e confirmar que eles não assumirão novamente os caminhos de executor ou protocolo compartilhados.

## Estrutura do Módulo

| Diretório | Responsabilidades |
| --- | --- |
| `core/` | Tipos agnósticos ao protocolo, codificação aritmética, serialização de tuplas e avaliação de expressões vetorizadas |
| `codec/` | Ferramentas de codificação binária e geração de código |
| `kv/` | Camada de transporte gRPC do TiKV, controle de fluxo, handles do Keyspace e coordenação de transações |
| `engine/` | Metadados do catálogo, AutoID, índices, armazenamento transacional, DDL online, particionamento e busca em texto integral |
| `pg/` | Protocolo de fio do PostgreSQL, entrada de rede, SPI, replicação lógica e servidor |
| `sql/` | Análise de SQL, otimizador, geração de planos de execução, visões de sistema, linguagens procedimentais e gatilhos |
| `plugin/` | Plugins de extensão integrados e adaptadores de compatibilidade com a ABI C do PG |
| `app/` | Tempo de execução embarcado, daemon de serviço e ferramentas de linha de comando |
| `tests/` | Avaliações de compatibilidade do núcleo e casos de teste de validação ponta a ponta |

## Início Rápido com Contêineres

Clone o repositório autônomo [de implantação de contêineres AnyDB](https://github.com/anydb-run/docker) para iniciar um cluster de demonstração ou um ambiente de desenvolvimento local com um console integrado em um único clique:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cluster central mínimo (persistência de dados montada em ./data/pd e ./data/tikv)
./up.js

# Ou inicie o ambiente de desenvolvimento local com um clique, com pgAdmin 4 sem senha e console do phpMyAdmin
./dev.js
```

Para redes na China continental, você pode usar a URL do AtomGit `https://atomgit.com/anydb/docker.git` em vez disso; consulte [docker](https://atomgit.com/anydb/docker) para mais informações sobre opções de configuração e parâmetros.

## Compilando e Executando

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Os arquivos de configuração usam o formato [NestedText](https://nestedtext.org/) e são analisados pelo [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: Nome do Keyspace da API v2.
- `auto_create_keyspace`: se o Keyspace deve ser criado automaticamente pelo PD caso não exista.
- `worker_core_cnt`: número de núcleos de trabalho. Um núcleo adicional de infraestrutura é alocado automaticamente para CDC e GC.
- `plain_listen`: endereço de escuta para serviços em texto simples.
- `admin_listen`: endereço de escuta para a interface de administração e métricas de monitoramento.
- `default_org_timeout`: modelo de tempo limite padrão para organizações recém-criadas, em milissegundos (`0` significa sem limite).
- `tls_mode`: modo de segurança de transporte; suporta `disabled`, `allow` e `require`.
- `tikv.pd_endpoint_li`: lista separada por vírgulas dos endereços dos nós do PD.

Consulte [bench](https://atomgit.com/anydb/bench) para testes de estresse de desempenho e resultados comparativos.
