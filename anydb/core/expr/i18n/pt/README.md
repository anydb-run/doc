# anydb_expr

O kernel de expressões escalares de computação pura do anydb.

A expressão é compilada para um fatiamento plano de `ExprIr`; a mesma representação intermediária impulsiona tanto a avaliação de linha única sem alocação quanto a avaliação em microlotes colunar baseada em `fearless_simd`. As funções integradas abrangem funções escalares comuns do PostgreSQL 19, inteiros estendidos e JSONB.

Não depende de parser, catálogo ou mecanismo de armazenamento, podendo ser executado offline sem conexão com o banco de dados.

## Uso

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expressão constante: 2 + 3, alocada diretamente no segmento somente leitura.
const SUM_NODE_LI: &[ExprNode] = &[
  ExprNode::Int4(2),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
const SUM: ExprIr<'static> = ExprIr::from_node_li(SUM_NODE_LI);

// A redução de constantes é concluída em tempo de compilação.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Avaliação de linha única: os valores das colunas são fornecidos pelo contexto de avaliação.
const ROW_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let row = [Datum::Int4(7)];
let ctx = EvalCtx::new(&row, &[]);
let row_expr = ExprIr::from_node_li(ROW_NODE_LI);
assert_eq!(eval_row(&row_expr, ExprId(2), &ctx)?, Datum::Int4(10));

// Avaliação colunar: a mesma representação intermediária filtra os microlotes e atualiza o vetor de seleção.
const FILTER_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(5),
  ExprNode::Binary {
    op: BinaryOp::Gt,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let mut batch = BatchChunk::new(&[SqlType::Int4])?;
batch.push_row(&[Datum::Int4(3)])?;
batch.push_row(&[Datum::Int4(9)])?;
batch.push_row(&[Datum::Null])?;

let filter = ExprIr::from_node_li(FILTER_NODE_LI);
eval_batch(&filter, ExprId(2), &mut batch, &[])?;
assert_eq!(batch.selected().collect::<Vec<_>>(), vec![1]);
# Ok::<(), anydb_expr::Error>(())
```

Para um exemplo completo, consulte `examples/expr.rs`.

## Recursos

Por padrão, nenhum recurso de dialecto é habilitado; apenas os núcleos escalares independentes de dialecto e a semântica do PostgreSQL são compilados.

- `pg`: semântica do PostgreSQL e verificação de pushdown.
- `mariadb`: aritmética do MariaDB, `ENUM`/`SET`, `YEAR`, conversão de texto vetorial, JSON e o módulo `MATCH AGAINST`.
- `oracle`: funções específicas do Oracle, incluindo `NVL`, `DECODE`, `TO_CHAR`, datas e ramificações de expressões regulares.

Cada crate de origem habilita apenas o dialecto que efetivamente avalia; por isso, as compilações do Valkey e do plano de controle não compilam expressões de dialecto SQL.

## Interfaces

- `ExprIr`, `ExprId`, `ExprNode`: uma árvore de expressões plana na qual os nós e os parâmetros são armazenados em dois fatiamentos separados, suportando constantes `'static const` e redução em tempo de compilação.
- `EvalCtx`, `eval_row`: avaliação de linha única executada iterativamente sobre um quadro de pilha fixo; as operações aritméticas e de comparação não realizam alocação de memória.
- `eval_batch`, `eval_batch_project`: avaliação em microlotes colunar; a filtragem e a projeção aritmética de `int4` usam SIMD, atualizam o `SelVec` e geram resultados consistentes com a avaliação de linha única.
- `can_cast`, `type_class`: uma matriz de conversão em tempo de compilação para distinguir entre conversões implícitas, de atribuição e explícitas.
- `FuncId`, `FUNC_BY_NAME`: registro de funções integradas que utiliza o hashing perfeito do `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: verificador da semântica de pushdown do TiKV, que memoiza subexpressões comuns em `ExprIr` com complexidade de `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipos estáticos de colunas e parâmetros, precisão de `numeric` e regras de ordenação de texto.

## Funções integradas

- Strings: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; a busca de substrings é suportada por `memchr::memmem`.
- Expressões regulares: apenas os operadores regex definidos pelo usuário e as funções `regexp_*` utilizam `regex` e `fancy-regex`.
- Tempo e UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, além de `uuidv4` e `uuidv7`.
- JSONB: funções correspondentes a `->`, `->>`, `#>`, `#>>`, `@>` e `?`, suportadas por `sonic-rs`.
- Matemática e hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` e outras.
- Vetores: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; o micronúcleo é compatível com `VectorFloat32` do TiKV.
- A verificação de overflow e divisão por zero para inteiros estendidos (de `i8` a `u128`) é delegada a `anydb_int`.

## Pushdown do TiKV

- `ExactPushable`: operadores semanticamente totalmente equivalentes ao TiKV, incluindo lógica de três valores, `IS NULL`, comparações de inteiros e binários de comprimento fixo, `vec_l2_norm` e `vec_dims`.
- `GuardPushable`: só pode ser empurrado para baixo após a camada de execução comprovar que as condições necessárias foram atendidas. Os operadores de ponto flutuante exigem que os operandos e o resultado sejam valores finitos; a divisão de inteiros exige que o divisor não seja zero e que o quociente não transborde; os operadores de distância vetorial exigem que a acumulação de `f32` não transborde; a distância de cosseno também exige que o vetor não seja nulo; `numeric` exige que a precisão não ultrapasse 38 dígitos.
- `LocalOnly`: operadores que não conseguem manter semântica consistente com o TiKV, como conversão de ponto flutuante para inteiro, valores `numeric` ilimitados ou com mais de 38 dígitos, operadores de expressão regular `~`/`~*`, regras de ordenação que não sejam C, `JSONB` e `INET`, além de literais `Int128`/`Uint128`/`Uuid` e parâmetros não substituídos que o compilador TiPB não consegue gerar.

## Semântica

- Lógica de três valores: `AND` e `OR` suportam avaliação de curto-circuito; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` e `NULLIF` seguem a semântica do PostgreSQL.
- O overflow retorna `22003`; a divisão por zero retorna `22012`.
- A filtragem em lote mantém apenas as linhas cujo resultado seja `TRUE`; o vetor de seleção existente é submetido a uma operação E bit a bit.
