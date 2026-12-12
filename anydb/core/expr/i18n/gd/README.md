# anydb_expr

Inntinn theinneachail airson abairtean scalarach lom ann an anydb.

Thèid abairtean a choimpiutaireachadh gu sleamhainn chòmhnard `ExprIr`; bidh an aon IR a' stiùireadh an dà chuid luachadh aon-loidhne gun alocaid agus luachadh mìcrobhataichean colbhach stèidhichte air `fearless_simd`. Tha na gnìomhan togte a' còmhdach nan gnìomhan scalarach cumanta, nan slàn-àireamhan leudaichte agus JSONB ann an PostgreSQL 19.

Gun eisimeileachd air an neach-deasachaidh, an clàr no an einnsean stòraidh, faodar a ruith far-loidhne gun cheangal ri bunachd-dàta.

## Cleachdadh

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Abairt chunbhalach: 2 + 3, air a stòradh gu dìreach ann an seata leughaidh-monaidh.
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

// Thèid cnapadh chunbhalan a chrìochnachadh aig àm coimpiutaireachaidh.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Luachadh aon-loidhne: thèid luachan nan colbhan a thoirt seachad leis an t-suidheachadh luachaidh.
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

// Luachadh colbhach: bidh an aon IR a' sgoltadh mìcrobhataichean agus a' ùrachadh vectar taghaidh.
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

Gun fheartan àrainneachd sam bith air an comasachadh mar bhunaiteach; chan eilear ach a' coimpiutaireachadh an inntinn scalarach neo-eisimeileach àrainneachd agus seantans PostgreSQL.

- `pg`: Seantans PostgreSQL agus dearbhadh giùlain sìos.
- `mariadb`: Arasmetik MariaDB, `ENUM`/`SET`, `YEAR`, tionndaidhean teacsa vectarach, JSON agus modul `MATCH AGAINST`.
- `oracle`: Gnìomhan sònraichte Oracle, a' gabhail a-steach `NVL`, `DECODE`, `TO_CHAR`, ceann-latha agus roinnean rèular.

Chan eil ach an àrainneachd a bhios gach crate àrd-ìre a' cleachdadh dha-rìribh air a comasachadh; mar sin, cha tèid abairtean àrainneachd SQL a choimpiutaireachadh ann am Valkey no ann am togail a' chrios-smachd.

## Eadar-aghaidhean

- `ExprIr`, `ExprId`, `ExprNode`: Crann abairteach còmhnard, le nódan agus paramadairean air an stòradh ann an dà shleamhainn; tha e a' toirt taic do chunbhalan `'static const` agus cnapadh aig àm coimpiutaireachaidh.
- `EvalCtx`, `eval_row`: Luachadh aon-loidhne, a' cleachdadh frèam-stack seasmhach airson giùlan ath-aithriseach; chan eilear a' glacadh ach airson arasmetik agus coimeasan.
- `eval_batch`, `eval_batch_project`: Luachadh mìcrobhataichean colbhach; bidh sgoltadh agus dealbh-atharrachadh arasmetik `int4` a' cleachdadh SIMD, ag ùrachadh `SelVec`, agus a' toirt seachad an aon thoradh ri luachadh aon-loidhne.
- `can_cast`, `type_class`: Matraix tionndaidh aig àm coimpiutaireachaidh, a' dèanamh eadar-dhealachadh eadar tionndaidhean neo-fhollaiseach, assignach agus follaiseach.
- `FuncId`, `FUNC_BY_NAME`: Clàr clàraidh gnìomhan togte le hash foirfe `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Dearbhadh seantans giùlain sìos TiKV, a' cleachdadh memoization airson fo-abairtean coitcheann `ExprIr`; iom-fhillteachd `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Seòrsaichean stèidhichte colbhan agus paramadairean, mionaideachd `numeric` agus riaghailtean òrdachaidh teacsa.

## Gnìomhan togte

- Teacsa: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; tha lorg fo-shreathan stèidhichte air `memchr::memmem`.
- Rèular: Chan eil ach gnìomhan cleachdaiche rèular agus `regexp_*` a' cleachdadh `regex` agus `fancy-regex`.
- Ùine agus UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, agus `uuidv4`, `uuidv7`.
- JSONB: Gnìomhan co-fhreagarrach do `->`, `->>`, `#>`, `#>>`, `@>`, `?`, stèidhichte air `sonic-rs`.
- Matamataig agus hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` agus eile.
- Vec-taran: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; tha na mìcro-chriathran co-ionann ri `VectorFloat32` TiKV.
- Thèid sgrùdaidhean thar-riochdachaidh agus roinn le neoni airson nan slàn-àireamhan leudaichte `i8` gu `u128` a chur gu `anydb_int`.

## Giùlain sìos TiKV

- `ExactPushable`: Gnìomhan aig a bheil seantans co-ionann gu tur, a' gabhail a-steach loidsig trì-luach, `IS NULL`, coimeasan slàn-àireamhach agus binnearach le fad seasmhach, `vec_l2_norm` agus `vec_dims`.
- `GuardPushable`: Feumar dearbhadh bho chòmhdhail an eadar-aghaidh mus gabh an giùlan sìos. Airson gnìomhan deich-àiteach, feumaidh na h-obraichean agus an toradh a bhith crìochnaichte; airson roinn slàn-àireamhach, feumaidh an roinnteoir nach bi neoni agus nach bi an cuis thar-riochdachaidh; airson astaran vectarach, feumaidh nach bi suimachadh `f32` thar-riochdachaidh; airson astar cosain, feumaidh an vectar nach bi neoni; airson `numeric`, feumaidh am mionaideachd nach tig thairis air 38.
- `LocalOnly`: Gnìomhan nach gabh a chumail co-ionann ri TiKV, leithid tionndaidhean deich-àiteach gu slàn-àireamhan, `numeric` gun chrìoch no le còrr is 38 bit, `~`/`~*` rèular, riaghailtean òrdachaidh nach eil C, `JSONB` agus `INET`, agus luachan bunaiteach `Int128`/`Uint128`/`Uuid` no paramadairean nach deach atharrachadh nach urrainn do choimpiutair TiPB a chur an gnìomh.

## Seantans

- Loidsig trì-luach: `AND` agus `OR` a' gearradh às; tha `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` agus PostgreSQL co-ionann.
- Ma thachras thar-riochdachadh, thèid `22003` a thilleadh; ma thachras roinn le neoni, thèid `22012` a thilleadh.
- Ann an sgoltadh bhataichean, cha tèid ach loidhnichean le toradh `TRUE` a chumail; ma tha vectar taghaidh ann mar-thà, thèid eadar-ghearradh bit a dhèanamh air.
