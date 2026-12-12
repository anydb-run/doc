# anydb_expr

Núcleo de expresiones escalares de cálculo puro de anydb.

Las expresiones se compilan en un slice plano `ExprIr`; el mismo IR impulsa simultáneamente la evaluación de una fila sin asignaciones y la evaluación en microlotes columnares basada en `fearless_simd`. Las funciones integradas cubren las escalares habituales de PostgreSQL 19, los enteros extendidos y JSONB.

No depende del analizador, el catálogo ni el motor de almacenamiento; puede ejecutarse sin conexión a una base de datos.

## Uso

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expresión constante: 2 + 3, alojada directamente en un segmento de solo lectura.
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

// Evaluación de una fila: los valores de columna los proporciona el contexto de evaluación.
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

// Evaluación columnar: el mismo IR filtra microlotes y actualiza el vector de selección.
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

Vea el ejemplo completo en `examples/expr.rs`.

## Características

Por defecto no se activa ninguna característica de dialecto; solo se compilan el núcleo escalar independiente del dialecto y la semántica de PostgreSQL.

- `pg`: semántica de PostgreSQL y determinación de empuje.
- `mariadb`: aritmética de MariaDB, `ENUM`/`SET`, `YEAR`, conversiones de texto vectorial, JSON y el módulo `MATCH AGAINST`.
- `oracle`: funciones específicas de Oracle, incluidas `NVL`, `DECODE`, `TO_CHAR`, fechas y expresiones regulares.

Cada crate de nivel superior solo activa el dialecto que realmente evalúa; Valkey y la construcción de la capa de control no compilan expresiones de dialecto SQL.

## Interfaz

- `ExprIr`, `ExprId`, `ExprNode`: árbol de expresiones plano; los nodos y los argumentos se almacenan en dos slices separados; admite constantes `'static const` y plegado en tiempo de compilación.
- `EvalCtx`, `eval_row`: evaluación de una fila; ejecución iterativa con un marco de pila fijo; la aritmética y las comparaciones no realizan asignaciones.
- `eval_batch`, `eval_batch_project`: evaluación en microlotes columnares; el filtrado y la proyección aritmética con `int4` emplean SIMD, actualizan `SelVec` y producen resultados coherentes con la evaluación de una fila.
- `can_cast`, `type_class`: matriz de conversión en tiempo de compilación; distingue entre implícitas, de asignación y explícitas.
- `FuncId`, `FUNC_BY_NAME`: registro de funciones integradas con hashing perfecto mediante `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: determinación de la semántica de empuje de TiKV, con memorización por subexpresiones comunes de `ExprIr`, complejidad `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipos estáticos de columnas y parámetros, precisión de `numeric` y reglas de ordenación de texto.

## Funciones integradas

- Cadenas: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; la búsqueda de subcadenas se basa en `memchr::memmem`.
- Expresiones regulares: solo el operador regular de usuario y las funciones `regexp_*` emplean `regex` y `fancy-regex`.
- Fecha y hora y UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, además de `uuidv4` y `uuidv7`.
- JSONB: funciones correspondientes a `->`, `->>`, `#>`, `#>>`, `@>`, `?`, basadas en `sonic-rs`.
- Matemáticas y hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, etc.
- Vectores: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; los micronúcleos son compatibles con `VectorFloat32` de TiKV.
- La comprobación de desbordamiento y división por cero para enteros extendidos de `i8` a `u128` se delega a `anydb_int`.

## Empuje a TiKV

- `ExactPushable`: operadores cuya semántica es totalmente equivalente, como la lógica de tres valores, `IS NULL`, comparaciones de enteros y binarios de longitud fija, `vec_l2_norm` y `vec_dims`.
- `GuardPushable`: solo se pueden empujar tras demostrar las condiciones en la capa de ejecución. Los operadores de punto flotante exigen que los operandos y el resultado sean finitos; la división de enteros exige que el divisor no sea cero y que el cociente no se desborde; las distancias vectoriales exigen que la acumulación de `f32` no se desborde; la distancia coseno exige además vectores no nulos; `numeric` exige una precisión no superior a 38.
- `LocalOnly`: operadores que no pueden mantener la coherencia con TiKV, como la conversión de punto flotante a entero, `numeric` sin límite o con más de 38 bits, expresiones regulares `~`/`~*`, reglas de ordenación distintas de C, `JSONB` e `INET`; también literales de `Int128`/`Uint128`/`Uuid` y parámetros no sustituidos que el compilador de TiPB no puede materializar.

## Semántica

- Lógica de tres valores: `AND` y `OR` cortocircuitan; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` son coherentes con PostgreSQL.
- El desbordamiento devuelve `22003` y la división por cero devuelve `22012`.
- El filtrado por lotes solo conserva las filas cuyo resultado es `TRUE`; si ya existe un vector de selección, se aplica una intersección bit a bit.
