# anydb_expr

Núcleo de expresións escalares puramente computacionais de anydb.

As expresións compílanse nunha rebanada plana `ExprIr`; a mesma IR impulsa tanto a avaliación dunha soa liña sen asignacións coma a avaliación columnar en microlotes baseada en `fearless_simd`. As funcións integradas abrangen as escalares de uso habitual en PostgreSQL 19, os enteiros estendidos e o JSONB.

Non depende de ningún analizador, catálogo nin motor de almacenamento, polo que pode executarse en liña sen conexión á base de datos.

## Uso

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expresión constante: 2 + 3, residente directamente nun segmento de só lectura.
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

// A redución de constantes realízase en tempo de compilación.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Avaliación dunha soa liña: os valores das columnas son proporcionados polo contexto de avaliación.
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

// Avaliación columnar: a mesma IR filtra os microlotes e actualiza o vector de selección.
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

O exemplo completo está en `examples/expr.rs`.

## Funcionalidades

Por defecto non se activa ningunha funcionalidade dialectal; só se compilan o núcleo escalar independente do dialecto e a semántica de PostgreSQL.

- `pg`: semántica de PostgreSQL e determinación da descida.
- `mariadb`: aritmética de MariaDB, `ENUM`/`SET`, `YEAR`, conversións de texto vectorial, JSON e módulo `MATCH AGAINST`.
- `oracle`: funcións específicas de Oracle, incluídas `NVL`, `DECODE`, `TO_CHAR`, datas e desviacións de expresións regulares.

Cada crate de nivel superior activa só os dialectos que realmente avalía; por iso, as compilacións de Valkey e do plano de control non compilan expresións dialectais de SQL.

## Interfaces

- `ExprIr`, `ExprId`, `ExprNode`: árbore de expresións plana, con nós e parámetros almacenados en dúas rebanadas separadas; admite constantes `'static const` e redución en tempo de compilación.
- `EvalCtx`, `eval_row`: avaliación dunha soa liña, executada mediante iteración cun marco de pilha fixo; a aritmética e as comparacións non realizan asignacións.
- `eval_batch`, `eval_batch_project`: avaliación columnar en microlotes; o filtrado e a proxección aritmética con `int4` empregan SIMD, actualizan `SelVec` e producen resultados idénticos aos da avaliación dunha soa liña.
- `can_cast`, `type_class`: matriz de conversións en tempo de compilación, que distingue entre implícitas, de asignación e explícitas.
- `FuncId`, `FUNC_BY_NAME`: rexistro de funcións incorporadas con hash perfecto `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: determinación da semántica de empuxamento a TiKV, con memoización de subexpresións comúns en `ExprIr`, complexidade `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipo estático das columnas e parámetros, precisión de `numeric` e regras de ordenación de texto.

## Funcións incorporadas

- Cadras de caracteres: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; a busca de subcadenas baséase en `memchr::memmem`.
- Expresións regulares: só os operadores rex regulares de usuario e as funcións `regexp_*` utilizan `regex` e `fancy-regex`.
- Temporal e UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, así como `uuidv4`, `uuidv7`.
- JSONB: funcións correspondentes a `->`, `->>`, `#>`, `#>>`, `@>`, `?`, baseadas en `sonic-rs`.
- Matemáticas e hashes: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, entre outros.
- Vectores: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; coherentes co microkernel e con TiKV `VectorFloat32`.
- As comprobacións de desbordo e división por cero para os enteiros estendidos desde `i8` ata `u128` deleganse en `anydb_int`.

## Empuxamento a TiKV

- `ExactPushable`: operadores semanticamente equivalentes, como a lóxica de tres valores, `IS NULL`, comparacións de enteiros e binarios de lonxitude fixa, `vec_l2_norm` e `vec_dims`.
- `GuardPushable`: requírese que a capa de execución demostre condicións antes do empuxamento. Os operadores de coma flotante requiren que os operandos e o resultado sexan finitos; a división enteira requiren que o divisor non sexa cero e que o cociente non se desborde; as distancias vectoriais requiren que a acumulación en `f32` non se desborde; a distancia cosén require ademais vectores non nulos; `numeric` require que a precisión non exceda 38.
- `LocalOnly`: operadores que non poden manterse consistentes con TiKV, como a conversión de coma flotante a enteiro, `numeric` sen límite ou con máis de 38 díxitos, expresións regulares `~`/`~*`, regras de ordenación non C, `JSONB` e `INET`, así como literais `Int128`/`Uint128`/`Uuid` que o compilador de TiPB non pode xerar e parámetros non substituídos.

## Semántica

- Lóxica de tres valores: `AND` e `OR` con avaliación de curto circuíto; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` consistentes con PostgreSQL.
- O desbordo devolve `22003`; a división por cero devolve `22012`.
- O filtrado por lotes só retén as filas cuxo resultado é `TRUE`; os vectores de selección existentes tómanse en intersección bit a bit.
