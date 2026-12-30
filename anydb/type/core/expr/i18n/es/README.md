# anydb_expr

El núcleo de expresiones escalares de computación pura de anydb.

Las expresiones se compilan como una rebanada plana de `ExprIr`; la misma representación intermedia impulsa tanto la evaluación de fila única con asignación cero como la evaluación de microlotes columnar basada en `fearless_simd`. Las funciones integradas cubren los operadores escalares comunes de PostgreSQL 19, los enteros extendidos y JSONB.

No depende de un analizador, un catálogo ni un motor de almacenamiento; puede ejecutarse en modo sin conexión, sin necesidad de una conexión a base de datos.

## Uso

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expresión constante: 2 + 3, reside directamente en un segmento de solo lectura.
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

// El plegado de constantes se realiza en tiempo de compilación.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Evaluación de fila individual: los valores de las columnas son proporcionados por el contexto de evaluación.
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

// Evaluación columnar: la misma representación intermedia filtra microlotes y actualiza el vector de selección.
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

Para un ejemplo completo, consulte `examples/expr.rs`.

## Funcionalidades

Por defecto no se habilita ninguna característica de dialecto; solo se compilan los núcleos escalares independientes del dialecto y la semántica de PostgreSQL.

- `pg`: semántica de PostgreSQL y determinación de pushdown.
- `mariadb`: aritmética de MariaDB, `ENUM`/`SET`, `YEAR`, conversión de texto vectorial, JSON y el módulo `MATCH AGAINST`.
- `oracle`: funciones específicas de Oracle, incluidas `NVL`, `DECODE`, `TO_CHAR`, ramas de fechas y expresiones regulares.

Cada crate upstream solo habilita los dialectos que evalúa efectivamente; por lo tanto, las compilaciones de Valkey y del plano de control

## Interfaces

- `ExprIr`、`ExprId`、`ExprNode`: un árbol de expresiones plano en el que los nodos y los parámetros se almacenan en dos slices independientes, con soporte para constantes `'static const` y plegado de constantes en tiempo de compilación.
- `EvalCtx`、`eval_row`: evaluación fila a fila que se ejecuta de forma iterativa sobre un marco de pila fijo; las operaciones aritméticas y de comparación no asignan memoria.
- `eval_batch`、`eval_batch_project`: evaluación por micro-lotes en formato columnar; el filtrado y las proyecciones aritméticas con `int4` emplean SIMD, actualizan `SelVec` y generan resultados coherentes con la evaluación fila a fila.
- `can_cast`、`type_class`: una matriz de conversiones en tiempo de compilación para distinguir entre conversiones implícitas, conversiones por asignación y conversiones explícitas.
- `FuncId`、`FUNC_BY_NAME`: registro de funciones integradas que emplea el hash perfecto de `phf`.
- `is_tikv_pushable`、`TiKvPushdownPolicy`、`PushdownGuard`: determinantes de la semántica de pushdown de TiKV, con memorización de subexpresiones comunes en `ExprIr` y una complejidad de `O(V + E)`.
- `SchemaHint`、`ColumnHint`: tipos estáticos de columnas y parámetros, precisión de `numeric` y reglas de ordenación de texto.

## Funciones integradas

- Cadenas: `lower`、`upper`、`casefold`、`length`、`substr`、`strpos`、`replace`、`split_part`、`like`、`ilike`、`format`; la búsqueda de subcadenas está respaldada por `memchr::memmem`.
- Expresiones regulares: solo los operadores regex definidos por el usuario y las funciones `regexp_*` utilizan `regex` y `fancy-regex`.
- Tiempo y UUID: `now`、`date_trunc`、`extract`、`age`、`timezone`, así como `uuidv4` y `uuidv7`.
- JSONB: funciones correspondientes a `->`、`->>`、`#>`、`#>>`、`@>` y `?`, respaldadas por `sonic-rs`.
- Matemáticas y hash: `abs`、`ceil`、`floor`、`round`、`sqrt`、`power`、`crc32`, etc.
- Vectores: `vec_l1_distance`、`vec_l2_distance`、`vec_cosine_distance`、`vec_negative_inner_product`、`vec_l2_norm`、`vec_dims`; el microneúcleo es coherente con `VectorFloat32` de TiKV.
- Las comprobaciones de desbordamiento y división por cero en los enteros extendidos (de `i8` a `u128`) se delegan a `anydb_int`.

## Pushdown de TiKV

- `ExactPushable`: operadores cuya semántica es completamente equivalente a la de TiKV, incluida la lógica de tres valores, `IS NULL`, comparaciones de enteros y binarios de longitud fija, `vec_l2_norm` y `vec_dims`.
- `GuardPushable`: solo pueden aplicarse mediante pushdown una vez que la capa de ejecución demuestra que se cumplen las condiciones necesarias. Los operadores de punto flotante exigen que tanto los operandos como el resultado sean valores finitos; la división de enteros exige que el divisor no sea cero y que el cociente no se desborde; los operadores de distancia vectorial exigen que la acumulación en `f32` no se desborde; la distancia coseno exige además que los vectores no sean nulos; `numeric` exige que la precisión no supere los 38 dígitos.
- `LocalOnly`: operadores cuya semántica no puede mantenerse coherente con TiKV, como la conversión de punto flotante a entero, los valores `numeric` ilimitados o de más de 38 dígitos, los operadores de expresiones regulares `~`/`~*`, las reglas de ordenación que no son C, `JSONB` e `INET`, así como los literales `Int128`/`Uint128`/`Uuid` y los parámetros no sustituidos que el compilador de TiPB no puede generar.

## Semántica

- Lógica de tres valores: `AND` y `OR` admiten evaluación de cortocircuito; `NOT`、`IS [NOT] DISTINCT FROM`、`CASE`、`COALESCE` y `NULLIF` siguen la semántica de PostgreSQL.
- El desbordamiento devuelve `22003`; la división por cero devuelve `22012`.
- El filtrado por lotes solo conserva las filas cuyo resultado es `TRUE`; el vector de selección existente se combina mediante AND bit a bit.
