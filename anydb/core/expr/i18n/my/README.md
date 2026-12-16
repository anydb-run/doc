# anydb_expr

anydb ၏ သန့်စင်သော တွက်ချက်မှု စကေလာ အက်စ်ပရက်ရှင်း ကာနယ်။

အက်စ်ပရက်ရှင်းများကို `ExprIr` ၏ ပြားတည့်သော အစိတ်အပိုင်းတစ်ခုအဖြစ် ကိုဒ်ပြောင်းထားသည်။ ထို IR တစ်ခုတည်းက အလွဲမှားမည့် ရှေးခံတွင် မရှိသော တစ်ကြောင်းတည်း အကဲဖြတ်မှုနှင့် `fearless_simd` အခြေပြု ကော်လံအခြေပြု မိုက်ခရို-ဘက်ခ် အကဲဖြတ်မှု နှစ်မျိုးစလုံးကို လည်ပတ်စေသည်။ အတွင်းသွင်း ဖန်ရှင်များတွင် PostgreSQL 19 ၏ သာမန် စကေလာများ၊ တိုးချဲ့ထားသော ကိန်းပြည့်များနှင့် JSONB တို့ ပါဝင်သည်။

ပါဆာ၊ ကတ်တလော့ သို့မဟုတ် သိုလှောင်မှု အင်ဂျင်တို့အပေါ် မှီခိုမှုမရှိသဖြင့် ဒေတာဘေ့စ်ချိတ်ဆက်မှုမရှိဘဲ အော့ဖ်လိုင်း လည်ပတ်နိုင်သည်။

## အသုံးပြုပုံ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ကိန်းသေ အက်စ်ပရက်ရှင်း: 2 + 3၊ ဖတ်ရုံသာ အပိုင်းတွင် တိုက်ရိုက် သိမ်းဆည်းထားသည်။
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

// ကိန်းသေ ပေါင်းစည်းမှုကို ကိုဒ်ပြောင်းချိန်တွင်ပင် ပြီးစီးထားသည်။
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// တစ်ကြောင်းတည်း အကဲဖြတ်မှု: ကော်လံတန်ဖိုးများကို အကဲဖြတ်မှု အကြောင်းအရာက ပံ့ပိုးပေးသည်။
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

// ကော်လံအခြေပြု အကဲဖြတ်မှု: တူညီသော IR သည် မိုက်ခရို-ဘက်ခ်တစ်ခုကို စစ်ထုတ်ပြီး ရွေးချယ်မှု ဗက်တာကို အပ်ဒိတ်လုပ်သည်။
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

အပြည့်စုံဆုံး ဥပမာအတွက် `examples/expr.rs` ကို ကြည့်ပါ။

## အင်္ဂါရပ်များ

မူလသတ်မှတ်ချက်အရ ဘာသာစကားအထူးပြု အင်္ဂါရပ်များကို မဖွင့်ထားပါ။ ဘာသာစကားအထူးပြုမှုမရှိသော စကေလာ ကာနယ်နှင့် PostgreSQL အဓိပ္ပာယ်သဘောတရားများကိုသာ ကိုဒ်ပြောင်းထားသည်။

- `pg`: PostgreSQL အဓိပ္ပာယ်သဘောတရားများနှင့် ပုရိုင်းဒေါင်း ဆုံးဖြတ်ချက်များ။
- `mariadb`: MariaDB ၏ အရေအတွက်တွက်ချက်မှုများ၊ `ENUM`/`SET`၊ `YEAR`၊ ဗက်တာ စာသားပြောင်းလဲမှုများ၊ JSON နှင့် `MATCH AGAINST` မော်ဂျူး။
- `oracle`: Oracle အထူး ဖန်ရှင်များ၊ `NVL`၊ `DECODE`၊ `TO_CHAR`၊ နေ့ရက်နှင့် ပုံစံကိုယ်စားပြု အကွာအကြောင်းအရာများ ပါဝင်သည်။

အပေါ်ဘက် crate တိုင်းသည် တကယ်တမ်း သုံးသပ်သော dialect များကိုသာ အသုံးပြုခွင့်ပေးသည်။ ထို့ကြောင့် Valkey နှင့် control-plane build များတွင် SQL dialect expression များကို compile မလုပ်ပါ။

## Interfaces

- `ExprIr`, `ExprId`, `ExprNode`: နုတ်ချက်များနှင့် argument များကို သီးခြား slice နှစ်ခုတွင် သိမ်းဆည်းထားသော ပြားသည့် expression tree ဖြစ်ပြီး `'static const` ကိန်းသေများနှင့် compile-time folding ကို ပံ့ပိုးပေးသည်။
- `EvalCtx`, `eval_row`: တစ်ကြောင်းစီ သုံးသပ်မှုကို တည်ငြိမ်သော stack frame ပေါ်တွင် iterative ဖြင့် ဆောင်ရွက်သည်။ arithmetic နှင့် comparison များတွင် allocation မပြုလုပ်ပါ။
- `eval_batch`, `eval_batch_project`: columnar micro-batch သုံးသပ်မှုဖြစ်သည်။ filtering နှင့် `int4` arithmetic projection များသည် SIMD ကို အသုံးပြုပြီး `SelVec` ကို update လုပ်ကာ တစ်ကြောင်းစီ သုံးသပ်မှုနှင့် ကိုက်ညီသော ရလဒ်များကို ထုတ်ပေးသည်။
- `can_cast`, `type_class`: implicit, assignment နှင့် explicit cast များကို ခွဲခြားသတ်မှတ်သော compile-time cast matrix တစ်ခုဖြစ်သည်။
- `FuncId`, `FUNC_BY_NAME`: `phf` perfect hashing ကို အသုံးပြုသော built-in function registry တစ်ခုဖြစ်သည်။
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV pushdown semantics ကို ဆုံးဖြတ်သည့် စနစ်ဖြစ်ပြီး `ExprIr` အတွင်း common subexpression များအပေါ် memoize လုပ်ကာ `O(V + E)` complexity ရှိသည်။
- `SchemaHint`, `ColumnHint`: column များနှင့် parameter များအတွက် static type၊ `numeric` precision နှင့် text collation သတ်မှတ်ချက်များဖြစ်သည်။

## Built-in functions

- Strings: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`။ substring search ကို `memchr::memmem` က ပံ့ပိုးပေးသည်။
- Regular expressions: user-defined regex operators များနှင့် `regexp_*` functions များသာ `regex` နှင့် `fancy-regex` ကို အသုံးပြုသည်။
- Time နှင့် UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`၊ `uuidv4` နှင့် `uuidv7` တို့ပါဝင်သည်။
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` တို့နှင့် ကိုက်ညီသော functions များဖြစ်ပြီး `sonic-rs` က ပံ့ပိုးပေးသည်။
- Math နှင့် hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` နှင့် အခြားများစွာ။
- Vectors: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`။ micro-kernel သည် TiKV ၏ `VectorFloat32` နှင့် ကိုက်ညီသည်။
- extended integers (`i8` မှ `u128` အထိ) အတွက် overflow နှင့် division-by-zero checks များကို `anydb_int` သို့ လွှဲပြောင်းထားသည်။

## TiKV pushdown

- `ExactPushable`: TiKV နှင့် semantics အပြည့်အဝ တူညီသော operators များဖြစ်ပြီး three-valued logic၊ `IS NULL`၊ integer နှင့် fixed-length binary comparisons၊ `vec_l2_norm` နှင့် `vec_dims` တို့ ပါဝင်သည်။
- `GuardPushable`: အကောင်အထည်ဖော်မှုအလွှာက လိုအပ်သောအခြေအနေများကို သက်သေပြပြီးနောက်မှသာ တွန်းထုတ်နိုင်သည်။ Floating-point ခြွင်းချက်များသည် operand များနှင့် ရလဒ်များကို finite ဖြစ်ရန်လိုအပ်သည်။ Integer division သည် သုညမဟုတ်သော divisor နှင့် overflow မဖြစ်သော quotient ကို လိုအပ်သည်။ Vector-distance ခြွင်းချက်များသည် `f32` accumulation မှာ overflow မဖြစ်ရန်လိုအပ်သည်။ Cosine distance သည် ထို့အပြင် သုညမဟုတ်သော vector များကိုလည်း လိုအပ်သည်။ `numeric` သည် 38 ကိန်းထက်မကျော်သော precision ကို လိုအပ်သည်။
- `LocalOnly`: TiKV နှင့် ကိုက်ညီစွာ ထိန်းသိမ်း၍မရသော ခြွင်းချက်များဖြစ်သည်။ ဥပမာ float-to-integer ပြောင်းလဲမှု၊ အကန့်အသတ်မရှိသော သို့မဟုတ် >38 ကိန်း `numeric` တန်ဖိုးများ၊ regex `~`/`~*`၊ non-C collation များ၊ `JSONB` နှင့် `INET` တို့ဖြစ်သည်။ ထို့အပြင် TiPB compiler မှ ထုတ်ပေး၍မရသော `Int128`/`Uint128`/`Uuid` literal များနှင့် အစားထိုးမထားသေးသော parameter များလည်း ပါဝင်သည်။

## အဓိပ္ပာယ်သဘောတရားများ

- တန်ဖိုးသုံးမျိုးပါသော လော့ဂစ်: `AND` နှင့် `OR` တို့သည် short-circuit ဖြစ်သည်။ `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` နှင့် `NULLIF` တို့သည် PostgreSQL ၏ အဓိပ္ပာယ်သဘောတရားများကို လိုက်နာသည်။
- Overflow ဖြစ်ပါက `22003` ကို ပြန်ပေးသည်။ သုညဖြင့် division ပြုလုပ်ပါက `22012` ကို ပြန်ပေးသည်။
- Batch filtering သည် ရလဒ် `TRUE` ဖြစ်သော row များကိုသာ ထိန်းသိမ်းသည်။ ရှိနေပြီးသော selection vector ကို bitwise အရ intersect ပြုလုပ်သည်။
