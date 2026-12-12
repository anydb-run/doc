# anydb

`anydb` é o crate de motor embarcado do anydb: monta dentro do processo «um núcleo Infra/CDC/GC + N núcleos de trabalho SQL», chama diretamente o catálogo, o executor e o cliente TiKV, e ignora a codificação/decodificação do PostgreSQL Wire.

Ele resolve dois tipos de problemas:

- A aplicação ou o teste precisa executar um motor SQL multi-inquilino real no mesmo processo, sem introduzir sobrecarga de rede e de protocolo;
- O processo em segundo plano `anydbd` precisa de uma base de tempo de execução reutilizável: a seleção de núcleos, a vinculação, a propagação de invalidação entre núcleos, a agregação de cobrança e o desligamento elegante são centralizados aqui.

## Início rápido

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Adiciona mais 1 núcleo Infra, totalizando 3 núcleos
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` possui apenas um slot de instância na thread atual. A criação repetida retorna `Error::DuplicateInstance`; após a destruição da primeira instância, é possível criar novamente.

## Tipos principais

- `AnyDbInstance`: possui o núcleo Infra e `worker_core_cnt` núcleos de trabalho; é responsável pela seleção de núcleos, pela propagação ordenada de invalidação do CDC, pela cobrança e pela fila de controle.
- `SessionHandle`: manipulador SQL embarcado `!Send`, vinculado ao reactor atual. As instruções são executadas por `anydb_parser -> anydb_plan -> anydb_exec`; as tabelas virtuais são sintetizadas por `anydb_sysview` e o `EXPLAIN` é renderizado por `anydb_gen`. Suporta JOIN entre múltiplas tabelas, `WHERE`, agregações, funções de janela, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transações explícitas e parâmetros de protocolo estendido.
- `PgTenantAuth`: análise de login e admissão de conexão baseadas em `TenantPlane`, roteando na ordem TLS SNI, parâmetro `tenant`, `user@tenant` e inquilino padrão, e aplicando limites de número de conexões nos três níveis (inquilino/banco de dados/papel) por meio de `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementa `SqlSessionSpi` para que `pg/server` possa acioná-lo diretamente em conexões PG Wire.
- `EmbedReplBackend`: implementa `ReplBackend` de `pg/repl`; os slots e os níveis de snapshot são atualizados atomicamente via compare-and-put em transações Percolator otimistas, e o fluxo de alterações provém do CDC do mesmo keyspace.
- `UsageFlushMsg`: fatiamento de cobrança de `Copy` enviado dos núcleos de trabalho para o núcleo Infra por meio de `hio::chan`.

## Controle de recursos

A feature `pg` habilita a cadeia completa de execução SQL, Tier-2, busca em texto integral e capacidades de particionamento, além de puxar dependências como `sql/*`, `anydb_fts` e `anydb_partition`; `mariadb`, `oracle` e `valkey` atualmente apenas registram seus respectivos descritores `EngineModuleSpi`, sem introduzir a pilha SQL.

Se forem necessários apenas motores que não sejam PostgreSQL, use `--no-default-features --features valkey` (ou `mariadb`, `oracle`): a camada embarcada expõe apenas configurações, descritores de módulo, métricas de tempo de execução e fatiamentos de cobrança; tipos SQL como `AnyDbInstance` e `EmbedSqlSession` não participam da compilação.

## Configurações

`AnyDbConfig` abrange keyspace, seleção de núcleos, work_mem, ajustes do TiKV 9, compressão gRPC, cache de AutoID, TLS, gravação de cobrança e placeholders de camada fria. Se `pd_endpoint_li` estiver vazio, é usado um cluster mock determinístico dentro do processo; caso contrário, ele se conecta ao PD, analisa ou cria o keyspace, descobre os stores e estabelece um cliente TiKV real.

`tls_mode_explicit` registra se o modo foi especificado explicitamente pelo operador: apenas o modo inferido será elevado para `allow` quando os certificados estiverem completos; `disabled` especificado explicitamente permanece inalterado. `auto_create_keyspace` controla se o keyspace deve ser criado quando estiver ausente.

Restrições importantes:

- `default_tenant_timeout` é apenas um modelo para o período de criação do `CREATE TENANT`; o valor padrão `0` indica que não há limite. Em tempo de execução, não existe nenhum limite rígido global de tempo limite.
- O tempo limite da sessão é determinado pelo menor valor não nulo entre os quatro níveis (inquilino, banco de dados, papel e sessão); `SET ... = 0` ou valores excessivamente grandes não conseguem ultrapassar o limite não nulo do nível superior.
- `autoid` tem como padrão `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` e `max_step_i32 = 4096`.
- `cold_store` tem como padrão `None`.

## Semântica de execução de instruções

- Uma `SimpleQuery` pode conter várias instruções: `execute_simple` as executa uma a uma, conforme os limites fornecidos pelo parser, e retorna a saída de cada instrução, interrompendo-se na primeira falha. Uma falha dentro de uma transação explícita reverte a transação corrente e entra no estado `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mantêm a profundidade dos pontos de salvamento dentro da transação corrente; o uso fora de uma transação retorna `25P01`. `BEGIN ISOLATION LEVEL ...` inicia uma transação com o nível de isolamento solicitado; o desvio de escrita em transações serializáveis é rejeitado no commit por verificação de predicado e retorna `40001`.
- Um Portal pendente materializa e armazena em cache todas as linhas no primeiro `Execute`; execuções subsequentes de `Execute` fatiam apenas com base no deslocamento, sem reexecutar DML. O tempo limite é verificado antes da vinculação.
- CTEs modificadores de dados executam primeiro `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializando as linhas retornadas como uma relação `VALUES` antes de executar a instrução principal; CTEs modificadores sem `RETURNING` não são suportados. Em transações implícitas, toda a instrução é confirmada dentro da mesma transação.
- Os cursores SQL são materializados dentro de transações por meio de `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` suportam `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` e `BACKWARD`. `CLOSE` fecha um ou todos os cursores; ao confirmar ou reverter, os cursores não mantidos são fechados, e `WITH HOLD` retorna `0A000`.
- O tempo retornado por instruções como `now()` e `current_timestamp` permanece consistente entre todas as linhas e expressões da mesma instrução.
- DMLs sem `RETURNING` ainda geram `INSERT 0 N`, `UPDATE N` e `DELETE N` com base no número real de linhas afetadas.
- `ON CONFLICT DO UPDATE` parte da linha em conflito e atualiza apenas as colunas especificadas em `SET`; tanto `EXCLUDED` quanto as colunas da tabela de destino podem participar da expressão. Quando `anydb.on_conflict_defer_autoid` está ativado, primeiro são detectados conflitos de chave primária e índices únicos, e só então o AutoID é alocado; se a gravação falhar, a última alocação é revertida. Se o mesmo alvo de conflito for atingido pela segunda vez dentro do mesmo comando, retorna `21000`. `DO UPDATE`, `DO SELECT` e `MERGE` carregam, respectivamente, as mensagens originais do PostgreSQL.

## Capacidades de Tier-2

`SessionHandle` processa um conjunto de instruções estendidas antes do planner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` e `SELECT func()` sem parâmetros são compilados e executados por `anydb_plpgsql`. O hospedeiro atual executa apenas fluxo de controle, atribuições, `RAISE` e expressões; SQL incorporado no corpo da função retorna `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` registra descritores em `anydb_trigger`. Antes e depois de `INSERT`/`UPDATE`/`DELETE`, gatilhos de nível de instrução `BEFORE`/`AFTER` são acionados uma vez para cada evento. Consultas simples e estendidas seguem o mesmo caminho de gatilho; gatilhos de nível de linha e de tabela de transição ainda exigem o pipeline de linhas do executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` cria o diretório `anydb_partition`. `partition_for(table, key)` retorna a partição física correspondente.
- `to_tsvector(...) @@ to_tsquery(...)` é avaliado diretamente por `anydb_fts`. Os parâmetros são divididos pelas vírgulas do nível superior; vírgulas dentro de strings não são separadas. `LISTEN`/`UNLISTEN`/`NOTIFY` são distribuídos por meio da tabela de escuta de sessões do motor, e `take_notification_li()` os retira e entrega. `NOTIFY` só é entregue na confirmação da transação; reversões ou falhas na instrução descartam os itens armazenados temporariamente. `rls_visible(table, cmd, ...)` determina a visibilidade das linhas usando `RlsPolicy`/`RlsPlan`.

## Topologia e desligamento

`new()` seleciona um núcleo por meio de `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; se `pin_cpu_li` não for nulo, utiliza `Placement::PinList`. Contêineres com restrições que impedem a vinculação a CPUs mantêm o núcleo selecionado e registram um alerta explícito.

`run_topology()` inicia `N + 1` threads vinculados reais usando `hio::run_each`. Internamente, cada thread chama `pin_verify`; o núcleo Infra coleta os `CoreState` de todos os núcleos de trabalho, entrega os endpoints de recebimento separados do `ChangeWatcher` aos núcleos correspondentes, consolida os fatiamentos de faturamento e avança os pontos de segurança de GC no cluster real. Cada núcleo de trabalho cria seu próprio motor e executa o ciclo de trabalho fornecido pelo chamador.

O núcleo Infra detém exclusivamente o pipeline ordenado de CDC do catálogo, a coordenação de GC e a consolidação de faturamento; os núcleos de trabalho não compartilham estado operacional gravável. `CdcPipeline` projeta as alterações confirmadas como `InvalidationKey` compactos, e `ChangeWatcher` os entrega, na ordem de confirmação, aos processadores de invalidação de catálogo, locatário, AutoID e partição de cada núcleo de trabalho. Quando a fila circular do núcleo de trabalho fica cheia, as invalidações são agrupadas em uma única operação completa e entregues após a recuperação, sem descartar pacotes silenciosamente. A montagem embarcada de thread único e `run_topology` utilizam o mesmo conjunto de endpoints de `ChangeWatcher`.

O slot de instância única é um marcador atômico por processo: uma segunda instância no mesmo processo retorna `Error::DuplicateInstance`, e o marcador é liberado após a destruição da primeira instância. `shutdown()` interrompe o recebimento de trabalho e libera esse marcador, sem gerar handles residuais.
