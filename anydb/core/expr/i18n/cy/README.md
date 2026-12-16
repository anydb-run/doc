# anydb_expr

Menyn gwerthuso mynegiadau sgalar cyfrifo pur anydb.

Cynhyrsir mynegiadau'n ddarn syth o `ExprIr`; mae'r un IR yn gyrru'r ddau fodd: gwerthuso un rhes heb neilltuo gof a gwerthuso micro-grŵpiau colofnol ar sail `fearless_simd`. Mae'r ffwythiannau mewnol yn cwmpasu sgalarau cyffredin PostgreSQL 19, cyfanrifau estynedig a JSONB.

Nid oes ganddo ddibyniaeth ar ddehonglydd, catalog na pheiriant storio, a gall redeg all-lein heb gysylltiad â gronfa ddata.

## Defnydd

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Mynegiad cyson: 2 + 3, sy'n byw'n uniongyrchol yn y segment darllen-unig.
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

// Plygu cysonion yn cael ei gwblhau ar adeg cynhyrchu.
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

// Gwerthuso colofnol: mae'r un IR yn hidlo micro-grŵp ac yn diweddaru'r fector dethol.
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

Gweler `examples/expr.rs` am enghraifft gyflawn.

## Nodwedd

Yn ddiofyn, nid oes unrhyw nodweddion dialekt yn cael eu galluogi; dim ond y kernel sgalar anghysylltiedig â dialekt a semanteg PostgreSQL y caiff eu cydosod.

- `pg`: Semanteg PostgreSQL a phenderfyniad pushdown.
- `mariadb`: Cyfrifiadur MariaDB, `ENUM`/`SET`, `YEAR`, trosi testun fector, JSON, a'r modiwl `MATCH AGAINST`.
- `oracle`: Ffwythiannau arbennig Oracle, gan gynnwys `NVL`, `DECODE`, `TO_CHAR`, a changenau dyddiad a mynegiadau rheolaidd.

Mae pob crae i fyny i'r cychwyn yn galluoni dim ond y dialëbau y mae'n eu gwerthusyo iawn; felly nid yw adeiladau Valkey a phlân reoli yn cyfansoddi mynegiadau dialëg SQL.

## Rhyngwynebau

- `ExprIr`, `ExprId`, `ExprNode`: coeden fynegiad fflat lle storir nodau a dadleuon mewn dwy ddarn ar wahân, gan gefnogi cysonion `'static const` a phlygu ar adeg cyfansoddi.
- `EvalCtx`, `eval_row`: gwerthusiad un rhes a weithredir yn ailadroddus ar ffrâm stac sefydlog; nid yw gweithrediadau rhifol a chymhariaethau yn gwneud unrhyw neilltuadau.
- `eval_batch`, `eval_batch_project`: gwerthusiad micro-grwp colofnol; mae hidlo a phròffwyddiadau rhifol `int4` yn defnyddio SIMD, yn diweddaru `SelVec`, ac yn cynhyrchu canlyniadau sy'n gyson â gwerthusiad un rhes.
- `can_cast`, `type_class`: matrics castio ar adeg cyfansoddi sy'n gwahaniaethu rhwng castio ymddengys, neilltuol a chlywir.
- `FuncId`, `FUNC_BY_NAME`: cofrestr swyddogaethau mewnol sy'n defnyddio hacio berffaith `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: pennu semeganteg gwthio i lawr TiKV, wedi'i amlenwi dros is-fynegiadau cyffredin yn `ExprIr` â chymhlethdod `O(V + E)`.
- `SchemaHint`, `ColumnHint`: math sefydlog, manwlter `numeric`, a chasglu testun ar gyfer colofnau a pharamedrau.

## Swyddogaethau mewnol

- Stringiau: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; mae chwiliad is-darlleniad yn cael ei gefnogi gan `memchr::memmem`.
- Mynegeion rheolaidd: dim ond gweithredyddion regex a ddiffinnir gan ddefnyddiwr a swyddogaethau `regexp_*` sy'n defnyddio `regex` a `fancy-regex`.
- Amser ac UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, yn ogystal â `uuidv4` a `uuidv7`.
- JSONB: swyddogaethau sy'n cyfateb i `->`, `->>`, `#>`, `#>>`, `@>`, a `?`, wedi'u cefnogi gan `sonic-rs`.
- Mathemateg a hacio: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, a mwy.
- Vectorau: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mae'r micro-gallan yn gyson â `VectorFloat32` TiKV.
- Mae gwiriadau gorlif a rhannu â sero ar gyfer cyfanrifau estynedig (`i8` hyd at `u128`) yn cael eu dirprwyo i `anydb_int`.

## Gwthio i lawr TiKV

- `ExactPushable`: gweithredyddion y mae eu semeganteg yn gyfwerth yn llwyr â TiKV, gan gynnwys rhesymeg tri gwerth, `IS NULL`, cymhariaethau cyfanrif a binariau hyd sefydlog, `vec_l2_norm`, a `vec_dims`.
- `GuardPushable`: dim ond ar ôl i'r haen weithrediad brofi'r amodau gofynnol y gellir ei wthio. Mae gweithredyddion pwynt ffloat yn gofyn bod y gweithredion a'r canlyniadau yn feidraidd; mae rhannu cyfanrifol yn gofyn am ddyfrynwr nad yw'n sero a chyfran nad yw'n gorlifio; mae gweithredyddion pellter fectorol yn gofyn na fydd cronni `f32` yn gorlifio; mae pellter cosin yn gofyn hefyd am fectorau nad ydynt yn sero; mae `numeric` yn gofyn am gywirdeb nad yw'n fwy na 38 digid.
- `LocalOnly`: gweithredyddion na ellir eu cadw'n gyson â TiKV, megis trosi ffloat i gyfanrif, gwerthoedd `numeric` heb ffin neu fwy na 38 digid, regex `~`/`~*`, collasiynau nad ydynt yn C, `JSONB`, a `INET`, yn ogystal â llythreniadau `Int128`/`Uint128`/`Uuid` a pharamedrau heb eu disodli na all cyfansoddwr TiPB eu cynhyrchu.

## Ystyr

- Loegig tri-gwerth: mae `AND` a `OR` yn byrru-cylch; mae `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, a `NULLIF` yn dilyn ystyr PostgreSQL.
- Mae gorlif yn dychwelyd `22003`; mae rhannu â sero yn dychwelyd `22012`.
- Mae hidlo parg yn cadw dim ond y rhesi y mae eu canlyniad yn `TRUE`; mae fector dethol presennol yn cael ei groesdori'n feidraidd.
