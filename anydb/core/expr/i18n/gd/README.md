# anydb_expr

Crìoch eaprais scalarach pùir-chàlaidh anydb.

Tha na h-abairtean air an co-dhèanamh gu sliseag rèidh de `ExprIr`; tha an aon riochd eadar-mheadhanach a' stiùradh luachadh aon-loidhne gun alocaid is luachadh mìc-bhataichean colbhach stèidhichte air `fearless_simd`. Tha na gnìomhan togte a' còmhdach nan gnìomhan scalar àbhaisteach aig PostgreSQL 19, slàn-àireamhan leudaichte is JSONB.

Chan eil e an urra ris an neach-pàrsaidh, an clàr no an einnsean stòrais, agus faodar a ruith far-loidhne gun cheangal ri stòr-dàta.

## Cleachdadh

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Abairt chunbhalach: 2 + 3, a' fuireach gu dìreach ann an earrann dìon-ghleoc.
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

// Thèid fillidh chunbhalan a chrìochnachadh aig àm co-dhèanaimh.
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

// Luachadh colbhach: cleachdaidh an aon riochd eadar-mheadhanach gus mìc-bhataichean a sgaoileadh agus an vectar taghaidh ùrachadh.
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

Cha tèid feartan deàlaidh sam bith a chur an gnìomh mar bhuna-bheachd; cha dhèarbh e ach chridheachan scalar neo-eisimeileach bho dheàilidh is semas PostgreSQL.

- `pg`: semas PostgreSQL agus dearbhadh airson giùlan-sìos.
- `mariadb`: aritmeetig MariaDB, `ENUM`/`SET`, `YEAR`, tionndaidhean teacsa vectarach, JSON agus am modail `MATCH AGAINST`.
- `oracle`: gnìomhan sònraichte do Oracle, a' gabhail a-steach `NVL`, `DECODE`, `TO_CHAR`, ceann-latha is roinnean abairmean règulach.

Cha chuireas gach crate-uisge an gnìomh ach an dialectan a bhios e dha-rìribh a' luachadh; mar sin, cha chuir togail Valkey is a' phlèana-smachd abairtean dialecta SQL an gnìomh.

## Eadar-aghaidhean

- `ExprIr`, `ExprId`, `ExprNode`: craobh abairtean rèidh far a bheil na nòdan is na paramadairean air an stòradh ann an dà shliseag fa leth, a' toirt taic do chunbhalan `'static const` is fillidh aig àm co-dhèanaimh.
- `EvalCtx`, `eval_row`: luachadh aon-loidhne a ruith gu h-ìtearatach air frèam-staig seasmhach; chan eil gnìomhan aritmeetig no coimeas a' dèanamh alocaid.
- `eval_batch`, `eval_batch_project`: luachadh mìc-bhataichean colbhach; cleachdaidh sgaoileadh is riochdachadh aritmeetig `int4` SIMD, ùraichidh iad `SelVec`, is ginidh iad toraidhean co-ionann ris an fheadhainn aig luachadh aon-loidhne.
- `can_cast`, `type_class`: maitrìs tionndaidh aig àm co-dhèanaimh airson eadar-dhealachadh a dhèanamh eadar tionndaidhean falaichte, tionndaidhean cur-a-steach is tionndaidhean follaiseach.
- `FuncId`, `FUNC_BY_NAME`: clàr-lìn gnìomhan togte a chleachdas hashing foirfe `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: dearbhadairean airson seamas giùlan-sìos TiKV, a' dèanamh cuimhneachadh air fo-abairtean coitcheann ann an `ExprIr` le iom-fhillteachd `O(V + E)`.
- `SchemaHint`, `ColumnHint`: seòrsaichean seasmhach colbhan is paramadairean, mionaideachd `numeric` is riaghailtean òrdachaidh teacsa.

## Gnìomhan togte

- Sreangan: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; tha lorg fo-shreathan air a chumhachdachadh le `memchr::memmem`.
- Abairmean règulach: chan eilear a' cleachdadh `regex` is `fancy-regex` ach airson gnìomhaichean regex a mhìnich an neach-cleachdaidh is gnìomhan `regexp_*`.
- Ùine is UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, is `uuidv4` is `uuidv7`.
- JSONB: gnìomhan a tha freagarrach do `->`, `->>`, `#>`, `#>>`, `@>` is `?`, air an cumhachdachadh le `sonic-rs`.
- Matamataig is has: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` is eile.
- Vectairean: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; tha am mìc-einnsean co-ionann ri `VectorFloat32` aig TiKV.
- Thathar a' cur sgrùdaidhean thar-srutha is roinneachaidh le neoni airson slàn-àireamhan leudaichte (`i8` gu `u128`) gu `anydb_int`.

## Pushdown TiKV

- `ExactPushable`: gnìomhaichean aig a bheil seamas gu tur co-ionann ri TiKV, a' gabhail a-steach loidsig trì-luach, `IS NULL`, coimeasan slàn-àireamhan is binnearan le fad seasmhach, `vec_l2_norm` is `vec_dims`.
- `GuardPushable`: chan fhaodar a ghluasad sìos ach às dèidh don t-sreath-ruith dearbhadh gun tèid na cumhaichean riatanach a choileanadh. Feumaidh gnìomhaichean deich-àiteach gum bi na h-obrachairean is an toradh crìochnaichte; feumaidh roinneachd slàn-àireamhan nach eil an t-àireamh-roinn neoni is nach eil an cuis thar-sruthach; feumaidh gnìomhaichean astar vectar nach eil suimachadh `f32` thar-sruthach; feumaidh astar cosain cuideachd nach eil na vectaran neoni; feumaidh `numeric` nach eil a' mionaideachd nas àirde na 38 bit.
- `LocalOnly`: gnìomhaichean nach urrainn seamas a chumail còmhla ri TiKV, leithid tionndaidhean deich-àiteach gu slàn-àireamhan, luachan `numeric` gun chrìoch no nas motha na 38 bit, gnìomhaichean règulach `~`/`~*`, riaghailtean òrdachaidh nach eil C, `JSONB` is `INET`, is litearailean `Int128`/`Uint128`/`Uuid` nach urrainn do cho-dhèanair TiPB an gineadh is paramadairean nach deach an cur an àite.

## Semantachd

- Loidsig trì-luach: a' toirt taic do luachadh goirid `AND` is `OR`; tha `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` is `NULLIF` a' leantainn semas PostgreSQL.
- Ma thig thar-sruth, tillear `22003`; ma thig roinneachd le neoni, tillear `22012`.
- Cha chum sgaoileadh-bhataichean ach na loidhnichean far a bheil an toradh `TRUE`; thèid AND bit air bith a dhèanamh leis an vectar taghaidh a th' ann mar-thà.
