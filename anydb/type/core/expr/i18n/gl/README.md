# anydb_expr

O núcleo de expresións escalares de cálculo puro de anydb.

As expresións compílanse nunha reixa plana de `ExprIr`; esta mesma representación intermedia impulsa tanto a avaliación dunha soa liña sen asignacións como a avaliación en microlotes columnares baseada en `fearless_simd`. As funcións integradas abranguen as habituais escalares de PostgreSQL 19, os enteiros de extensión e JSONB.

Non depende de ningún analizador, catálogo nin motor de almacenamento, polo que pode executarse sen conexión a ningunha base de datos.

## Uso

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expresión constante: 2 + 3, almacenada directamente nun segmento de só lectura.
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

// A simplificación de constantes realízase en tempo de compilación.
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

// Avaliación columnar: a mesma representación intermedia filtra os microlotes e actualiza o vector de selección.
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

Para un exemplo completo, consulte `examples/expr.rs`.

## Funcionalidades

Por defecto, non se activa ningunha característica de dialecto; só se compilan os núcleos escalares independentes do dialecto e a semántica de PostgreSQL.

- `pg`: semántica de PostgreSQL e determinación da capacidade de descida.
- `mariadb`: aritmética de MariaDB, `ENUM`/`SET`, `YEAR`, conversións de texto vectorial, JSON e o módulo `MATCH AGAINST`.
- `oracle`: funcións específicas de Oracle, incluídos `NVL`, `DECODE`, `TO_CHAR`, datas e a rama de expresións regulares.

Cada crate ascendente activa unicamente o dialecto que realmente avalía; por iso, as compilacións de Valkey e do plano de control non compilan expresións de dialectos SQL.

## Interfaces

- `ExprIr`, `ExprId`, `ExprNode`: unha árbore de expresións plana na que os nodos e os parámetros se almacenan en dúas reixas separadas, compatible con constantes `'static const` e con simplificación en tempo de compilación.
- `EvalCtx`, `eval_row`: avaliación dunha soa liña executada iterativamente sobre un marco de pilha fixo; as operacións aritméticas e de comparación non asignan memoria.
- `eval_batch`, `eval_batch_project`: avaliación columnar en microlotes; a filtraxe e a proxección aritmética con `int4` empregan SIMD, actualizan `SelVec` e xeran resultados compatibles coa avaliación dunha soa liña.
- `can_cast`, `type_class`: unha matriz de conversión en tempo de compilación que distingue entre conversións implícitas, de asignación e explícitas.
- `FuncId`, `FUNC_BY_NAME`: rexistro de funcións integradas que emprega o hash perfecto de `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: determinadores da semántica de descida de TiKV que memorizan as subexpresións comúns de `ExprIr`, cunha complexidade de `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipos estáticos das columnas e dos parámetros, precisión de `numeric` e regras de ordenación de texto.

## Funcións integrais

- Cadeas: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; a busca de subcadeas está soportada por `memchr::memmem`.
- Expresións regulares: unicamente os operadores regex definidos polo usuario e as funcións `regexp_*` empregan `regex` e `fancy-regex`.
- Data e UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, así como `uuidv4` e `uuidv7`.
- JSONB: funcións correspondentes a `->`, `->>`, `#>`, `#>>`, `@>` e `?`, soportadas por `sonic-rs`.
- Aritmética e hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` e outras.
- Vectores: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; o micronúcleo é compatible con `VectorFloat32` de TiKV.
- A comprobación de desbordamentos e divisións por cero para enteiros de extensión (de `i8` a `u128`) déixase en mans de `anydb_int`.

## Pushdown de TiKV

- `ExactPushable`: operadores cunha semántica totalmente equivalente á de TiKV, incluíndo a lóxica de tres valores, `IS NULL`, comparacións de enteiros e binarios de lonxitude fixa, `vec_l2_norm` e `vec_dims`.
- `GuardPushable`: só se poden descender despois de que a capa de execución demostre que se cumpren as condicións requiridas. Os operadores de punto flotante esixen que os operandos e o resultado sexan valores finitos; a división de enteiros esixe que o divisor sexa distinto de cero e que o cociente non se desborde; os operadores de distancia vectorial esixen que a acumulación de `f32` non se desborde; a distancia coseno tamén esixe que os vectores sexan distintos de cero; `numeric` esixe que a precisión non supere os 38 díxitos.
- `LocalOnly`: operadores cuxa semántica non pode manterse consistente con TiKV, como a conversión de punto flotante a enteiro, os valores `numeric` sen límite ou con máis de 38 díxitos, os operadores de expresións regulares `~`/`~*`, as regras de ordenación que non sexan C, `JSONB` e `INET`, así como os literais de `Int128`/`Uint128`/`Uuid` e os parámetros non substituídos que o compilador de TiPB non pode xerar.

## Semántica

- Lóxica de tres valores: `AND` e `OR` admiten avaliación por curto-circuito; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` e `NULLIF` seguen a semántica de PostgreSQL.
- O desbordamento devolve `22003`; a división por cero devolve `22012`.
- A filtraxe por lotes só conserva as filas cuxo resultado sexa `TRUE`; o vector de selección existente aplícase mediante unha operación AND bit a bit.
