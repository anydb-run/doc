# anydb_expr

anydb හි පිරිසිදු ගණනය ස්කේලර් ප්‍රකාශ කේන්ද්‍රය.

ප්‍රකාශ `ExprIr` පතල් ස්ලයිස් ලෙස පේම කෙරේ; එකම IR එක ශුන්‍ය-වෙන්දෑවුම් එක-පේළි අගය කිරීම සහ `fearless_simd` මත පදනම් කළ තීරු-විධි කුඩා-බැච් අගය කිරීම දෙකටම එකවර ගුවන් හරස් කරයි. අභ්‍යන්තර ශ්‍රිත PostgreSQL 19 හි ප්‍රචලිත ස්කේලර්, විස්තාරිත පූර්ණ සංඛ්‍යා සහ JSONB ආවරණය කරයි.

විශ්ලේෂකය, නිර්දිෂ්ටි සහ ගබඩා ඉංජිනේරු මත රඳා නොපවතින බැවින්, දත්ත මාර්ගාන්තය සම්බන්ධතාවයකින් තොරව ඔෆ්ලයින්ව ක්‍රියාත්මක කළ හැක.

## භාවිතය

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// නියත ප්‍රකාශය: 2 + 3, කෙළින්ම කියවීම-පමණක් කොටසේ තබා ඇත.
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

// නියත සංයෝජනය පේම කාලයේ සම්පූර්ණ වේ.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// එක-පේළි අගය කිරීම: තීරු අගයන් අගය-කිරීමේ සන්දර්භයෙන් සපයනු ලැබේ.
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

// තීරු-විධි අගය කිරීම: එකම IR එක කුඩා-බැච් පෙරහැරිම සහ තේරීම දෛශිකය යාවත්කාලීන කිරීම කරයි.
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

සම්පූර්ණ උදාහරණය `examples/expr.rs` හි දැක්වේ.

## ලක්ෂණ

පෙරනිමියෙන් ඕනෑම කථාභාෂා ලක්ෂණයක් සක්‍රීය නොකරන අතර, කථාභාෂා ස්වාධීන ස්කේලර් කේන්ද්‍රය සහ PostgreSQL තර්මය පමණක් පේම කරයි.

- `pg`: PostgreSQL තර්මය සහ පහළට තල්ලු කිරීමේ නිර්ණය.
- `mariadb`: MariaDB ගණිතය, `ENUM`/`SET`, `YEAR`, දෛශික-පෙළ පරිවර්තනය, JSON සහ `MATCH AGAINST` ඒකකය.
- `oracle`: Oracle විශේෂ ශ්‍රිත, `NVL`, `DECODE`, `TO_CHAR`, දින සහ නියම ප්‍රකාශ ශාඛා ඇතුළුව.

ඉහළ-මට්ටම් crate foreachම තමන් සැබවින් අගය කරන කථාභාෂා පමණක් සක්‍රීය කරන බැවින්, Valkey සහ පාලන මතුපිට නිර්මාණය SQL කථාභාෂා ප්‍රකාශ පේම නොකරයි.

## අතුරුමුහුණත

- `ExprIr`, `ExprId`, `ExprNode`: පතල් ප්‍රකාශ වෘක්ෂය; නෝඩ සහ පරාමිති වෙන් වෙන්ව ස්ලයිස් දෙකක තබා ඇත, `'static const` නියත සහ පේම-කාලීන සංයෝජනය සහාය කරයි.
- `EvalCtx`, `eval_row`: එක-පේළි අගය කිරීම; ස්ථිර ස්ටැක් ශේෂා පුනරාවර්තීව චලනය කරයි, ගණිතය සහ සංසන්දනය වෙන්දෑවුම් නොකරයි.
- `eval_batch`, `eval_batch_project`: තීරු-විධි කුඩා-බැච් අගය කිරීම; පෙරහැරීම සහ `int4` ගණිත ප්‍රක්ෂේපණය SIMD හරහා යයි, `SelVec` යාවත්කාලීන කරයි, ප්‍රතිඵලය එක-පේළි අගය කිරීමට අනුකූල වේ.
- `can_cast`, `type_class`: පේම-කාලීන පරිවර්තන න්‍යාසය; අනුකථන, ප්‍රදාන සහ පැහැදිලි වෙන් කරයි.
- `FuncId`, `FUNC_BY_NAME`: `phf` පරිපූර්ණ හැෂින් මත පදනම් වූ අභ්‍යන්තර ශ්‍රිත ලේඛනය.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV පහළට තල්ලු කිරීමේ තර්ම නිර්ණය; `ExprIr` පොදු උප-ප්‍රකාශ මත මතකගත කරන අතර සංකීර්ණතාව `O(V + E)` වේ.
- `SchemaHint`, `ColumnHint`: තීරු සහ පරාමිතිව ස්ථිතික වර්ග, `numeric` නිරවද්‍යතාව සහ පෙළ සකස් නීති.

## අභ්‍යන්තර ශ්‍රිත

- පෙළ: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; උපපෙළ සෙවීම `memchr::memmem` මත පදනම් වේ.
- නියම ප්‍රකාශ: පරිශීලක නියම ප්‍රකාශ ක්‍රියාකාරක සහ `regexp_*` ශ්‍රිත පමණක් `regex` සහ `fancy-regex` භාවිතා කරයි.
- කාල සහ UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, එමෙන්ම `uuidv4`, `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` ට අනුරූප ශ්‍රිත, `sonic-rs` මත පදනම් වේ.
- ගණිතය සහ හැෂින්: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ආදිය.
- දෛශික: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; කුඩා-කෝඩ් TiKV `VectorFloat32` සමඟ අනුකූල වේ.
- විස්තාරිත පූර්ණ සංඛ්‍යා `i8` සිට `u128` දක්වා අධිප්‍රවාහ සහ ශුන්‍යයෙන් බෙදීමේ පරීක්ෂණ `anydb_int` වෙත පරිවෘත්ත කෙරේ.

## TiKV පහළට තල්ලු කිරීම

- `ExactPushable`: ත්‍රි-මූල්‍ය තර්මය, `IS NULL`, පූර්ණ සංඛ්‍යා සහ නියත-දිග බයිනරි සංසන්දන, `vec_l2_norm` සහ `vec_dims` වැනි තර්මය සම්පූර්ණයෙන් සමාන ක්‍රියාකාරක.
- `GuardPushable`: චලනය කිරීමේ මට්ටමෙන් කොන්දේසි සනාථ කළ පසුව පමණක් පහළට තල්ලු කළ හැකිය. ශේෂ සංඛ්‍යා ක්‍රියාකාරක සඳහා පරාමිති සහ ප්‍රතිඵල සීමිත විය යුතුය; පූර්ණ සංඛ්‍යා බෙදීම සඳහා බෙදන්න ශුන්‍ය නොවිය යුතු අතර භාගය අධිප්‍රවාහය විය නොහැක; දෛශික දුර සඳහා `f32` එකතු කිරීම අධිප්‍රවාහය විය නොහැක; කෝසයින් දුර සඳහා ශුන්‍ය නොවන දෛශික ද අවශ්‍යය; `numeric` සඳහා නිරවද්‍යතාව 38 ඉක්මවිය නොහැක.
- `LocalOnly`: ශේෂ සංඛ්‍යා පූර්ණ සංඛ්‍යා බවට පරිවර්තනය, සීමා රහිත හෝ 38 ඉලක්කම් ඉක්මවූ `numeric`, නියම ප්‍රකාශ `~`/`~*`, C සකස් නීති නොවන නීති, `JSONB` සහ `INET` වැනි TiKV සමඟ එකම තත්ත්වයක් පවත්වා ගත නොහැකි ක්‍රියාකාරක, එමෙන්ම TiPB පේමකරුට ක්‍රියාත්මක කළ නොහැකි `Int128`/`Uint128`/`Uuid` අභිවෘක්තයන් සහ ප්‍රතිස්ථාපනය නොකළ පරාමිති.

## තර්මය

- ත්‍රි-මූල්‍ය තර්මය: `AND`, `OR` කෙටි-පථය; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` PostgreSQL සමඟ අනුකූල වේ.
- අධිප්‍රවාහය `22003` ආපසු දෙයි; ශුන්‍යයෙන් බෙදීම `22012` ආපසු දෙයි.
- බැච් පෙරහැරීමේදී ප්‍රතිඵලය `TRUE` වන පේළි පමණක් තබා ගනී; දැනටමත් පවතින තේරීම දෛශිකය සමඟ බිට්-හැටියට AND ගනී.
