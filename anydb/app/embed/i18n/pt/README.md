# anydb

`anydb` é o crate de motor embarcado do anydb: ele monta dentro do processo "um núcleo Infra/CDC/GC + N núcleos de trabalho SQL", chamando diretamente o diretório, o executor e o cliente TiKV, contornando a codificação/descodificação do PostgreSQL Wire.

Ele aborda duas categorias de problemas:

- A aplicação ou o teste precisa executar um motor SQL multi-inquilino real no mesmo processo, sem arcar com a sobrecarga de rede ou de protocolo;
- O daemon `anydbd` precisa de uma base de tempo de execução reutilizável: a seleção de núcleos, a vinculação, a propagação de falhas entre núcleos, a agregação de faturamento e o desligamento elegante são centralizados aqui.

## Início rápido

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Adiciona 1 núcleo Infra, totalizando 3 núcleos
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Cada thread possui apenas um slot de instância para `AnyDbInstance`. Criações duplicadas retornarão `Error::DuplicateInstance`; uma nova instância só poderá ser criada após a liberação da primeira.

## Tipos de Núcleo

- `AnyDbInstance`: possui um núcleo Infra e `worker_core_cnt` núcleos de trabalho; é responsável pela seleção de núcleos, pela propagação ordenada de falhas do CDC, pelo faturamento e pela fila de controle.
- `SessionHandle`: manipulador SQL embarcado `!Send` vinculado ao Reactor atual. As instruções são executadas através de `anydb_parser -> anydb_plan -> anydb_exec`; as tabelas virtuais são sintetizadas por `anydb_sysview`, e o `EXPLAIN` é renderizado por `anydb_gen`. Suporta JOIN de múltiplas tabelas, `WHERE`, agregação, funções de janela, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transações explícitas e parâmetros de protocolo estendidos.
- `PgOrgAuth`: análise de login e admissão de conexão baseadas em `OrgPlane`, roteando na ordem de TLS SNI, parâmetro `org`, `user@org` e inquilino padrão, e aplicando rigorosamente limites de conexão nos níveis de inquilino/banco de dados/papel por meio de `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementa `SqlSessionSpi`, permitindo que `pg/server` conecte diretamente o driver através do PG Wire.
- `EmbedReplBackend`: implementa o `ReplBackend` em `pg/repl`; os slots e os pontos de controle de snapshot usam transações Percolator otimistas para realizar a comparação e substituição atômica (CAS), com o fluxo de alterações originado do CDC do mesmo espaço de chaves.
- `UsageFlushMsg`: fatiamento de faturamento `Copy` enviado pelos núcleos de trabalho para o núcleo Infra através de `hio::chan`.

## Chaves de funcionalidade

A funcionalidade `pg` pode habilitar a cadeia completa de execução SQL, o Tier-2, a busca em texto integral e as funcionalidades de particionamento, além de introduzir dependências como `sql/*`, `anydb_fts` e `anydb_partition`; já `mariadb`, `oracle` e `valkey` atualmente apenas registram seus respectivos descritores `EngineModuleSpi`, sem introduzir a pilha SQL.

Quando apenas motores não PostgreSQL forem necessários, use `--no-default-features --features valkey` (ou `mariadb`, `oracle`): nesse caso, a camada embarcada expõe apenas configurações, descritores de módulo, métricas de tempo de execução e fatiamentos de faturamento, enquanto tipos SQL como `AnyDbInstance` e `EmbedSqlSession` não serão compilados.

## Configuração

`AnyDbConfig` abrange o espaço de chaves, a seleção de núcleos, a memória de trabalho, o ajuste do TiKV 9, a compressão gRPC, o cache de AutoID, TLS, a gravação de faturamento e placeholders para armazenamento a frio. Quando `pd_endpoint_li` estiver vazio, será usado um cluster simulado determinístico dentro do processo; quando não estiver vazio, ele se conectará ao PD, analisará ou criará o espaço de chaves, descobrirá os nós de armazenamento e estabelecerá um cliente TiKV real.

`tls_mode_explicit` serve para registrar se este modo foi especificado explicitamente pelo operador: quando os certificados estiverem disponíveis, apenas o modo inferido será elevado para `allow`, enquanto o `disabled` especificado explicitamente permanecerá inalterado. `auto_create_keyspace` controla se o espaço de chaves será criado automaticamente quando estiver ausente.

Restrições de chave:

- `default_org_timeout` serve apenas como modelo durante a criação com `CREATE ORG`; o valor padrão `0` indica que não há limite. Não existe um limite máximo global rígido de tempo de espera em tempo de execução.
- O tempo de espera da sessão é determinado pelo valor mínimo não nulo entre os níveis de organização, banco de dados, papel e sessão; `SET ... = 0` ou valores excessivamente grandes não podem substituir os limites não nulos dos níveis superiores.
- Valores padrão de `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` assume `None` por padrão.

## Semântica de Execução de Instruções

- `SimpleQuery` pode conter múltiplas instruções: `execute_simple` as executa uma a uma, conforme os delimitadores fornecidos pelo parser, retornando a saída de cada instrução e parando na primeira falha. Uma falha dentro de uma transação explícita reverte a transação corrente e entra no estado `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` mantêm a profundidade dos pontos de salvamento dentro da transação corrente; usá-los fora de uma transação retorna `25P01`. `BEGIN ISOLATION LEVEL ...` inicia uma transação com o nível de isolamento solicitado; desvios de escrita em transações serializáveis são rejeitados no commit por meio de verificação de predicado, retornando `40001`.
- Os Portais pendentes são materializados e todas as suas linhas são armazenadas em cache no primeiro `Execute`; chamadas subsequentes de `Execute` apenas recortam o resultado com base no deslocamento, sem replay de DML. O tempo de espera é verificado antes da vinculação.
- CTEs de modificação de dados executam primeiro `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializando as linhas retornadas como uma relação `VALUES`, e depois executam a instrução principal; CTEs modificadoras sem `RETURNING` não são suportadas. Em transações implícitas, a instrução inteira é confirmada na mesma transação.
- Os cursores SQL são materializados dentro de transações por meio de `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` suportam `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` e `BACKWARD`. `CLOSE` fecha um cursor individual ou todos os cursores. Cursores não retidos são fechados no commit ou rollback. `WITH HOLD` retorna `0A000`.
- Os timestamps de instrução (como `now()` e `current_timestamp`) permanecem consistentes entre todas as linhas e expressões dentro da mesma instrução.
- DML sem `RETURNING` ainda gera `INSERT 0 N`, `UPDATE N` e `DELETE N` com base no número real de linhas afetadas.
- `ON CONFLICT DO UPDATE` substitui as colunas da cláusula `SET` apenas pelos valores da linha conflitante. Tanto `EXCLUDED` quanto as colunas da tabela de destino podem participar do cálculo de expressões. Quando `anydb.on_conflict_defer_autoid` está habilitado, as colisões de chave primária e índice único são detectadas antes da alocação de AutoID. Falhas na escrita reverterão a última alocação de AutoID. O segundo acerto no mesmo alvo de conflito dentro do mesmo comando retorna `21000`. `DO UPDATE`, `DO SELECT` e `MERGE` carregam, respectivamente, as mensagens de erro nativas do PostgreSQL.

## Capacidades de segundo nível

`SessionHandle` processa um conjunto de instruções estendidas antes do planejador:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` e `SELECT func()` sem parâmetros são compilados e executados por `anydb_plpgsql`. O host atual executa apenas fluxo de controle, atribuições, `RAISE` e expressões. SQL embutido no corpo de funções retorna `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registram descritores para `anydb_trigger`. Antes e depois de `INSERT`/`UPDATE`/`DELETE`, os gatilhos de nível de instrução `BEFORE`/`AFTER` são acionados uma vez por evento. Os protocolos de consulta simples e consulta estendida compartilham o mesmo caminho de gatilho. Gatilhos de nível de linha e gatilhos de tabela de transição ainda exigem suporte de pipeline de linhas do executor.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` cria um diretório `anydb_partition`. `partition_for(table, key)` retorna a partição física correspondente.
- `to_tsvector(...) @@ to_tsquery(...)` é avaliado diretamente por `anydb_fts`. Os parâmetros são separados por vírgulas no nível superior; vírgulas dentro de strings não são tratadas como delimitadores. `LISTEN`/`UNLISTEN`/`NOTIFY` são distribuídos por meio da tabela de escuta de sessões do motor. `take_notification_li()` recupera e entrega as notificações. `NOTIFY` só é entregue no commit da transação. Itens pendentes são descartados em caso de rollback ou falha da instrução. `rls_visible(table, cmd, ...)` determina a visibilidade de linhas usando `RlsPolicy`/`RlsPlan`.

## Topologia e desligamento

`new()` seleciona um núcleo por meio de `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Quando `pin_cpu_li` não é vazio, utiliza-se `Placement::PinList`. Se a fixação de CPU for recusada em um contêiner restrito, o núcleo selecionado é mantido e um log de advertência explícito é registrado.

`run_topology()` utiliza `hio::run_each` para iniciar os `N + 1` threads fixados reais. Cada thread chama internamente `pin_verify`. O núcleo Infra coleta `CoreState` de todos os núcleos de trabalho, entrega os endpoints de recebimento derivados de `ChangeWatcher` aos núcleos de trabalho correspondentes, conclui o fatiamento de faturamento e avança os pontos de segurança de GC no cluster real. Cada núcleo de trabalho constrói seu próprio motor e executa o ciclo de trabalho fornecido pelo chamador.

O núcleo Infra detém exclusivamente o pipeline CDC de diretório ordenado, a coordenação de GC e a liquidação de faturamento. Não há compartilhamento de estado de negócios gravável entre os núcleos de trabalho. `CdcPipeline` projeta as alterações confirmadas como entradas compactas de `InvalidationKey`. `ChangeWatcher` distribui as entradas, na ordem de confirmação, aos processadores de invalidação de diretório, organização, AutoID e partição de cada núcleo de trabalho. Quando a fila circular de um núcleo de trabalho fica cheia, as atualizações são mescladas em uma única notificação de invalidação total e entregues após a recuperação, sem perda silenciosa. A assembly embarcada de thread único compartilha os mesmos endpoints de `ChangeWatcher` com `run_topology`.

O slot singleton é um sinalizador atômico em nível de processo. A criação de uma segunda instância no mesmo processo retorna `Error::DuplicateInstance`. Após a liberação da primeira instância, o sinalizador é desmarcado. `shutdown()` interrompe a aceitação de tarefas e libera o sinalizador, não deixando qualquer handle residual.
