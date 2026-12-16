# anydb

`anydb` é o crate de motor embarcado para anydb: ele monta "um núcleo Infra/CDC/GC + N núcleos de trabalho SQL" no processo, chamando diretamente o catálogo, o executor e o cliente TiKV, contornando a codificação/decodificação do PostgreSQL Wire.

Ele aborda duas categorias de problemas:

- Aplicações ou testes precisam executar um motor SQL multi-org real no mesmo processo, sem incorrer em sobrecarga de rede ou de protocolo;
- O daemon `anydbd` precisa de uma base de tempo de execução reutilizável: a seleção de núcleos, o vinculamento, a transmissão de invalidação entre núcleos, a agregação de faturamento e a desligamento ordenado são todos centralizados aqui.

## Início Rápido

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // adiciona 1 núcleo Infra, 3 núcleos no total
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` possui um único slot de instância por thread. A criação duplicada retorna `Error::DuplicateInstance`; a instância pode ser recriada após a primeira ser descartada.

## Tipos de Núcleo

- `AnyDbInstance`: possui o núcleo Infra e `worker_core_cnt` núcleos de trabalho; é responsável pela seleção de núcleos, pela transmissão ordenada de invalidação CDC, pelo faturamento e pelas filas de controle.
- `SessionHandle`: um manipulador SQL embarcado `!Send` vinculado ao reator atual. As instruções são executadas via `anydb_parser -> anydb_plan -> anydb_exec`; as tabelas virtuais são sintetizadas por `anydb_sysview` e o `EXPLAIN` é renderizado por `anydb_gen`. Suporta JOIN de múltiplas tabelas, `WHERE`, agregação, funções de janela, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transações explícitas e parâmetros de protocolo estendidos.
- `PgOrgAuth`: resolução de login e admissão de conexão com base no `OrgPlane`, roteamento na ordem de TLS SNI, parâmetro `org`, `user@org` e org padrão, e aplicação de limites de conexão nos níveis de org/banco de dados/papel via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementa `SqlSessionSpi`, permitindo que `pg/server` o controle diretamente por meio de conexões PG Wire.
- `EmbedReplBackend`: implementa `ReplBackend` de `pg/repl`; os slots e os watermarks de snapshot usam transações otimistas do Percolator para compare-and-put atômico, com o fluxo de alterações originado do CDC do mesmo keyspace.
- `UsageFlushMsg`: uma fatia de faturamento `Copy` enviada dos núcleos de trabalho para o núcleo Infra via `hio::chan`.

## Portas de Funcionalidades

O recurso `pg` habilita a cadeia completa de execução SQL, Tier-2, pesquisa em texto completo e capacidades de particionamento, incluindo dependências como `sql/*`, `anydb_fts` e `anydb_partition`; `mariadb`, `oracle` e `valkey` atualmente apenas registram seus respectivos descritores `EngineModuleSpi` sem incluir a pilha SQL.

Quando apenas um mecanismo não-PostgreSQL é necessário, use `--no-default-features --features valkey` (ou `mariadb`, `oracle`): a camada embutida expõe então apenas configuração, descritores de módulos, métricas de runtime e fatias de cobrança, enquanto tipos SQL como `AnyDbInstance` e `EmbedSqlSession` são excluídos da compilação.

## Configuração

`AnyDbConfig` abrange keyspace, seleção de núcleo, work_mem, ajuste 9 do TiKV, compressão gRPC, cache de AutoID, TLS, flush de cobrança e placeholders de tier frio. Quando `pd_endpoint_li` está vazio, um cluster determinístico mock no processo é utilizado; quando não está vazio, conecta-se ao PD, resolve ou cria o keyspace, descobre os stores e estabelece um cliente TiKV real.

`tls_mode_explicit` registra se o modo foi especificado explicitamente pelo operador: apenas um modo inferido é promovido a `allow` quando certificados estiverem disponíveis, enquanto um `disabled` explícito permanece inalterado. `auto_create_keyspace` controla se o keyspace deve ser criado quando estiver ausente.

Restrições principais:

- `default_org_timeout` é apenas um modelo de tempo de criação para `CREATE ORG`; o valor padrão `0` significa sem limite. Não há um limite rígido global de timeout em tempo de execução.
- O timeout da sessão é determinado pelo mínimo não-zero entre os níveis de organização, banco de dados, papel e sessão; `SET ... = 0` ou um valor excessivo não podem sobrescrever um limite superior não-zero.
- Padrões de `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` tem o padrão `None`.

## Semântica de Execução de Instruções

- Um `SimpleQuery` pode conter múltiplas instruções: `execute_simple` as executa uma a uma nos limites fornecidos pelo parser, retorna a saída de cada instrução e para no primeiro erro. Um erro dentro de uma transação explícita reverte a transação atual e entra no estado `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mantêm a profundidade do savepoint dentro da transação atual; usá-los fora de uma transação retorna `25P01`. `BEGIN ISOLATION LEVEL ...` inicia uma transação no nível de isolamento solicitado; write-skew em transações serializáveis é rejeitado no momento do commit por validação de predicados e retorna `40001`.
- Um Portal pendente materializa e armazena em cache todas as linhas na primeira chamada de `Execute`; chamadas subsequentes de `Execute` apenas fatiam por offset e não reexecutam DML. Os timeouts são verificados antes da vinculação.
- CTEs que modificam dados primeiro executam `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializam as linhas retornadas em uma relação `VALUES` e, em seguida, executam a instrução principal; CTEs modificadoras sem `RETURNING` não são suportadas. Em transações implícitas, toda a instrução é confirmada dentro da mesma transação.
- Cursors SQL são materializados dentro de uma transação via `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` suportam `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` e `BACKWARD`. `CLOSE` fecha um único cursor ou todos os cursors. Cursors não mantidos são fechados no commit ou rollback. `WITH HOLD` retorna `0A000`.
- Marcadores de tempo de instrução como `now()` e `current_timestamp` permanecem consistentes em todas as linhas e expressões dentro da mesma instrução.
- DML sem `RETURNING` ainda gera `INSERT 0 N`, `UPDATE N` e `DELETE N` com base no número real de linhas afetadas.
- `ON CONFLICT DO UPDATE` substitui apenas as colunas `SET` da linha conflitante. Tanto as colunas `EXCLUDED` quanto as da tabela de destino podem participar de expressões. Quando `anydb.on_conflict_defer_autoid` está habilitado, conflitos de chave primária e de índice único são detectados primeiro antes que o AutoID seja atribuído. Uma falha de gravação reverte a última atribuição de AutoID. Um segundo acerto no mesmo alvo de conflito dentro do mesmo comando retorna `21000`. `DO UPDATE`, `DO SELECT` e `MERGE` carregam cada um sua própria mensagem de erro nativa do PostgreSQL.

## Capacidades de nível 2

`SessionHandle` processa um conjunto de instruções de extensão antes do planejador:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` e `SELECT func()` sem parâmetros são compilados e executados por `anydb_plpgsql`. O host atual executa apenas controle de fluxo, atribuições, `RAISE` e expressões. SQL embutido no corpo de uma função retorna `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registra descritores para `anydb_trigger`. Antes e depois de `INSERT`/`UPDATE`/`DELETE`, gatilhos em nível de instrução `BEFORE`/`AFTER` são disparados uma vez por evento. Protocolos de consulta simples e estendidos compartilham o mesmo caminho de gatilhos. Gatilhos em nível de linha e tabelas de transição ainda exigem o pipeline de linhas do executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` cria um diretório `anydb_partition`. `partition_for(table, key)` retorna a partição física correspondente.
- `to_tsvector(...) @@ to_tsquery(...)` é avaliado diretamente por `anydb_fts`. Os parâmetros são separados por vírgulas de nível superior. Vírgulas dentro de strings não são tratadas como separadores. `LISTEN`/`UNLISTEN`/`NOTIFY` são despachados através da tabela de escuta de sessão do mecanismo. `take_notification_li()` recupera e entrega notificações. `NOTIFY` é entregue apenas no commit da transação. Itens pendentes são descartados em rollback ou falha de instrução. `rls_visible(table, cmd, ...)` determina a visibilidade de linhas usando `RlsPolicy`/`RlsPlan`.

## Topologia e desligamento

`new()` seleciona um núcleo via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Quando `pin_cpu_li` não está vazio, `Placement::PinList` é usado. Se a vinculação de CPU for rejeitada em um container restrito, o núcleo selecionado é mantido e um único aviso explícito é registrado.

`run_topology()` usa `hio::run_each` para iniciar as `N + 1` threads vinculadas reais. Cada thread chama internamente `pin_verify`. O núcleo de infraestrutura coleta `CoreState` de todos os núcleos de trabalho, entrega os pontos de recepção divididos de `ChangeWatcher` aos núcleos de trabalho correspondentes, finaliza as fatias de faturamento e avança os pontos de segurança de GC no cluster real. Cada núcleo de trabalho constrói seu próprio mecanismo e executa o loop de trabalho fornecido pelo chamador.

O núcleo Infra é o proprietário exclusivo do pipeline ordenado de CDC do catálogo, da coordenação de GC e da finalização de faturamento. Os núcleos de worker não compartilham estado de negócios gravável. `CdcPipeline` projeta alterações confirmadas em entradas compactas de `InvalidationKey`. `ChangeWatcher` as entrega em ordem de commit aos manipuladores de invalidação de catálogo, org, AutoID e partição de cada núcleo de worker. Quando a fila circular de um núcleo de worker está cheia, as atualizações são consolidadas em uma única invalidação completa e entregues após a recuperação, sem perda silenciosa. O assembly de linha única embutido e o `run_topology` compartilham os mesmos pontos de extremidade do `ChangeWatcher`.

O slot de singleton é um sinal atômico em nível de processo. Uma segunda instância no mesmo processo retorna `Error::DuplicateInstance`. O sinal é liberado após o descarte da primeira instância. `shutdown()` cessa a aceitação de trabalho e libera o sinal. Nenhum manipulador residual é gerado.
