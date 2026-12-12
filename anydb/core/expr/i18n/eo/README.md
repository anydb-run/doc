# anydb_expr

La kerno de pure komputaj skalaraj esprimoj de anydb.

Esprimoj estas kompilitaj en platajn tranĉaĵojn `ExprIr`; la sama IR samtempe regas senalokacian unureĝan taksadon kaj kolumnan mikropaketan taksadon bazitan sur `fearless_simd`. La enkonstruitaj funkcioj kovras la kutimajn skalarajn funkciojn de PostgreSQL 19, plivastigitajn entjerojn kaj JSONB.

Ĝi ne dependas de analizilo, katalogo aŭ stokmaŝino kaj povas funkcii senrete, sen konekto al datumbazo.

## Uzo

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstanta esprimo: 2 + 3, rekte konservita en legebla sekcio.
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

// Konstanta flekseado estas finita dum kompilado.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Unureĝa taksado: la kolumnaj valoroj estas provizitaj de la taksokonteksto.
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

// Kolumna taksado: la sama IR filtras mikropaketojn kaj ĝisdatigas la elektovektoron.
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

Kompleta ekzemplo troviĝas en `examples/expr.rs`.

## Ecoj

Defaŭlte neniu dialekta eco estas aktivigita; oni kompilas nur la dialekto-sendependan skalaran kernon kaj la semantikojn de PostgreSQL.

- `pg`: semantiko de PostgreSQL kaj decido pri subpuŝado.
- `mariadb`: aritmetiko de MariaDB, `ENUM`/`SET`, `YEAR`, vektora teksta konvertado, JSON kaj la modulo `MATCH AGAINST`.
- `oracle`: Oracle-specifaj funkcioj, inkluzive de `NVL`, `DECODE`, `TO_CHAR`, datumaj kaj regulaj-eksprimaj branĉoj.

Ĉiu supra crate aktivigas nur la dialekton, kiun ĝi efektive taksas; tial Valkey kaj la kontrolplana konstruaĵoj ne kompilas SQL-dialektajn esprimojn.

## Interfacoj

- `ExprIr`, `ExprId`, `ExprNode`: plata esprima arbo, kie nodoj kaj parametroj estas konservitaj en du apartaj tranĉaĵoj; subtenas `'static const`-konstantojn kaj flekseadon dum kompilado.
- `EvalCtx`, `eval_row`: unureĝa taksado per itera plenumado en fiksa stakramo; aritmetiko kaj komparoj ne faras alokadojn.
- `eval_batch`, `eval_batch_project`: kolumna mikropaketa taksado; filtrado kaj `int4`-aritmetika projekciado uzas SIMD, ĝisdatigas `SelVec`, kaj la rezulto kongruas kun unureĝa taksado.
- `can_cast`, `type_class`: kompiltempa konvertmatrico, kiu distingas implicitan, asignan kaj eksplikitan konvertadon.
- `FuncId`, `FUNC_BY_NAME`: registro de enkonstruitaj funkcioj kun perfekta hasado per `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: decido pri subpuŝada semantiko de TiKV, kiu memorigas komunajn subesprimojn de `ExprIr`; komplekseco `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statikaj tipoj de kolumnoj kaj parametroj, precizeco de `numeric` kaj teksta ordigregulo.

## Enkonstruitaj funkcioj

- Ĉenoj: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; subĉena serĉado baziĝas sur `memchr::memmem`.
- Regulaj esprimoj: nur la uzantaj regulaj operatoroj kaj funkcioj `regexp_*` uzas `regex` kaj `fancy-regex`.
- Tempo kaj UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, kaj `uuidv4`, `uuidv7`.
- JSONB: funkcioj respondaj al `->`, `->>`, `#>`, `#>>`, `@>`, `?`, bazitaj sur `sonic-rs`.
- Matematiko kaj hasado: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` kaj aliaj.
- Vektoroj: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; la mikrokernoj kongruas kun `VectorFloat32` de TiKV.
- Kontroloj de superfluo kaj divido per nulo por la plivastigitaj entjeroj `i8` ĝis `u128` estas transdonitaj al `anydb_int`.

## Subpuŝado al TiKV

- `ExactPushable`: operatoroj kun tute ekvivalenta semantiko: tri-valora logiko, `IS NULL`, komparoj de entjeroj kaj fiksa-longaj binaroj, `vec_l2_norm` kaj `vec_dims`.
- `GuardPushable`: povas esti subpuŝata nur post kiam la plenumtavolo pruvas la kondiĉojn. Flosnumera operatoro: operandoj kaj rezulto devas esti finiaj; entjera divido: dividanto nenula kaj kvociento ne superfluas; vektora distanco: sumado de `f32` ne superfluas; kosina distanco: vektoroj nenulaj; `numeric`: precizeco ne superas 38.
- `LocalOnly`: operatoroj, kiuj ne povas resti kongruaj kun TiKV, inkluzive de flosnumera al entjera konvertado, senlimaj aŭ super 38-bitaj `numeric`, regulaj esprimoj `~`/`~*`, ne-C-ordigreguloj, `JSONB` kaj `INET`, kiel ankaŭ `Int128`/`Uint128`/`Uuid`-literaloj kaj neanstataŭigitaj parametroj, kiujn la TiPB-kompililo ne povas efektivigi.

## Semantiko

- Tri-valora logiko: `AND` kaj `OR` havas mallongan veturadon; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` kongruas kun PostgreSQL.
- Superfluo revenas `22003`; divido per nulo revenas `22012`.
- Paketa filtrado konservas nur vicojn kun rezulto `TRUE`; ekzistanta elektovektoro estas bitpoze intersekciata.
