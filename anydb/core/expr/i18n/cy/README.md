# anydb_expr

Menyn gwerthuso mynegiadau sgalar cyfrifo pur anydb.

Mae dulliau yn cael eu cyfiechu i sleis ffug o `ExprIr`; mae'r un cynrychioliad canolig yn gyrru gwerthusiad un rhes heb adynnu a gwerthusiad micro-lot colofnol ar sail `fearless_simd`. Mae swyddogaethau mewnol yn gorchwyo sgalaraidd PostgreSQL 19 cyffredin, cyfanrifau eestynedig a JSONB.

Nid yw'n dibynnu ar dadansoddydd, catlog neu innyn stôr, ac mae'n gallu gweithredu all-lein heb gysylltiad â thudfa ddata.

## Defnydd

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Dull sefydlog: 2 + 3, yn gorwedd yn uniongyrchol mewn segment dim ond darllen.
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

// Cyfalu cysonion yn cael ei wneud ar amser cyfieu.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Gwerthuso un rhes: gwerthoedd colofnau'n cael eu darparu gan gyd-destun gwerthuso.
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

// Gwerthusiad colofnol: mae'r un cynrychioliad canolig yn hidlo micro-lotiau ac yn diweddynu'r fector dewis.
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

Gweler `examples/expr.rs` ar gyfer enghraifft lawn.

## Nodwedd

Nid yw nodweddion diafeg yn cael eu galluogi yn y ddiofyn; dim ond kernelau sgalaraidd sydd heb gysylltiad â diafeg a semegoleg PostgreSQL sy'n cael eu cyfieu.

- `pg`: Semegoleg PostgreSQL a phenderfynu gwthio i lawr.
- `mariadb`: Rhifedd MariaDB, `ENUM`/`SET`, `YEAR`, trawsnewidiadau testun fector, JSON a modwl `MATCH AGAINST`.
- `oracle`: Swyddogaethau arbenigol Oracle, gan gynnwys `NVL`, `DECODE`, `TO_CHAR`, ganghennau dyddiad a mynegiadau rheolaidd.

Mae pob crate ffiniau yn dim ond yn galluogu'r diafeg y mae'n gwerthusod yn ymarfer; felly nid yw adeiliadau Valkey a'r blân rheoli yn cyfieu dulliau diafeg SQL.

## Rhyngwynebau

- `ExprIr`, `ExprId`, `ExprNode`: coes ddull ffig, lle mae nodau a pharamedrau wedi'u cadw mewn dau sleis annibynnol, sy'n cefnogi cysonion `'static const` a chyfalu ar amser cyfieu.
- `EvalCtx`, `eval_row`: gwerthusiad un rhes sy'n iteru ar ffram staen sydd wedi'i gadw; nid yw rhifedd a chymhariadau yn adynu cysgod.
- `eval_batch`, `eval_batch_project`: gwerthusiad micro-lot colofnol; mae hidlo a phroesiad rhifedd `int4` yn defnyddio SIMD, yn diweddynu `SelVec`, ac yn cynhyrchu canlyniadau cyson â gwerthusiad un rhes.
- `can_cast`, `type_class`: matrics trawsnewid ar amser cyfieu ar gyfer gwahaniaethu trawsnewidiadau anhyleuol, trawsnewidiadau gynnal a thrawsnewidiadau espis.
- `FuncId`, `FUNC_BY_NAME`: cofrestr swyddogaethau mewnol sy'n defnyddio heisi perffaith `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: penderfynydd semegoleg gwthio i lawr TiKV, gyda chofio ar gyfer oeddluniau cyffredin mewn `ExprIr`, cymhlethdod `O(V + E)`.
- `SchemaHint`, `ColumnHint`: math statig colofnau a pharamedrau, manldra `numeric` a rheolau trefnu testun.

## Swyddogaethau mewnol

- Llythrennau: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; mae chwilio am is-llythrennau yn cael eu cynnal gan `memchr::memmem`.
- Mynegiadau rheolaidd: dim ond gweithredwyr regex a swyddogaethau `regexp_*` a ddiffinnir gan ddefnyddwyr sy'n defnyddio `regex` a `fancy-regex`.
- Amser a UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, yn ogystal â `uuidv4` a `uuidv7`.
- JSONB: swyddogaethau sy'n cyfateb i `->`, `->>`, `#>`, `#>>`, `@>` a `?`, wedi'u cynnal gan `sonic-rs`.
- Mathemateg a hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ac eraill.
- Fectorau: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mae'r micro-kernel yn gyson â `VectorFloat32` TiKV.
- Gwiriadau gorgyfansoddi a rhannu sero ar gyfer cyfanrifau eestynedig (`i8` i `u128`) yn cael eu hanwyboddio i `anydb_int`.

## Gwthio i lawr TiKV

- `ExactPushable`: gweithredwyr sy'n gyfwerth yn gyfanllawn â ThviKV, gan gynnwys logic tri gwerth, `IS NULL`, cymhariadau cyfanrif a deunod binareg hyd sefydlog, `vec_l2_norm` a `vec_dims`.
- `GuardPushable`: dim ond ar ôl i haen weithredu brofi bod y rhagoferau angenrheidiol yn cael eu bodloni y gellir gwthio i lawr. Mae gweithredwyr pwynt glith yn gofyn bod y gweithrediannau a'r canlyniad yn barhaus; mae rhannu cyfanrif yn gofyn nad yw'r rhannydd yn sero ac nad yw'r cyfranyn yn gorgyfansoddi; mae gweithredwyr pellter fector yn gofyn nad yw `f32` yn gorgyfansoddi; mae pellter cosin yn hefyd gofyn nad yw'r fector yn sero; mae `numeric` yn gofyn bod y manldra o dan 38 bit.
- `LocalOnly`: gweithredwyr nad yw'n gallu gadw cysondeb semegolegol â ThviKV, fel trawsnewid pwynt glith i gyfanrif, gwerthoedd `numeric` amgyrrug neu dros 38 bit, mynegiadau rheolaidd `~`/`~*`, rheolau trefnu eraill na C, `JSONB` a `INET`, yn ogystal â llythrennau `Int128`/`Uint128`/`Uuid` a pharamedrau am newid na gall y cyfiecsydd TiPB eu cynhyrchu.

## Ystyr

- Logic tri gwerth: mae `AND` a `OR` yn cefnogi gwerthusiad byr; mae `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` a `NULLIF` yn dilyn semegoleg PostgreSQL.
- Mae gorgyfansoddi yn dychwelydu `22003`; mae rhannu sero yn dychwelydu `22012`.
- Mae hidlo gronyn yn cadw dim ond y rhesoedd lle mae'r canlyniad yn `TRUE`; bydd y fector dewis sydd o'r blaen yn derbyn gweithred AND â bit.
