# anydb_expr

O núcleo de expresións escalares de cálculo puro de anydb.

As expresións compílanse nunha fatia plana de `ExprIr`; o mesmo IR permite tanto a avaliación dunha soa fila sen asignación de memoria como a avaliación de microlotes columnares baseada en `fearless_simd`. As funcións integradas abranguen as escalares habituais de PostgreSQL 19, enteiros estendidos e JSONB.

Non depende dun analizador, dun catálogo nin dun motor de almacenamento, e pode executarse sen conexión á base de datos.

## Uso

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expresión constante: 2 + 3, reside directamente no segmento de só lectura.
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

// A dobreaxe de constantes complétase no momento da compilación.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Avaliación dunha soa fila: os valores das columnas son proporcionados polo contexto de avaliación.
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

// Avaliación columnar: o mesmo IR filtra un microlote e actualiza o vector de selección.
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

Consulte `examples/expr.rs` para ver un exemplo completo.

## Funcionalidades

De maneira predeterminada, non se activa ningunha funcionalidade de dialecto; só se compilan o núcleo escalar independente do dialecto e a semántica de PostgreSQL.

- `pg`: semántica de PostgreSQL e determinación do pushdown.
- `mariadb`: aritmética de MariaDB, `ENUM`/`SET`, `YEAR`, conversión de texto vectorial, JSON e o módulo `MATCH AGAINST`.
- `oracle`: funcións específicas de Oracle, incluídas `NVL`, `DECODE`, `TO_CHAR` e as ramas de datas e expresións regulares.

Cada crate upstream activa só os dialectos que realmente avalia; as compilacións de Valkey e do plano de control polo tanto non compilan expresións de dialectos SQL.

## Interfaces

- `ExprIr`, `ExprId`, `ExprNode`: unha árbore de expresións plana onde os nós e os argumentos almacénanse en dous vectores separados, permitindo constantes `'static const` e pliegamento en tempo de compilación.
- `EvalCtx`, `eval_row`: avaliación dunha soa fila executada iterativamente nun marco de pila fixo; as operacións aritméticas e as comparacións non realizan allocation.
- `eval_batch`, `eval_batch_project`: avaliación de micro-lotes por columnas; o filtrado e as proxeccións aritméticas de `int4` usan SIMD, actualizan o `SelVec` e xeran resultados coherentes coa avaliación dunha soa fila.
- `can_cast`, `type_class`: unha matriz de casteo en tempo de compilación que distingue castes implícitos, de asignación e explícitos.
- `FuncId`, `FUNC_BY_NAME`: un rexistro de funcións integrais que usa `phf` con hash perfecto.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: determinación da semántica de pushdown de TiKV, memoizada sobre subexpresións comúns en `ExprIr` cunha complexidade de `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipo estático, precisión de `numeric` e colocación de texto para columnas e parámetros.

## Funcións integrais

- Cadeas: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; a busca de subcadeas está respaldada por `memchr::memmem`.
- Expresións regulares: só os operadores regex definidos polo usuario e as funcións `regexp_*` usan `regex` e `fancy-regex`.
- Tempo e UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, así como `uuidv4` e `uuidv7`.
- JSONB: funcións que corresponden a `->`, `->>`, `#>`, `#>>`, `@>`, e `?`, respaldadas por `sonic-rs`.
- Matemáticas e hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, entre outras.
- Vectores: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; o micro-núcleo é coherente co `VectorFloat32` de TiKV.
- As comprobacións de desborde e división por cero para enteiros estendidos (`i8` ata `u128`) deleganse en `anydb_int`.

## Pushdown de TiKV

- `ExactPushable`: operadores cuxa semántica é totalmente equivalente á de TiKV, incluíndo lóxica de tres valores, `IS NULL`, comparacións enteira e binaria de lonxitude fixa, `vec_l2_norm` e `vec_dims`.
- `GuardPushable`: empurrable só despois de que a capa de execución comprove as condicións necesarias. Os operadores de coma flotante requiren que os operandos e os resultados sexan finitos; a división enteira require un divisor non nulo e un cociente que non desborde; os operadores de distancia vectorial requiren que a acumulación en `f32` non desborde; a distancia coseno require, ademais, vectores non nulos; `numeric` require que a precisión non supere os 38 díxitos.
- `LocalOnly`: operadores que non se pode manter coherentes con TiKV, como a conversión de coma flotante a enteiro, valores `numeric` illimitados ou de máis de 38 díxitos, expresións regulares `~`/`~*`, colacións non-C, `JSONB` e `INET`, así como literais de `Int128`/`Uint128`/`Uuid` e parámetros non substituídos que o compilador TiPB non pode emitir.

## Semántica

- Lóxica de tres valores: `AND` e `OR` resólven por cortocircuíto; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` e `NULLIF` seguen a semántica de PostgreSQL.
- O desbordamento devolve `22003`; a división por cero devolve `22012`.
- A filtraxe por lotes só mantén as filas cuxo resultado é `TRUE`; un vector de selección existente interese bit a bit.
