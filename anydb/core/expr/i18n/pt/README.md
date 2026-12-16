# anydb_expr

O kernel de expressões escalares de computação pura do anydb.

As expressões são compiladas em uma fatia plana de `ExprIr`; o mesmo IR orienta tanto a avaliação de linha única sem alocação quanto a avaliação de micro-lotes colunares baseada em `fearless_simd`. As funções integradas cobrem escalares comuns do PostgreSQL 19, inteiros estendidos e JSONB.

Não tem dependência de parser, catálogo ou mecanismo de armazenamento e pode ser executado offline sem conexão com banco de dados.

## Uso

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expressão constante: 2 + 3, reside diretamente no segmento somente leitura.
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

// A dobra de constantes é concluída em tempo de compilação.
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

// Avaliação colunar: o mesmo IR filtra um micro-lote e atualiza o vetor de seleção.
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

Consulte `examples/expr.rs` para um exemplo completo.

## Recursos

Por padrão, nenhum recurso de dialeto é ativado; apenas o kernel escalar agnóstico a dialetos e a semântica do PostgreSQL são compilados.

- `pg`: Semântica do PostgreSQL e determinação de pushdown.
- `mariadb`: Aritmética do MariaDB, `ENUM`/`SET`, `YEAR`, conversão de texto vetorial, JSON e o módulo `MATCH AGAINST`.
- `oracle`: Funções específicas do Oracle, incluindo `NVL`, `DECODE`, `TO_CHAR`, ramificações de data e expressões regulares.

Cada crate upstream habilita apenas os dialetos que efetivamente avalia; por isso, as compilações do Valkey e do plano de controle não compilam expressões de dialetos SQL.

## Interfaces

- `ExprIr`, `ExprId`, `ExprNode`: uma árvore de expressões plana na qual nós e argumentos são armazenados em duas fatias separadas, suportando constantes `'static const` e redução em tempo de compilação.
- `EvalCtx`, `eval_row`: avaliação de linha única executada iterativamente em um quadro de pilha fixo; operações aritméticas e comparações não realizam alocações.
- `eval_batch`, `eval_batch_project`: avaliação em micro-lotes colunares; a filtragem e as projeções aritméticas com `int4` utilizam SIMD, atualizam o `SelVec` e produzem resultados consistentes com a avaliação de linha única.
- `can_cast`, `type_class`: uma matriz de conversão em tempo de compilação que distingue conversões implícitas, de atribuição e explícitas.
- `FuncId`, `FUNC_BY_NAME`: um registro de funções integradas que utiliza o hashing perfeito `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: determinação da semântica de pushdown do TiKV, com memoização sobre subexpressões comuns em `ExprIr` e complexidade de `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipo estático, precisão `numeric` e colação de texto para colunas e parâmetros.

## Funções integradas

- Stringas: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; a busca por substrings é implementada por `memchr::memmem`.
- Expressões regulares: apenas os operadores regex definidos pelo usuário e as funções `regexp_*` utilizam `regex` e `fancy-regex`.
- Tempo e UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, além de `uuidv4` e `uuidv7`.
- JSONB: funções correspondentes a `->`, `->>`, `#>`, `#>>`, `@>` e `?`, implementadas por `sonic-rs`.
- Aritmética e hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` e mais.
- Vetores: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; o microkernel é consistente com o `VectorFloat32` do TiKV.
- As verificações de overflow e divisão por zero para inteiros estendidos (`i8` a `u128`) são delegadas a `anydb_int`.

## Pushdown do TiKV

- `ExactPushable`: operadores cuja semântica é totalmente equivalente à do TiKV, incluindo lógica de três valores, `IS NULL`, comparações de inteiros e binários de comprimento fixo, `vec_l2_norm` e `vec_dims`.
- `GuardPushable`: empilhável apenas após a camada de execução comprovar as condições necessárias. Operadores de ponto flutuante exigem que os operandos e resultados sejam finitos; a divisão de inteiros exige um divisor diferente de zero e um quociente que não transborde; operadores de distância vetorial exigem que o acúmulo de `f32` não transborde; a distância do cosseno exige, adicionalmente, vetores não nulos; `numeric` exige que a precisão não exceda 38 dígitos.
- `LocalOnly`: operadores que não podem ser mantidos consistentes com o TiKV, como conversão de ponto flutuante para inteiro, valores `numeric` ilimitados ou com mais de 38 dígitos, expressões regulares `~`/`~*`, colações que não sejam C, `JSONB` e `INET`, bem como literais `Int128`/`Uint128`/`Uuid` e parâmetros não substituídos que o compilador TiPB não consegue emitir.

## Semântica

- Lógica de três valores: `AND` e `OR` realizam avaliação curta; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` e `NULLIF` seguem a semântica do PostgreSQL.
- O transbordamento retorna `22003`; a divisão por zero retorna `22012`.
- A filtragem em lote retém apenas as linhas cujo resultado é `TRUE`; um vetor de seleção existente é intersectado bit a bit.
