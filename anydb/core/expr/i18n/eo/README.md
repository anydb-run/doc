# anydb_expr

La skalar-ekspresia kernelo de pura komputado de anydb.

Eksprezoj estas kompilitaj en plata tranĉaĵon de `ExprIr`; la sama interlingvaĵo regas kaj la nul-alokacian unu-vican taksaĵon kaj la bazitan sur `fearless_simd` kolumnan mikrobataĵan taksaĵon. Enkonstruitaj funkcioj kovras oftajn skalarojn de PostgreSQL 19, etenditajn entjerojn kaj JSONB.

Ĝi ne dependas de analizilo, katalogo aŭ stokmaŝino, kaj povas funkcii senrete sen datumbaza konekto.

## Uzo

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstanta eksprezo: 2 + 3, rekte loĝanta en la nur-lega segmento.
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

// Konstanta faldo estas finita dum kompiltempo.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Unu-vica taksaĵo: la kolumnaj valoroj liveras la taksaĵkunteksto.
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

// Kolumna taksaĵo: la sama interlingvaĵo filtras mikrobataĵon kaj ĝisdatigas la elektektoron.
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

Vidu `examples/expr.rs` por kompleta ekzemplo.

## Trajtoj

Defaŭlte neniu dialekta trajto estas aktivigita; nur la dialekte neŭtrala skalar-kerno kaj la semantiko de PostgreSQL estas kompilitaj.

- `pg`: Semantiko de PostgreSQL kaj determino de puŝado malsupren.
- `mariadb`: Aritmetiko de MariaDB, `ENUM`/`SET`, `YEAR`, vektora teksta konvertado, JSON kaj la modulo `MATCH AGAINST`.
- `oracle`: Oracle-specifaj funkcioj, inkluzive de `NVL`, `DECODE`, `TO_CHAR`, datumaj kaj regul-eksprezaj branĉoj.

Ĉiu supra krateo ebligas nur la dialektojn, kiujn ĝi efektive taksas; Valkey-konstruoj kaj sturtavolaj konstruoj do ne kompilas esprimojn de SQL-dialektoj.

## Interfacoj

- `ExprIr`, `ExprId`, `ExprNode`: plata esprmarbo, en kiu nodoj kaj argumentoj estas konservitaj en du apartaj tranĉaĵoj, subtenante `'static const`-konstantojn kaj kompiltempan faldadon.
- `EvalCtx`, `eval_row`: unuranga taksado plenumata iteracie sur fiksa staka kadro; aritmetiko kaj komparoj ne faras alokadojn.
- `eval_batch`, `eval_batch_project`: kolumna mikro-lota taksado; filtrado kaj `int4`-aritmetikaj projekcioj uzas SIMD, ĝisdatigas la `SelVec` kaj produktas rezultojn kongruajn kun unuranga taksado.
- `can_cast`, `type_class`: kompiltempa transformmatrico, kiu distingas implicitajn, asignajn kaj eksplicitajn transformojn.
- `FuncId`, `FUNC_BY_NAME`: enkonstruita funkciregistro uzanta perfektan hashadon de `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: determinado de la semantiko de puŝsubigo al TiKV, memorigita laŭ komunaj subesprimoj en `ExprIr` kun komplekseco `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statika tipo, `numeric`-precizeco kaj teksta ordigo por kolumnoj kaj parametroj.

## Enkonstruitaj funkcioj

- Ŝnuroj: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; serĉado de subŝnuroj estas subtenata de `memchr::memmem`.
- Regulaj esprimoj: nur uzant-difinitaj regul-operatoroj kaj funkcioj `regexp_*` uzas `regex` kaj `fancy-regex`.
- Tempo kaj UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, kaj ankaŭ `uuidv4` kaj `uuidv7`.
- JSONB: funkcioj respondaj al `->`, `->>`, `#>`, `#>>`, `@>` kaj `?`, subtenataj de `sonic-rs`.
- Matematiko kaj hashado: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, kaj pli.
- Vektoroj: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; la mikro-kerno kongruas kun `VectorFloat32` de TiKV.
- Kontroloj de superfluo kaj divido per nulo por etenditaj entjeroj (`i8` ĝis `u128`) estas delegitaj al `anydb_int`.

## Puŝsubigo al TiKV

- `ExactPushable`: operatoroj, kies semantiko estas tute ekvivalenta al tiu de TiKV, inkluzive de tri-valora logiko, `IS NULL`, komparoj de entjeroj kaj fikslongaj binaroj, `vec_l2_norm` kaj `vec_dims`.
- `GuardPushable`: puŝebla nur post kiam la plenuma tavolo pruvas la bezonatajn kondiĉojn. Flosnumeraj operatoroj postulas, ke la operandoj kaj rezultoj estu finiaj; entjera divido postulas nenulan dividanton kaj kvocienton, kiu ne superfluas; vektor-distancaj operatoroj postulas, ke la `f32`-akumulado ne superfluu; kosinusa distanco krome postulas nenulajn vektorojn; `numeric` postulas precizecon ne superantan 38 ciferojn.
- `LocalOnly`: operatoroj, kiuj ne povas resti kongruaj kun TiKV, tiaj kiel konvertado de flosnumeroj al entjeroj, senlimaj aŭ >38-ciferaj `numeric`-valoroj, regulaj esprimoj `~`/`~*`, ne-C-kolaciadoj, `JSONB` kaj `INET`, same kiel `Int128`/`Uint128`/`Uuid`-literaloj kaj neanstataŭigitaj parametroj, kiujn la TiPB-kompililo ne povas eldoni.

## Semantiko

- Tri-valora logiko: `AND` kaj `OR` mallongcirkvitas; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` kaj `NULLIF` sekvas la semantikon de PostgreSQL.
- Superfluo redonas `22003`; divido per nulo redonas `22012`.
- Grupo-filtrado konservas nur la vicojn, kies rezulto estas `TRUE`; ekzistanta elekta vektoro estas intersekcita bite.
