# anydb_expr

anydb ၏ တွက်ချက်မှုသာသော scalar expression kernel။

Expression များကို flat slice `ExprIr` အဖြစ် compile လုပ်သည်။ ထို IR တစ်ခုတည်းက zero-allocation single-row evaluation နှင့် `fearless_simd` အခြေခံ columnar micro-batch evaluation နှစ်မျိုးလုံးကို drive လုပ်ပေးသည်။ Built-in function များက PostgreSQL 19 ၏ ပေါင်းသုံး scalar၊ extended integer နှင့် JSONB ကို cover လုပ်သည်။

Parser၊ catalog နှင့် storage engine များကိုမမီရဘဲ database connection မလိုဘဲ offline တွင် လည်ပတ်နိုင်သည်။

## သုံးစွဲပုံ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// constant expression：2 + 3၊ read-only segment တွင် တိုက်ရိုက်ရှိသည်။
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

// constant folding ကို compile time တွင် ပြီးစေသည်။
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// single-row evaluation：column values များကို evaluation context မှ ပေးစွဲသည်။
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

// columnar evaluation：IR တစ်ခုတည်းက micro-batch များကို filter လုပ်ပြီး selection vector ကို update လုပ်သည်။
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

အပြည့်အစုံ example ကို `examples/expr.rs` တွင် ကြည့်ပါ။

## feature များ

default အနေဖြင့် dialect feature များကို မဖွင့်ထားဘဲ dialect မှ လွတ်သော scalar kernel နှင့် PostgreSQL semantics ကိုသာ compile လုပ်သည်။

- `pg`：PostgreSQL semantics နှင့် pushdown decision။
- `mariadb`：MariaDB arithmetic၊ `ENUM`/`SET`၊ `YEAR`၊ vector text conversion၊ JSON နှင့် `MATCH AGAINST` modules။
- `oracle`：Oracle သီးသန့် function များ၊ `NVL`၊ `DECODE`၊ `TO_CHAR`၊ date နှင့် regex branch များပါဝင်သည်။

အထက်တန်း crate များသည် ၎င်းတို့အမှန်တကယ် evaluate လုပ်သော dialect များကိုသာ enable လုပ်ကြသည်။ ထို့ကြောင့် Valkey နှင့် control-plane build များက SQL dialect expression များကို compile မလုပ်ပါ။

## interface

- `ExprIr`၊ `ExprId`၊ `ExprNode`：flat expression tree ဖြစ်ပြီး node နှင့် parameter များကို slice နှစ်ခုတွင် သီးခြားသွင်းသည်၊ `'static const` constant များနှင့် compile-time folding ကို support လုပ်သည်။
- `EvalCtx`၊ `eval_row`：single-row evaluation၊ fixed stack frame အသုံးပြု၍ iterative execute လုပ်သည်။ arithmetic နှင့် comparison များသည် allocation မရှိပါ။
- `eval_batch`၊ `eval_batch_project`：columnar micro-batch evaluation၊ filtering နှင့် `int4` arithmetic projection များကို SIMD ဖြင့် လုပ်သည်၊ `SelVec` ကို update လုပ်ပြီး ရလဒ်များသည် single-row evaluation နှင့် ကိုက်ညီသည်။
- `can_cast`၊ `type_class`：compile-time cast matrix ဖြစ်ပြီး implicit၊ assignment နှင့် explicit ကို ခွဲခြားသည်။
- `FuncId`၊ `FUNC_BY_NAME`：`phf` perfect hash သုံးသော built-in function registry။
- `is_tikv_pushable`၊ `TiKvPushdownPolicy`၊ `PushdownGuard`：TiKV pushdown semantics decision၊ `ExprIr` common subexpression တစ်ခုချင်းစီအလိုက် memoize လုပ်ပြီး complexity သည် `O(V + E)` ဖြစ်သည်။
- `SchemaHint`၊ `ColumnHint`：column နှင့် parameter များ၏ static type၊ `numeric` precision နှင့် text collation။

## built-in function များ

- string：`lower`၊ `upper`၊ `casefold`၊ `length`၊ `substr`၊ `strpos`၊ `replace`၊ `split_part`၊ `like`၊ `ilike`၊ `format`၊ substring search ကို `memchr::memmem` အခြေခံသည်။
- regex：user regex operator များနှင့် `regexp_*` function များသာ `regex` နှင့် `fancy-regex` ကိုသုံးသည်။
- time နှင့် UUID：`now`၊ `date_trunc`၊ `extract`၊ `age`၊ `timezone`၊ ထို့ပြင် `uuidv4`၊ `uuidv7`။
- JSONB：`->`၊ `->>`၊ `#>`၊ `#>>`၊ `@>`၊ `?` နှင့်သက်ဆိုင်သော function များ၊ `sonic-rs` အခြေခံသည်။
- math နှင့် hash：`abs`၊ `ceil`၊ `floor`၊ `round`၊ `sqrt`၊ `power`၊ `crc32` စသည်တို့။
- vector：`vec_l1_distance`၊ `vec_l2_distance`၊ `vec_cosine_distance`၊ `vec_negative_inner_product`၊ `vec_l2_norm`၊ `vec_dims`၊ micro-kernel နှင့် TiKV `VectorFloat32` ကိုက်ညီသည်။
- extended integer `i8` မှ `u128` အထိ overflow နှင့် division-by-zero checks များကို `anydb_int` သို့ ခွဲဝေအပ်သည်။

## TiKV pushdown

- `ExactPushable`：three-valued logic၊ `IS NULL`၊ integer နှင့် fixed-length binary comparison၊ `vec_l2_norm` နှင့် `vec_dims` စသဖြင့် semantics ပြည့်စုံစွာ တူညီသော operators။
- `GuardPushable`：execution layer မှ conditions များကို prove လုပ်ပြီးမှ pushdown လုပ်နိုင်သည်။ float operators များအတွက် operands နှင့် result များ finite ဖြစ်ရမည်၊ integer division များအတွက် divisor သုညမဖြစ်ရပါဘဲ quotient overflow မဖြစ်ရမည်၊ vector distance များအတွက် `f32` accumulation overflow မဖြစ်ရမည်၊ cosine distance အတွက်လည်း non-zero vector ဖြစ်ရမည်၊ `numeric` အတွက် precision သည် 38 မကျော်ရမည်။
- `LocalOnly`：float မှ integer သို့ convert၊ unbounded သို့မဟုတ် 38 bit ကျော်သော `numeric`၊ regex `~`/`~*`၊ non-C collation၊ `JSONB` နှင့် `INET` စသည့် TiKV နှင့် consistent မရနိုင်သော operators၊ ထို့ပြင် TiPB compiler မaterialize မလုပ်နိုင်သော `Int128`/`Uint128`/`Uuid` literals နှင့် unreplaced parameters။

## semantics

- three-valued logic：`AND`၊ `OR` သည် short-circuit လုပ်သည်။ `NOT`၊ `IS [NOT] DISTINCT FROM`၊ `CASE`၊ `COALESCE`၊ `NULLIF` တို့သည် PostgreSQL နှင့် ကိုက်ညီသည်။
- overflow ဖြစ်ပါက `22003`၊ division by zero ဖြစ်ပါက `22012` ပြန်သည်။
- batch filter သည် ရလဒ် `TRUE` ဖြစ်သော rows များကိုသာ ထားသည်။ existing selection vector ရှိလျှင် bit-level intersection လုပ်သည်။
