# anydb_expr

El núcleo de expresiones escalares de computación pura de anydb.

Las expresiones se compilan en un tramo plano de `ExprIr`; el mismo IR impulsa tanto la evaluación de fila individual sin asignaciones como la evaluación de microlotes columnares basada en `fearless_simd`. Las funciones integradas cubren escalares comunes de PostgreSQL 19, enteros extendidos y JSONB.

No depende de un analizador, catálogo ni motor de almacenamiento, y puede ejecutarse sin conexión a base de datos.

## Uso

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expresión constante: 2 + 3, reside directamente en el segmento de solo lectura.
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

// El plegado de constantes se completa en tiempo de compilación.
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

// Evaluación columnar: el mismo IR filtra un microlote y actualiza el vector de selección.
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

Vea `examples/expr.rs` para un ejemplo completo.

## Funcionalidades

De forma predeterminada, no se habilita ninguna funcionalidad de dialecto; solo se compila el núcleo escalar independiente de dialecto y las semánticas de PostgreSQL.

- `pg`: Semánticas de PostgreSQL y determinación de pushdown.
- `mariadb`: Aritmética de MariaDB, `ENUM`/`SET`, `YEAR`, conversión de texto de vector, JSON y el módulo `MATCH AGAINST`.
- `oracle`: Funciones específicas de Oracle, incluidas `NVL`, `DECODE`, `TO_CHAR`, y ramas de fecha y expresiones regulares.

Cada crate upstream habilita únicamente los dialectos que realmente evalúa; por lo tanto, las compilaciones de Valkey y control-plane no compilan expresiones de dialectos SQL.

## Interfaces

- `ExprIr`, `ExprId`, `ExprNode`: un árbol de expresiones plano donde los nodos y argumentos se almacenan en dos slices separadas, admitiendo constantes `'static const` y plegado en tiempo de compilación.
- `EvalCtx`, `eval_row`: evaluación de una sola fila ejecutada iterativamente en un marco de pila fijo; las operaciones aritméticas y comparaciones no realizan asignaciones de memoria.
- `eval_batch`, `eval_batch_project`: evaluación por micro-lotes en formato de columnas; la filtración y las proyecciones aritméticas de `int4` utilizan SIMD, actualizan `SelVec` y producen resultados consistentes con la evaluación de fila individual.
- `can_cast`, `type_class`: una matriz de conversiones en tiempo de compilación que distingue entre conversiones implícitas, de asignación y explícitas.
- `FuncId`, `FUNC_BY_NAME`: un registro de funciones integradas que utiliza hash perfecto de `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: determinación de la semántica de empuje a TiKV, memorizada sobre subexpresiones comunes en `ExprIr` con complejidad `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipo estático, precisión de `numeric` y colación de texto para columnas y parámetros.

## Funciones integradas

- Cadenas: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; la búsqueda de subcadenas está respaldada por `memchr::memmem`.
- Expresiones regulares: únicamente los operadores de regex definidos por el usuario y las funciones `regexp_*` utilizan `regex` y `fancy-regex`.
- Fecha y hora y UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, así como `uuidv4` y `uuidv7`.
- JSONB: funciones correspondientes a `->`, `->>`, `#>`, `#>>`, `@>` y `?`, respaldadas por `sonic-rs`.
- Matemáticas y hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, entre otras.
- Vectores: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; el micro-núcleo es consistente con `VectorFloat32` de TiKV.
- Las comprobaciones de desbordamiento y división por cero para enteros extendidos (desde `i8` hasta `u128`) se delegan en `anydb_int`.

## Pushdown de TiKV

- `ExactPushable`: operadores cuya semántica es plenamente equivalente a la de TiKV, incluyendo la lógica de tres valores, `IS NULL`, comparaciones de enteros y binarios de longitud fija, `vec_l2_norm` y `vec_dims`.
- `GuardPushable`: solo se puede enviar después de que la capa de ejecución demuestre las condiciones requeridas. Los operadores de punto flotante exigen que los operandos y los resultados sean finitos; la división de enteros requiere un divisor distinto de cero y un cociente que no provoque desbordamiento; los operadores de distancia vectorial exigen que la acumulación de `f32` no se desborde; la distancia del coseno requiere además vectores distintos de cero; `numeric` exige una precisión que no supere los 38 dígitos.
- `LocalOnly`: operadores que no pueden mantenerse coherentes con TiKV, como la conversión de punto flotante a entero, los valores `numeric` ilimitados o de más de 38 dígitos, las expresiones regulares `~`/`~*`, las colaciones que no sean C, `JSONB` e `INET`, así como los literales `Int128`/`Uint128`/`Uuid` y los parámetros no reemplazados que el compilador TiPB no puede emitir.

## Semántica

- Lógica de tres valores: `AND` y `OR` realizan evaluación corta; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` y `NULLIF` siguen la semántica de PostgreSQL.
- El desbordamiento devuelve `22003`; la división por cero devuelve `22012`.
- El filtrado por lotes conserva únicamente las filas cuyo resultado sea `TRUE`; el vector de selección existente se interseca mediante una operación bit a bit.
