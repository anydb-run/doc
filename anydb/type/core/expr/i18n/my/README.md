# anydb_expr

anydb ၏ သန့်စင်သော တွက်ချက်မှု စကေလာ အက်စ်ပရက်ရှင်း ကာနယ်။

ကိန်းသေများကို `ExprIr` ၏ flattened slice အဖြစ် compile ပြုလုပ်ထားသည်။ အလယ်အလတ်ပြခုံတစ်ခုတည်းက allocation လုံးဝမဖြစ်စေသော single-row evaluation နှင့် `fearless_simd` အခြေပြု column-oriented micro-batch evaluation နှစ်မျိုးစလုံးကို မောင်းနှင်ပေးသည်။ Built-in function များတွင် PostgreSQL 19 ၏ ပုံမှန် scalar များ၊ extended integer များနှင့် JSONB များ ပါဝင်သည်။

Parser၊ catalog သို့မဟုတ် storage engine တို့အပေါ် မှီခိုခြင်းမရှိသဖြင့် database ချိတ်ဆက်မှုမလိုဘဲ offline အရည်အတွက် လည်ပတ်နိုင်သည်။

## အသုံးပြုပုံ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ကိန်းသေကိန်းသေ: 2 + 3 ကို read-only segment အတွင်း တိုက်ရိုက်ထားရှိသည်။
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

// ကိန်းသေပေါင်းစည်းမှုကို compile time တွင် ပြီးဆုံးစေသည်။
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

// Column-oriented evaluation: အလယ်အလတ်ပြခုံတစ်ခုတည်းက micro-batch များကို filter ပြီး selection vector ကို အပ်ဒိတ်ပြုလုပ်သည်။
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

အပြည့်အစုံဥပမာအတွက် `examples/expr.rs` ကို ကြည့်ရှုပါ။

## အင်္ဂါရပ်များ

မူလအခြေအနေတွင် dialect feature များကို မဖွင့်ထားပါ။ Dialect နှင့်မသက်ဆိုင်သော scalar kernel များနှင့် PostgreSQL semantics များကိုသာ compile ပြုလုပ်သည်။

- `pg`: PostgreSQL semantics နှင့် pushdown ဆုံးဖြတ်ချက်။
- `mariadb`: MariaDB arithmetic၊ `ENUM`/`SET`၊ `YEAR`၊ vector-to-text ပြောင်းလဲမှု၊ JSON နှင့် `MATCH AGAINST` module များ။
- `oracle`: Oracle အတွက်သီးသန့် function များ၊ `NVL`၊ `DECODE`၊ `TO_CHAR`၊ date နှင့် regex ခွဲကွတ်များ ပါဝင်သည်။

Upstream crate တစ်ခုစီသည် အမှန်တကယ် evaluation ပြုလုပ်သော dialect ကိုသာ ဖွင့်ထားသည်။ ထို့ကြောင့် Valkey နှင့် control plane build များတွင် SQL dialect expression များကို compile မပြုလုပ်ပါ။

## Interfaces

- `ExprIr`၊ `ExprId`၊ `ExprNode`: node များနှင့် parameter များကို သီးခြား slice နှစ်ခုတွင် သိမ်းဆည်းထားသော flattened expression tree ဖြစ်ပြီး `'static const` ကိန်းသေများနှင့် compile-time folding ကို ထောက်ပံ့သည်။
- `EvalCtx`၊ `eval_row`: fixed stack frame ပေါ်တွင် iteration လုပ်ကာ လည်ပတ်သော single-row evaluation ဖြစ်ပြီး arithmetic နှင့် comparison operation များသည် memory မ allocate ပါ။
- `eval_batch`၊ `eval_batch_project`: column-oriented micro-batch evaluation ဖြစ်သည်။ Filter နှင့် `int4` arithmetic projection များတွင် SIMD ကို အသုံးပြုကာ `SelVec` ကို အပ်ဒိတ်ပြုလုပ်ပြီး single-row evaluation နှင့် ကိုက်ညီသော ရလဒ်များကို ထုတ်ပေးသည်။
- `can_cast`၊ `type_class`: implicit conversion၊ assignment conversion နှင့် explicit conversion တို့ကို ခွဲခြားရန် အသုံးပြုသော compile-time conversion matrix ဖြစ်သည်။
- `FuncId`၊ `FUNC_BY_NAME`: `phf` perfect hash ကို အသုံးပြုသော built-in function registry ဖြစ်သည်။
- `is_tikv_pushable`၊ `TiKvPushdownPolicy`၊ `PushdownGuard`: TiKV pushdown semantics ကို ဆုံးဖြတ်ပေးသော determiner များဖြစ်ပြီး `ExprIr` အတွင်းရှိ common subexpression များအတွက် memoization ပြုလုပ်ကာ complexity သည် `O(V + E)` ဖြစ်သည်။
- `SchemaHint`၊ `ColumnHint`: column များနှင့် parameter များ၏ static type၊ `numeric` precision နှင့် text collation rule များ။

## Built-in functions

- String: `lower`၊ `upper`၊ `casefold`၊ `length`၊ `substr`၊ `strpos`၊ `replace`၊ `split_part`၊ `like`၊ `ilike`၊ `format`။ Substring ရှာဖွေမှုကို `memchr::memmem` က ထောက်ပံ့ပေးသည်။
- Regular expression: user-defined regex operator များနှင့် `regexp_*` function များသာ `regex` နှင့် `fancy-regex` ကို အသုံးပြုသည်။
- အချိန်နှင့် UUID: `now`၊ `date_trunc`၊ `extract`၊ `age`၊ `timezone` နှင့် `uuidv4`၊ `uuidv7` များ။
- JSONB: `->`၊ `->>`၊ `#>`၊ `#>>`၊ `@>` နှင့် `?` တို့နှင့် သက်ဆိုင်သော function များ၊ `sonic-rs` က ထောက်ပံ့ပေးသည်။
- သင်္ချာနှင့် hash: `abs`၊ `ceil`၊ `floor`၊ `round`၊ `sqrt`၊ `power`၊ `crc32` စသည်တို့။
- ဗက်တာ - `vec_l1_distance`၊ `vec_l2_distance`၊ `vec_cosine_distance`၊ `vec_negative_inner_product`၊ `vec_l2_norm`၊ `vec_dims` - မိုက်ခရိုကွန်သည် TiKV ၏ `VectorFloat32` နှင့် တူညီပါသည်။
- အချဲ့ပြင်ကိန်း (`i8` မှ `u128` ထိ) ၏ overflow နှင့် division-by-zero စစ်ဆေးမှုများကို `anydb_int` သို့ လွှဲပြောင်းထားပါသည်။

## TiKV pushdown

- `ExactPushable` - TiKV နှင့် ဆဲမန့်စ်အပြည့်တူညီသော operators များ၊ သုံးတန်ဖိုး logic၊ `IS NULL`၊ ကိန်းဂဏန်းနှင့် fixed-length binary နှိုင်းယှဉ်ခြင်း၊ `vec_l2_norm` နှင့် `vec_dims` ပါဝင်ပါသည်။
- `GuardPushable` - execution layer တွင် လိုအပ်သော အခြေအနေများ ပြေလည်ကြောင်း သက်သေပြချက် ရရှိမှသာ pushdown ပြုလုပ်ပါသည်။ Floating-point operators များတွင် operands နှင့် results သည် finite ဖြစ်ရမည်။ ကိန်းဂဏန်း division တွင် divisor သုညမဖြစ်ရဘဲ quotient overflow မဖြစ်ရ။ Vector distance operators တွင် `f32` accumulation overflow မဖြစ်ရ။ Cosine distance တွင် vector သုညမဖြစ်ရ။ `numeric` တွင် precision 38 digits မကျော်လွန်ရ။
- `LocalOnly` - TiKV နှင့် ဆဲမန့်စ်တူညီအောင် မပြုလုပ်နိုင်သော operators များ၊ ဥပမာ - floating-point က ကိန်းဂဏန်းသို့ ပြောင်းခြင်း၊ unbounded သို့မဟုတ် 38 digits ကျော်သော `numeric` တန်ဖိုးများ၊ regex `~`/`~*`၊ non-C collation၊ `JSONB` နှင့် `INET`၊ TiPB compiler ဖြင့် မဖန်တီးနိုင်သော `Int128`/`Uint128`/`Uuid` literals များနှင့် မအစားပြုသေးသော parameters များ။

## အဓိပ္ပာယ်သဘောတရားများ

- သုံးတန်ဖိုး logic - `AND` နှင့် `OR` သည် short-circuit evaluation ကို ပံ့ပိုးသည်။ `NOT`၊ `IS [NOT] DISTINCT FROM`၊ `CASE`၊ `COALESCE` နှင့် `NULLIF` များသည် PostgreSQL ဆဲမန့်စ်ကို လိုက်နာသည်။
- Overflow တွင် `22003` ပြန်သွန်သည်။ Division-by-zero တွင် `22012` ပြန်သွန်သည်။
- Batch filtering တွင် `TRUE` ရလဒ်ရှိသော rows များကိုသာ ထားရှိသည်။ ရှိပြီးသား selection vector သည် bit-wise AND ဖြင့် တွက်ချက်မည်။
