# anydb_expr

Núcleo de expressões escalares puramente computacionais do anydb.

As expressões são compiladas em fatiamentos planos `ExprIr`, e o mesmo IR impulsiona simultaneamente a avaliação de linha única sem alocação e a avaliação em microlotes colunares baseada em `fearless_simd`. As funções integradas cobrem as escalares comuns do PostgreSQL 19, além de inteiros estendidos e JSONB.

Não depende de parser, catálogo nem mecanismo de armazenamento, podendo ser executado offline, sem conexão com um banco de dados.

## Uso

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expressão constante: 2 + 3, alocada diretamente em segmento somente leitura.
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

// Avaliação colunar: o mesmo IR filtra microlotes e atualiza o vetor de seleção.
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

Veja `examples/expr.rs` para um exemplo completo.

## Recursos

Por padrão, nenhum recurso de dialecto é ativado; apenas o núcleo escalar independente de dialecto e a semântica do PostgreSQL são compilados.

- `pg`: semântica do PostgreSQL e verificação de pushdown.
- `mariadb`: aritmética do MariaDB, `ENUM`/`SET`, `YEAR`, conversão de texto vetorial, JSON e módulo `MATCH AGAINST`.
- `oracle`: funções específicas do Oracle, incluindo `NVL`, `DECODE`, `TO_CHAR`, datas e ramificações de expressão regular.

Cada crate de nível superior ativa apenas o dialecto que efetivamente avalia; por isso, o Valkey e a construção do plano de controle não compilam expressões de dialecto SQL.

## Interfaces

- `ExprIr`, `ExprId`, `ExprNode`: árvore de expressões plana, com nós e parâmetros armazenados em dois fatiamentos separados, suportando constantes `'static const` e redução em tempo de compilação.
- `EvalCtx`, `eval_row`: avaliação de linha única, executada iterativamente com frame de pilha fixo; aritmética e comparações não realizam alocações.
- `eval_batch`, `eval_batch_project`: avaliação em microlotes colunares; o filtro e a projeção aritmética de `int4` utilizam SIMD, atualizando o `SelVec`; o resultado é consistente com a avaliação de linha única.
- `can_cast`, `type_class`: matriz de conversão em tempo de compilação, distinguindo entre implícita, de atribuição e explícita.
- `FuncId`, `FUNC_BY_NAME`: registro de funções integradas com hash perfeito via `phf`.
- `is_tikv_pushable`、`TiKvPushdownPolicy`、`PushdownGuard`: determinação da semântica de pushdown do TiKV, com memorização de subexpressões comuns em `ExprIr`, complexidade `O(V + E)`.
- `SchemaHint`、`ColumnHint`: tipos estáticos de colunas e parâmetros, precisão `numeric` e regras de ordenação de texto.

## Funções integradas

- Strings: `lower`、`upper`、`casefold`、`length`、`substr`、`strpos`、`replace`、`split_part`、`like`、`ilike`、`format`; a busca de substrings é baseada em `memchr::memmem`.
- Expressões regulares: apenas os operadores regulares de usuário e as funções `regexp_*` utilizam `regex` e `fancy-regex`.
- Data/hora e UUID: `now`、`date_trunc`、`extract`、`age`、`timezone`, além de `uuidv4` e `uuidv7`.
- JSONB: funções correspondentes a `->`、`->>`、`#>`、`#>>`、`@>`、`?`, baseadas em `sonic-rs`.
- Matemática e hash: `abs`、`ceil`、`floor`、`round`、`sqrt`、`power`、`crc32` etc.
- Vetores: `vec_l1_distance`、`vec_l2_distance`、`vec_cosine_distance`、`vec_negative_inner_product`、`vec_l2_norm`、`vec_dims`; o microkernel é compatível com `VectorFloat32` do TiKV.
- A verificação de transbordamento e divisão por zero para tipos inteiros estendidos de `i8` a `u128` é delegada a `anydb_int`.

## Pushdown do TiKV

- `ExactPushable`: operadores semanticamente totalmente equivalentes, incluindo lógica de três valores, `IS NULL`, comparações de inteiros e binários de comprimento fixo, `vec_l2_norm` e `vec_dims`.
- `GuardPushable`: só podem ser empurrados para baixo após a camada de execução provar as condições. Operadores de ponto flutuante exigem que operandos e resultados sejam finitos; divisão de inteiros exige que o divisor seja diferente de zero e que o quociente não transborde; distâncias de vetores exigem que a acumulação de `f32` não transborde; a distância cosenoidal também exige vetores não nulos; `numeric` exige que a precisão não ultrapasse 38.
- `LocalOnly`: operadores que não podem manter consistência com o TiKV, como conversão de ponto flutuante para inteiro, `numeric` ilimitado ou com mais de 38 dígitos, expressões regulares `~`/`~*`, regras de ordenação não C, `JSONB` e `INET`, além de literais `Int128`/`Uint128`/`Uuid` e parâmetros não substituídos que o compilador TiPB não consegue materializar.

## Semântica

- Lógica de três valores: `AND` e `OR` com curto-circuito; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` e `NULLIF` são consistentes com o PostgreSQL.
- Transbordamento retorna `22003`; divisão por zero retorna `22012`.
- A filtragem em lote retém apenas linhas cujo resultado seja `TRUE`; o vetor de seleção existente é combinado por interseção bit a bit.
