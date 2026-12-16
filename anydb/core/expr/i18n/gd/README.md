# anydb_expr

Crìoch eaprais scalarach pùir-chàlaidh anydb.

Tha eapraisean air an co-mpileadh gu sliseag rèidh de `ExprIr`; tha an aon IR a' stiùireadh an dà chuid measadh aon-ridire gun alocaidh agus measadh mìc-bhataichean colbhach stèidhichte air `fearless_simd`. Tha gnìomhan togte a' còmhdach scalaran cumanta PostgreSQL 19, shlànu-àireamhan leudaichte, agus JSONB.

Chan eil e an urra ri pasair, clàr-stòir, no einnsean-stòraidh, agus faodar a ruith far-loidhne gun cheangal stòr-dàta.

## Cleachdadh

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Eaprais chunbhalach: 2 + 3, a' fuireach dìreach anns an t-segment dìon-sgrìobhaidh.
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

// Tha foldadh cunbhalach air a chrìochnachadh aig àm co-mpileadh.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Measadh aon-ridire: tha luachan nan colbh air an cur ris le cunntas an mheasaidh.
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

// Measadh colbhach: tha an aon IR a' sgrùdadh mìc-bhatach agus ag ùrachadh an t-seileactair taghaidh.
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

Faic `examples/expr.rs` airson eisimpleir iomlan.

## Feartan

Mar bhun-roghainn, chan eil feartan deàlaidh sam bith air an comasachadh; chan eil ach an crìoch scalarach neo-sònraichte do dheàlaidh agus seantans PostgreSQL air an co-mpileadh.

- `pg`: Seantans PostgreSQL agus dearbhadh putadh-sìos.
- `mariadb`: Àireamhachadh MariaDB, `ENUM`/`SET`, `YEAR`, tionndadh teacsa vectarach, JSON, agus modail `MATCH AGAINST`.
- `oracle`: Gnìomhan sònraichte Oracle, a' gabhail a-steach `NVL`, `DECODE`, `TO_CHAR`, agus roinnean ceann-latha is abairt-riaghailteach.

Tha gach crate suas-rathaid a' comasachadh dìreach nan diaileactan a mheasas e dha-rìribh; mar sin, chan eil togalaichean Valkey agus an t-sreath rianachd a' togail abairtean diaileact SQL.

## Eadar-aghaidhean

- `ExprIr`, `ExprId`, `ExprNode`: crann abairteach rèidh far a bheil na nòdan agus na h-argamaidean air an stòradh ann an dà shliogan fa leth, a' toirt taic do chunbhalachdan `'static const` agus do phasgadh aig àm togail.
- `EvalCtx`, `eval_row`: measadh aon-ridse a thèid a chur an gnìomh gu h-ath-aithriseach air frèam-stack seasmhach; chan eil àireamhachadh no coimeasan a' dèanamh samhasan sam bith.
- `eval_batch`, `eval_batch_project`: measadh mìor-bhatach colbhach; bidh sgagadh agus riochdachaidhean àireamhachaidh `int4` a' cleachdadh SIMD, a' ùrachadh `SelVec`, agus a' toirt a-mach toraidhean co-chòrdail ri measadh aon-ridse.
- `can_cast`, `type_class`: maitris castaidh aig àm togail a tha a' dèanamh eadar-dhealachadh eadar castan neo-iomlan, assignachaidh, agus soilleir.
- `FuncId`, `FUNC_BY_NAME`: clàr gnìomhan togte a chleachdas haisig foirfe `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: dearbhadh seantans pushdown TiKV, air a chomharrachadh a-rithist thar fo-abairtean cumanta ann an `ExprIr` le iom-fhillteachd `O(V + E)`.
- `SchemaHint`, `ColumnHint`: seòrsa stèidhichte, mionaideachd `numeric`, agus co-shìnteachadh teacsa airson colbhan agus paramadairean.

## Gnìomhan togte

- Teacsaichean: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; tha lorg fo-theacsa air a chumail suas le `memchr::memmem`.
- Abairtean rèiteachail: chan eil ach gnìomhan regex a mhìnich an neach-cleachdaidh agus gnìomhan `regexp_*` a' cleachdadh `regex` agus `fancy-regex`.
- Ùine agus UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, a bharrachd air `uuidv4` agus `uuidv7`.
- JSONB: gnìomhan a fhreagras ri `->`, `->>`, `#>`, `#>>`, `@>`, agus `?`, air an cumail suas le `sonic-rs`.
- Matamataig agus haisig: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, agus barrachd.
- Vectoran: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; tha am micro-kernel co-chòrdail ri `VectorFloat32` TiKV.
- Tha sgrùdaidhean thar-shìnte agus roinn le neoni do shlànu-àireamhan leudaichte (`i8` gu `u128`) air an cur gu `anydb_int`.

## Pushdown TiKV

- `ExactPushable`: gnìomhaichean aig a bheil seantans co-ionann gu tur ri TiKV, a' gabhail a-steach loidsig trì-fhìrinn, `IS NULL`, coimeasan slànu-àireamhach agus binnearach le fad seasmhach, `vec_l2_norm`, agus `vec_dims`.
- `GuardPushable`: faodar a phutach dìreach às dèidh don t-seòrsa gnìomhachaidh dearbhadh gun deach na cumhaichean riatanach a choileanadh. Feumaidh gnìomhaichean àireamhach le deàrrsadh-soghorach gun robh na h-obraichean agus na toraidhean crìochnaichte; feumaidh roinnidh slàn-àireamh gun robh an roinniche neo-neoni agus gun robh a' cho-mheas gun rois; feumaidh gnìomhaichean astair bheactaireach gun tèid cruinneachadh `f32` gun rois; feumaidh astar cosain cuideachd gun robh na vectaran neo-neoni; feumaidh `numeric` mionaideachd nach tig thairbhe 38 digit.
- `LocalOnly`: gnìomhaichean nach gabh a chumail co-sheirmichte le TiKV, leithid tionndadh àireamh le deàrrsadh-soghorach gu slàn-àireamh, luachan `numeric` gun chrìoch no le còrr is 38 digit, `~`/`~*` regex, co-churaidhean nach eil a' leantainn C, `JSONB` agus `INET`, a bharrachd air litearailean `Int128`/`Uint128`/`Uuid` agus paramadairean nach deach an cur an àite nach urrainn do choimpiutair TiPB a chur a-mach.

## Semantachd

- Logach trì-luach: bidh `AND` agus `OR` a' gearradh goirid; bidh `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` agus `NULLIF` a' leantainn semantachd PostgreSQL.
- Thilleann rois `22003`; thilleann roinneadh le neoni `22012`.
- Bidh glacadh-bhatach a' cumail nam sreathan aig a bheil an toradh `TRUE` a-mhàin; thèid sreath taghaidh a bha ann roimhe a dhèanamh eadar-ghearraidh air aon bhitt.
