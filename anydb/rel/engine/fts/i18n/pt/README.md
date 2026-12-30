# anydb_fts

As três capacidades secundárias do anydb: busca em texto integral, segurança em nível de linha e notificações de eventos do cluster.

Os três subsistemas são independentes entre si e todos projetados com base na propriedade de um único núcleo: sessões, cache de planos e handles de armazenamento não são compartilhados entre threads; entre núcleos, as mensagens são transmitidas apenas por meio de `hio_mesh`.

## Busca em texto integral

`TsVector` armazena os tokens, posições e pesos em ordem lexicográfica; `TsQuery` suporta `&`, `|`, `!` e frases posicionais com `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

A configuração em inglês descarta as palavras de parada, mas a contagem de posições continua normalmente, de modo que a distância entre palavras de parada em frases permanece consistente com a do PostgreSQL. A tokenização realiza apenas a conversão para minúsculas em ASCII; caracteres multibyte são mantidos conforme seus bytes originais.

O índice invertido não insere uma posting list inteira em uma única chave. Todas as linhas compartilham o prefixo `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` permite que motores não SQL substituam esse prefixo pela lógica `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || fragmento u48`: fragmento compactado, cujo valor é um `roaring::RoaringBitmap`; cada fragmento contém no máximo `2^16` deslocamentos de documentos.
- `\x02 || doc_id`: linha compacta que mapeia um documento para um handle; `\x03 || tipo || handle`: mapeia um handle para um número de documento.
- `\x04 || token || \x01 || doc_id`: incremento de `+1` / `-1` gravado online.
- `\x06 || doc_id`: `tsvector` completo, lido apenas durante a verificação precisa de frases ou ordenação.
- `\x07 || doc_id`: linha de estatísticas BM25, codificando o comprimento do documento e a frequência de cada token, de modo que a ordenação não precise reler o vetor completo.

Os números de documento são alocados pela sequência `GinDoc` do `anydb_autoid`; reinicializações, exclusões e compactações nunca retrocedem a sequência.

A avaliação booleana primeiro compila a consulta em um programa pós-fixado e depois a executa iterativamente, sem criar um future encapsulado para cada nó. O `Not` escaneia as linhas de documentos por meio de um complemento em fluxo, sem materializar todos os documentos previamente; os termos negativos do `And` são subtraídos diretamente dos resultados do termo anterior. A negação de frases e a negação ponderada ainda exigem verificação precisa por posição ou peso, razão pela qual o conjunto completo de candidatos é mantido e reduzido pela verificação de retorno à tabela. A verificação de retorno à tabela lê vetores e handles em páginas, conforme `SCAN_PAGE`; consultas amplas não mantêm todos os vetores residentes simultaneamente.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

Em ambiente de produção, o `TiKvGinStore` vincula o `GinStore` ao `SqlTxn` atual; cada método de leitura e escrita primeiro verifica e aplica o `TimeoutBudget` do chamador, retornando `Error::Timeout` se o orçamento expirar antes que as requisições em lote sejam enviadas. O restante da implementação do `GinStore` pode ser usado para incorporação e testes.

## Segurança em nível de linha

`RlsPolicy` corresponde a uma linha de `pg_policy`. `RlsPlanner::compile` compila um `RlsRequest` em `using`, `check`, uma barreira de segurança e uma chave de cache de plano.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

A combinação das regras segue a mesma lógica do PostgreSQL: políticas `PERMISSIVE` são combinadas primeiro com `OR`, políticas `RESTRICTIVE` com `AND`, e os dois grupos são combinados entre si com `AND`. Se nenhuma política permissiva aplicável existir, o acesso é negado por padrão. Um `role_li` vazio na política indica `PUBLIC`.

`WITH CHECK` abrange `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` e `COPY FROM`. Quando uma instrução de atualização não especifica `WITH CHECK`, recorre-se a `USING`. A falha na verificação retorna `Error::RlsViolation`, com SQLSTATE `42501`; a mensagem de erro indica a primeira política que efetivamente contribuiu com uma expressão `WITH CHECK`, e não uma política que participou apenas de `USING` ou foi usada apenas em `SELECT`.

A barreira `LEAKPROOF` divide o predicado da política em duas partes:

- `barrier.pushdown` contém apenas expressões leakproof, que podem ser empurradas com segurança para o armazenamento ou para o índice;
- `barrier.local` contém as demais expressões e deve ser avaliado acima da barreira.

Condições fornecidas pelo usuário que não são leakproof nunca são executadas antes do predicado da política; em `1 / (secret - 10)`, as linhas ocultadas pela política não são visíveis. O `AND` é dividido termo a termo; se um único ramo de um `OR` não for leakproof, todo o `OR` permanece no local.


A chave de cache de plano `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` inclui a função efetiva após a resolução do contexto de segurança da view, bem como o escopo do modo A fixado no predicado. Views `SECURITY DEFINER` correspondem às políticas com base na função proprietária e carregam explicitamente, por meio de `SecurityMode::definer`, os sinais `bypass_rls`/`is_owner` do proprietário; assim, mesmo um chamador com `BYPASSRLS` ou com a identidade do proprietário da tabela não pode elevar os privilégios dessa função. Views `SECURITY INVOKER` usam os próprios sinais do chamador.

Uma única instrução `INSERT ... ON CONFLICT DO UPDATE` ou `MERGE` pode percorrer vários ramos. `RlsPlan::branch_check_li` e `branch_using_li` mantêm predicados independentes para cada ação; `enforce_branch` e `visible_branch` verificam apenas os ramos efetivamente executados, enquanto `enforce` mantém um `AND` conservativo sobre todos os ramos.

`FilterPlan::barrier` indica se ainda é necessária uma barreira após a combinação do predicado da política com as condições do usuário; mesmo que a política seja inteiramente leakproof, esse sinal permanece verdadeiro se as condições do usuário não forem leakproof.

## Notificações do cluster

`NotifyBuffer` armazena temporariamente `NOTIFY` dentro da transação:

- limite de 8000 bytes para a carga útil e 63 bytes para o nome do canal;
- eliminação de duplicatas de `(canal, carga útil)` dentro da mesma transação;
- registro da profundidade do `SAVEPOINT`; `RELEASE` mescla as notificações do nível interno com as do nível pai, enquanto `ROLLBACK TO` descarta apenas as do nível interno;
- Somente quando o chamador executa `COMMIT` é que o `commit_buffer` grava a notificação de sobrevivência no `MutationOverlay` da mesma transação.

A chave de `SYS_NOTIFY_LOG` é:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Todas as varreduras e o GC começam a partir do prefixo `(org_id, database_id)`, sem visibilidade entre organizações. Os intervalos de tempo são divididos a cada 60 segundos com base nos milissegundos físicos do TSO; o GC exclui apenas intervalos completos, sem tocar no intervalo atual.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

Ao ser construído, o `NotifyHub` recebe o `now_tso` inicial e começa a se inscrever a partir desse carimbo de data/hora, sem reproduzir o histórico anterior. Cada chamada a `poll` reinicia a varredura a partir desse nível e remove duplicatas com base na chave de persistência: as chaves são ordenadas por `start_ts`, mas as transações tornam-se visíveis na ordem de commit. Se a ordem das chaves fosse usada como nível, transações longas enviadas tardiamente seriam permanentemente ignoradas. O conjunto de desduplicação é o preço pago por essa correção; `advance_since_ts` avança o nível até o limite seguro de commit para o GC e limpa todas as chaves abaixo desse limite, mantendo o tamanho do conjunto limitado em assinaturas de longa duração.

`poll` insere o quadro `'A'` na fila da sessão de destino e, em seguida, desperta o Worker Core correspondente por meio do `CoreWakeGate` do `WakeMatrix`; um núcleo em execução não gera chamadas de sistema, e o despertar real ocorre apenas na transição de sono. `drain_core_frame_li` transfere todos os quadros pendentes de um núcleo para o Infra Core, que os envia pela mesh; por fim, a `SessionNotifyQueue` é mantida pelo próprio Worker Core, que a libera ao chamar `ready_for_query`.

Os quadros de cada sessão são enviados apenas na fronteira de `ReadyForQuery('I')`. As fronteiras `T` ou `E` continuam em cache, de modo que as notificações não são inseridas no meio de várias linhas de `DataRow`.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Restrições de uso

- Um índice e um conjunto de assinaturas de canal são pertencentes a um único núcleo; os escritores não compartilham memória e a comunicação entre núcleos é feita por meio de `hio_mesh`.
- As posições no documento usam `u16`, permitindo representar 16383 posições de tokens em um único documento.
- A tokenização apenas normaliza maiúsculas e minúsculas ASCII; o tokenizador não realiza stemming, e a configuração `english` apenas filtra palavras de parada.
- Os operandos de uma frase de posição devem ser tokens ou cadeias de frases; subexpressões booleanas envolvidas em `<->` não podem fornecer um intervalo de posição.
- O `NotifyHub` se inscreve com base no nível de todo o Hub e garante que transações enviadas tardiamente não sejam perdidas por meio da desduplicação de chaves; o log de persistência em si não é uma fila de ordem de commit.
- `drain_core_frame_li` é o ponto de entrega entre núcleos: os quadros saem do mapeamento do Hub e, por meio da mesh, chegam ao Worker que possui a sessão.
- O GC opera em intervalos de tempo completos; o intervalo atual não é limpo antecipadamente.

## Testes

`engine/fts/tests/` cobre:

- Intersseção de palavras de alta frequência entre fragmentos e mesclagem por compressão. O teste começa a alocar números de documentos antes da fronteira entre fragmentos e valida a mesclagem automática, a limpeza manual incremental e a consistência do conjunto de acertos antes e depois da mesclagem;
- Frases com `<->` e distância `<N>`, tombstones e reconstrução;
- Combinações de RLS frouxa/estrita, recusa padrão, `42501` do `WITH CHECK`, verificação de ramificações de ON CONFLICT/`MERGE`, barreiras `LEAKPROOF`, escopo do modo A e chaves de cache de plano;
- Desduplicação de notificações, rollback de `SAVEPOINT`, gravação de logs de commit/rollback, isolamento de organizações e bancos de dados, ausência de reprodução do histórico inicial, transações enviadas tardiamente, entrega de quadros entre núcleos, despertar de núcleos em sono e fronteiras de quadros de `ReadyForQuery('I')`.
