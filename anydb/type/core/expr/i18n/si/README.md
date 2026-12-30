# anydb_expr

anydb හි පිරිසිදු-ගණනය අදිශ ප්‍රකාශ කේන්ද්‍රය.

ප්‍රතික `ExprIr` තනුස්ස ඡේද බවට සංකේෂණය කරයි; එකම මධ්‍යම නිරූපණය ශූන්‍ය මතක විදාහන තනි පේළි අගය සොයා ගැනීමටත් `fearless_simd` මත පදනම් තීරුවාද කුඩා ජාතී අගය සොයා ගැනීමටත් උරමුල් කරයි. සහිත ශ්‍රිත සාමාන්‍ය PostgreSQL 19 ස්කල, විස්තාරිත පූර්ණාංක සහ JSONB ආවරණය කරයි.

එය විභාජකය, ඩයරiekටරිය හෝ ගබඩා එන්ජිනය මත රඳා නොපවතී; දත්ත භාෂ්‍රතාවයක් සම්බන්ධ නොවී අන්තර්ජාලයෙන් බැහැරව ක්‍රියාත්මක විය හැක.

## භාවිතය

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// නියත ප්‍රතික: 2 + 3, නිසාම පාඨනීය කොටසේ ස්ථාපිතයි.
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

// නියත කැඩීම සංකේෂණ කාලයේ සම්පූර්ණ වේ.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// තනි-පේළි ඇගයීම: තීරු අගයන් ඇගයීම සන්දර්භය මඟින් සපයනු ලැබේ.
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

// තීරුවාද අගය සොයා ගැනීම: එකම මධ්‍යම නිරූපණය කුඩා ජාතී පෙරු තෝරාගැනීමේ දෛශිකය යාවත්කාලීන කරයි.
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

සම්පූර්ණ උදාහරණ සඳහා `examples/expr.rs` බලන්න.

## විශේෂාංග

අන්තයෙන් කිසිදු භාෂා නිර්මාණයක් සක්‍රීය නොකෙරේ; භාෂා ස්වාධීන ස්කල මූලාශ්‍ර සහ PostgreSQL ස්වාභාවිකත්වයන් පමණක් සංකේෂණය කරයි.

- `pg`: PostgreSQL ස්වාභාවිකත්වය සහ පහත ඔබා තීරණ.
- `mariadb`: MariaDB ගණිත, `ENUM`/`SET`, `YEAR`, දෛශික අකුරු පරිවර්තනය, JSON සහ `MATCH AGAINST` ඒකක.
- `oracle`: Oracle විශේෂ ශ්‍රිත, ඇතුළුව `NVL`, `DECODE`, `TO_CHAR`, දින සහ නිර්මාණ ශ්‍රිත.

ඉහළ ජාතියේ සෑම crate එකක්ම ඇත්තටම අගය සොයා ගන්නා භාෂා පමණක් සක්‍රීය කරයි; එබැවින් Valkey සහ පාලන තල ගොඩනැගීම් SQL භාෂා ප්‍රතික සංකේෂණය නොකරයි.

## අතුරුමුහුණත්

- `ExprIr`, `ExprId`, `ExprNode`: තනුස්ස ප්‍රතික වීතලයක්, එහි ගුණක සහ පරාමිතීන් දෙපිළි වෙනම ඡේදවල ගබඩා වන අතර, `'static const` නියත සහ සංකේෂණ කාල කැඩීම සහාය කරයි.
- `EvalCtx`, `eval_row`: නියත ස්ටැක් කාඩම්බාවක ඵලීය ක්‍රියා තනි පේළි අගය සොයා ගැනීම; ගණිත සහ සංසන්දන ක්‍රියා මතක නොවිදාහන.
- `eval_batch`, `eval_batch_project`: තීරුවාද කුඩා ජාතී අගය සොයා ගැනීම; පෙරස සහ `int4` ගණිත ප්‍රාක්පත්තනය SIMD භාවිතා කර, `SelVec` යාවත්කාලීන කර, තනි පේළි අගය සොයා ගැනීමට ගැලපෙන ප්‍රතිපල ලබා දේ.
- `can_cast`, `type_class`: සංකේෂණ කාලයේ පරිවර්තන මැට්‍රික්සයක්, ගුප්ත පරිවර්තන, පිරවුම් පරිවර්තන සහ ස්පෂ්ට පරිවර්තන වෙන් කිරීම සඳහා.
- `FuncId`, `FUNC_BY_NAME`: `phf` සම්පූර්ණ හැංෂිං භාවිතයෙන් සහිත ශ්‍රිත ලියාගැනීම් වේදිකාව.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV පහත ඔබා ස්වාභාවිකත්ව තීරණක, `ExprIr` හි පොදු උප ප්‍රතික සඳහා මතක ගත කිරීම, සංකීර්ණතාවය `O(V + E)`.
- `SchemaHint`, `ColumnHint`: තීරු සහ පරාමිතීන් සඳහා නියත විශේෂ, `numeric` හිගය සහ අකුරු අනුපිළිවෙල.

## අභ්‍යන්තර ශ්‍රිත

- අකුරු: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; උපාකුරු සොයා ගැනීම `memchr::memmem` මඟින් පනිවිඩයි.
- නිර්මාණ ශ්‍රිත: පරිශීලක විසින් අර්ථ දක්වන නිර්මාණ කාරක සහ `regexp_*` ශ්‍රිත `regex` සහ `fancy-regex` භාවිතා කරයි.
- කාල සහ UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, සහ `uuidv4` සහ `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>` සහ `?` ට අනුරූප ශ්‍රිත, `sonic-rs` මඟින් පනිවිඩයි.
- ගණිත සහ හැංෂ: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ආදිය.
- දෛශික: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; කුඩා මූලාශ්‍ර TiKV හි `VectorFloat32` හට ගැලපේ.
- විස්තාරිත පූර්ණාංක (`i8` සිට `u128` දක්වා) අධිපූර්ණය සහ ශූන්‍යයෙන් බෙදීම පරීක්ෂා `anydb_int` ට පත් කරයි.

## TiKV පුෂ්ඩවුන්

- `ExactPushable`: TiKV හට ස්වාභාවිකත්වයෙන් පූර්ණව සමාන කාරක, ඇතුළුව ත්‍රි-මුල්‍යෝගිකය, `IS NULL`, පූර්ණාංක සහ නියත දිග ද්විතීයක සංසන්දන, `vec_l2_norm` සහ `vec_dims`.
- `GuardPushable`: ප්‍රතික්ෂණ මට්ටමේදී අවශ්‍ය කොන්දේසි සපුරාලන බව තහවුරු වී පසු පමණක් පහත ඔබා. භාවිතාකාරී කාරක අභියෝග සහ ප්‍රතිපල දෙකම පරිමිත විය යුතුය; පූර්ණාංක බෙදීම විභාජක ශූන්‍ය නොවූ සහ ප්‍රතිපල අධිපූර්ණ නොවූ කාරක අවශ්‍යයි; දෛශික දුර කාරක `f32` එකතු කිරීම අධිපූර්ණ නොවිය යුතුය; කෝසය දුර තවද දෛශික ශූන්‍ය නොවිය යුතුය; `numeric` හිගය 38 ට අඩු හෝ සමාන විය යුතුය.
- `LocalOnly`: TiKV සමඟ ස්වාභාවිකත්වය ගැලපේ නොවන කාරක, උදාහරණ ලව්‍යාකාරී පූර්ණාංක වෙත, සීමා රහිත හෝ 38 ට වැඩි `numeric` අග, නිර්මාණ `~`/`~*`, C සිටින ජාත්‍යන්තර, `JSONB` සහ `INET`, සහ TiPB සංකේෂක නිපැවැත්ත නොහැක `Int128`/`Uint128`/`Uuid` නියත සහ ආදේශ නොවූ පරාමිතීන්.

## අර්ථවිද්‍යාව

- ත්‍රි-මුල්‍යෝගිකය: `AND` සහ `OR` කෙටි මාර්ග මිනුම සහාය; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` සහ `NULLIF` PostgreSQL ස්වාභාවිකත්වය අනුගමනය කරයි.
- අධිපූර්ණය `22003` ප්‍රතිපල; ශූන්‍යයෙන් බෙදීම `22012` ප්‍රතිපල.
- ජාතී පෙරසසක `TRUE` ප්‍රතිපල ඇති පේළි පමණක් රඳවා ගනී; පවතින තෝරාගැනීමේ දෛශිකය ඛුද්‍රක මෙන් ක්‍රියාවලියට යයි.
