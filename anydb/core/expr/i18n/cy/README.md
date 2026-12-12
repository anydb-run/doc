# anydb_expr

Cregyn gwerthusio mynegiadau sgalar pur gyfrifiadol anydb.

Cyfieithir mynegiadau i arae fflat `ExprIr`; mae'r un IR yn gyrru gwerthusiad un llinell heb neilltuo a gwerthusiad microddatgloi colofnol ar sail `fearless_simd` ar yr un pryd. Mae'r ffwythiannau mewnol yn cwmpasu sgalareddau cyffredin PostgreSQL 19, mathoedd cyfanrif estynedig a JSONB.

Heb ddibynnu ar ddehonglydd, catalog na pheiriant storio; gellir ei redeg yn ddi-gyswllt i gronfa ddata.

## Defnydd

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Mynegiad cyson: 2 + 3, wedi'i leoli yn uniongyrchol yn yr adran darllen-unig.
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

// Cylchrediad cysonion yn cael ei gwblhau ar y tro cyfieithu.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Gwerthusiad un llinell: darperir gwerthoedd y golofn gan y cyd-destun gwerthuso.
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

// Gwerthusiad colofnol: mae'r un IR yn hidlo microddatgloion ac yn diweddaru'r fector dethol.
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

Gweler `examples/expr.rs` am enghraifft lawn.

## Nodweddion

Heb eu galluogi'n ddiofyn, ni chaiff unrhyw nodweddion dialekt eu hariannu; dim ond y cregyn sgalar anghysylltiedig â dialekt a semantig PostgreSQL a gytieir.

- `pg`: semantig PostgreSQL a phenderfyniad gostwng.
- `mariadb`: cyfrifiadur MariaDB, `ENUM`/`SET`, `YEAR`, trosi fector i destun, JSON a'r modiwl `MATCH AGAINST`.
- `oracle`: ffwythiannau arbennig Oracle, gan gynnwys `NVL`, `DECODE`, `TO_CHAR`, dyddiadau a ffrwythau rheoleiddiol.

Dim ond y dialektau y maent eu gwerthuso'n wirioneddol y mae pob crate uwch yn eu galluogi; felly, ni chaiff mynegiadau dialekt SQL eu cyfieithu wrth adeiladu Valkey a'r haen reoli.

## Rhyngwynebau

- `ExprIr`, `ExprId`, `ExprNode`: coeden fflat o fynegiadau, gyda nodau a pharamedrau wedi'u storio ar wahân mewn dwy arae; yn cefnogi cysonion `'static const` a chylchrediad ar y tro cyfieithu.
- `EvalCtx`, `eval_row`: gwerthusiad un llinell, gan ddefnyddio ffrâm stac sefydlog i weithredu'n iteradwy; ni chaiff cyfrifiadur a chymhariaethau neilltuo.
- `eval_batch`, `eval_batch_project`: gwerthusiad microddatgloi colofnol; mae hidlo a projectio cyfrifiadur `int4` yn defnyddio SIMD, yn diweddaru `SelVec`, ac mae'r canlyniad yn gyson â gwerthusiad un llinell.
- `can_cast`, `type_class`: matrics trosglwyddo ar y tro cyfieithu, gan wahaniaethu rhwng ymddengys, neilltuad ac amlwg.
- `FuncId`, `FUNC_BY_NAME`: cofrestr ffwythiannau mewnol â phlyg perffaith `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: penderfyniad semantig gostwng TiKV, gan gofio is-fynegiadau cyffredin `ExprIr`; cymhlethdod `O(V + E)`.
- `SchemaHint`, `ColumnHint`: mathoedd statig, manwlinder `numeric` a rheolau trefnu testun ar gyfer colofnau a pharamedrau.

## Ffwythiannau mewnol

- Strings: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; mae chwiliad is-strings yn seiliedig ar `memchr::memmem`.
- Rheoleiddiol: dim ond gweithredyddion rheoleiddiol defnyddiwr a ffwythiannau `regexp_*` sy'n defnyddio `regex` a `fancy-regex`.
- Amser ac UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, yn ogystal â `uuidv4` a `uuidv7`.
- JSONB: ffwythiannau cyfatebol i `->`, `->>`, `#>`, `#>>`, `@>`, `?`, ar sail `sonic-rs`.
- Mathemateg a hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ac ati.
- Fector: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; yn gyson â `VectorFloat32` TiKV.
- Mae archwiliadau gorlif a rhannu â sero ar gyfer cyfanrifau estynedig `i8` i `u128` yn cael eu ymddiriedoli i `anydb_int`.

## Gostwng TiKV

- `ExactPushable`: gweithredyddion sy'n llwyr gyfwerth o ran semantig: rhesymeg tri-gwerth, `IS NULL`, cymhariaethau cyfanrif a binariwd hyd penodol, `vec_l2_norm` a `vec_dims`.
- `GuardPushable`: dim ond ar ôl i'r haen gweithredu brofi'r amodau y gellir gostwng. Mae gweithredyddion ffloat yn gofyn bod yr argywyddau a'r canlyniad yn feidraidd; mae rhannu cyfanrif yn gofyn bod y rhannydd yn wahanol i sero a bod y cwarth yn peidio â gorlif; mae pellteroedd fector yn gofyn nad yw crynhoi `f32` yn gorlif; mae pellter cosinus hefyd yn gofyn fector nad yw'n sero; mae `numeric` yn gofyn manwlinder nad yw'n fwy na 38.
- `LocalOnly`: gweithredyddion na ellir eu cadw'n gyson â TiKV, megis trosglwyddo ffloat i gyfanrif, `numeric` heb derfyn neu fwy na 38 digid, `~`/`~*` rheoleiddiol, rheolau trefnu nad ydynt yn C, `JSONB` ac `INET`; yn ogystal â llythreniadau `Int128`/`Uint128`/`Uuid` a pharamedrau heb eu disodli na all cyfieithydd TiPB eu gweithredu.

## Semantig

- Rhesymeg tri-gwerth: mae `AND` a `OR` yn byr-gylch; mae `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` a semantig PostgreSQL yn gyson.
- Mae gorlif yn dychwelyd `22003`; mae rhannu â sero yn dychwelyd `22012`.
- Mae hidlo mewn datgloion yn cadw dim ond y rhesi y mae eu canlyniad yn `TRUE`; mae fectorau dethol presennol yn cael eu croesi'n feidrol.
