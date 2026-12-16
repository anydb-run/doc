# anydb_expr

anydb හි පිරිසිදු-ගණනය අදිශ ප්‍රකාශ කේන්ද්‍රය.

ප්‍රකාශ `ExprIr` යන අඛණ්ඩ අංශුකයක් බවට සංකලනය කෙරේ; එම IR එකම ශූන්‍ය-වෙන්දාස තනි-පේළි ඇගයීම සහ `fearless_simd` මත පදනම් වූ තීරුමය සූක්ෂ්ම-සමූහ ඇගයීම යන දෙකටම ධාවනය වේ. අභ්‍යන්තර ශ්‍රිත මඟින් පොදු PostgreSQL 19 අදිශ, විස්තාරිත පූර්ණ සංඛ්‍යා සහ JSONB ආවරණය කරයි.

මෙය විශ්ලේෂකයක්, දර්ශකයක් හෝ ගබඩා ඉංජිනයක් කෙරෙහි කිසිදු රඳාපැවැත්මක් නොමැති අතර, දත්ත සමුදා සම්බන්ධතාවයක් නොමැතිව ඔෆ්ලයින්ව ක්‍රියා කළ හැකිය.

## භාවිතය

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// නියත ප්‍රකාශය: 2 + 3, කියවීමට පමණක් සහිත කොටස තුළ කෙළින්ම පවතී.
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

// නියත සංයෝජනය සංකලන වේලාවේදීම සම්පූර්ණ වේ.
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

// තීරුමය ඇගයීම: එම IR එකම සූක්ෂ්ම-සමූහයක් පෙරාගෙන තේරීම් දෛශිකය යාවත්කාලීන කරයි.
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

සම්පූර්ණ උදාහරණයක් සඳහා `examples/expr.rs` බලන්න.

## විශේෂාංග

සාමාන්‍යයෙන් කිසිදු උපභාෂා විශේෂාංගයක් සක්‍රිය නොවේ; උපභාෂාවෙන් ස්වාධීන අදිශ කේන්ද්‍රය සහ PostgreSQL තර්කශාස්ත්‍රය පමණක් සංකලනය කෙරේ.

- `pg`: PostgreSQL තර්කශාස්ත්‍රය සහ පහළට තල්ලු කිරීමේ තීරණය.
- `mariadb`: MariaDB ගණනය කිරීම්, `ENUM`/`SET`, `YEAR`, දෛශික පෙළ පරිවර්තනය, JSON සහ `MATCH AGAINST` මොඩියුලය.
- `oracle`: `NVL`, `DECODE`, `TO_CHAR`, දින සහ නියම-ප්‍රකාශ ශාඛා ඇතුළුව Oracle-විශේෂිත ශ්‍රිත.

සෑම අප්‌ස්ට්‍රීම් ක්‍රේට් එකක්ම සැබවින්ම ඇගයෙන්නා වූ ඩයලෙක්ට් පමණක් සක්‍රිය කරයි; එබැවින් Valkey සහ control-plane නිර්මාණ SQL ඩයලෙක්ට් ප්‍රකාශ සංකලනය නොකරයි.

## අතුරුමුහුණත්

- `ExprIr`, `ExprId`, `ExprNode`: නෝඩ් සහ තර්ක දෙකෙන් වෙන් වෙන්ව සංරක්ෂණය කරන සරල ප්‍රකාශ වෘක්ෂයක්; `'static const` නියත සහ සංකලන-කාලීන සංයෝජන සඳහා සහාය වේ.
- `EvalCtx`, `eval_row`: ස්ථිර ස්ටැක් ෆ්‍රේම් එකක් මත පුනරාවර්තීව ක්‍රියාත්මක වන එක් පේළි ඇගයීමක්; ගණිතමය ක්‍රියා සහ සංසන්දන කිසිදු වෙන්කරගැනීමක් සිදු නොකරයි.
- `eval_batch`, `eval_batch_project`: තීරුමය මයික්‍රෝ-බැච් ඇගයීම; පෙරීම සහ `int4` ගණිතමය ප්‍රක්ෂේපණ SIMD භාවිත කරයි, `SelVec` යාවත්කාලීන කරයි, සහ එක් පේළි ඇගයීමට අනුකූල ප්‍රතිඵල නිපදවයි.
- `can_cast`, `type_class`: අනන්‍ය, පැවරීම සහ පැහැදිලි පරිවර්තන වෙන්කර හඳුනාගන්නා සංකලන-කාලීන පරිවර්තන න්‍යාසයක්.
- `FuncId`, `FUNC_BY_NAME`: `phf` පරිපූර්ණ හැෂින් භාවිත කරන අභ්‍යන්තර ශ්‍රිත ලේඛනයක්.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: `ExprIr` හි පොදු උපප්‍රකාශ මත මෙමෝරයිස් කරන ලද TiKV පුෂ්ඩවුන් තේරුම් නිර්ණය කිරීමක්, සංකීර්ණතාව `O(V + E)` වේ.
- `SchemaHint`, `ColumnHint`: තීරු සහ පරාමිති සඳහා ස්ථිර වර්ගය, `numeric` නිරවද්‍යතාව සහ පෙළ සංගණනය.

## අභ්‍යන්තර ශ්‍රිත

- පෙළ: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; උපපෙළ සෙවීම `memchr::memmem` මඟින් සපයනු ලැබේ.
- ක්‍රමවේදික ප්‍රකාශ: පරිශීලක-නිර්වචිත regex ක්‍රියාකාරක සහ `regexp_*` ශ්‍රිත පමණක් `regex` සහ `fancy-regex` භාවිත කරයි.
- කාලය සහ UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, එමෙන්ම `uuidv4` සහ `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, සහ `?` ට අනුරූප ශ්‍රිත, `sonic-rs` මඟින් සපයනු ලැබේ.
- ගණිතය සහ හැෂින්: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, සහ තවත්.
- වෙක්ටර: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; මයික්‍රෝ-කර්නලය TiKV හි `VectorFloat32` සමඟ අනුකූල වේ.
- විස්තෘත පූර්ණ සංඛ්‍යා (`i8` සිට `u128` දක්වා) සඳහා අධිප්‍රවාහ සහ ශුන්‍යයෙන් බෙදීම පරීක්ෂා කිරීම් `anydb_int` වෙත පවරනු ලැබේ.

## TiKV පුෂ්ඩවුන්

- `ExactPushable`: තුන්-මූල්‍ය තර්කය, `IS NULL`, පූර්ණ සංඛ්‍යා සහ නියත-දිග බයිනරි සංසන්දන, `vec_l2_norm` සහ `vec_dims` ඇතුළුව, TiKV සමඟ සම්පූර්ණයෙන්ම සමාන තේරුම් සහිත ක්‍රියාකාරක.
- `GuardPushable`: ක්‍රියාත්මක කිරීමේ ස්තරය අවශ්‍ය කොන්දේසි සනාථ කළ පසු පමණක් තල්ලු කළ හැක. ශ්‍රේයංක ක්‍රියාකාරකයන් සඳහා ඔපරේන්ඩ සහ ප්‍රතිඵල පරිමිත විය යුතුය; පූර්ණ සංඛ්‍යා බෙදීම සඳහා ශුන්‍ය නොවන බෙදුම්කාරයකු සහ ඕවර්ෆ්ලෝ නොවන හිසක් අවශ්‍ය වේ; දෛශික-දුර ක්‍රියාකාරකයන් සඳහා `f32` සමුච්චය ඕවර්ෆ්ලෝ නොවිය යුතුය; කොසයින් දුර සඳහා අමතරව ශුන්‍ය නොවන දෛශික අවශ්‍ය වේ; `numeric` සඳහා නිරවද්‍යතාවය අංක 38 ඉක්මවා නොයා යුතුය.
- `LocalOnly`: TiKV සමඟ සමමානතාවයක් රැඳීමට නොහැකි ක්‍රියාකාරක, උදාහරණය ලෙස ශ්‍රේයංකයේ සිට පූර්ණ සංඛ්‍යාවක් වෙත පරිවර්තනය, සීමා රහිත හෝ අංක 38 ඉක්මවන `numeric` අගයන්, regex `~`/`~*`, non-C collations, `JSONB` සහ `INET`, එසේම `Int128`/`Uint128`/`Uuid` ලිටරල් සහ TiPB සංකේතන කාරකයෙන් නිකුත් කළ නොහැකි ආදේශ නොවූ පරාමිතී.

## අර්ථවිද්‍යාව

- ත්‍රි-අග්‍ර තර්කනය: `AND` සහ `OR` කෙටි-පථගත වේ; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` සහ `NULLIF` PostgreSQL අර්ථවිද්‍යාව අනුගමනය කරයි.
- ඕවර්ෆ්ලෝව `22003` ආපසු දෙයි; ශුන්‍යයෙන් බෙදීම `22012` ආපසු දෙයි.
- පාර්චික පෙරීමේදී ප්‍රතිඵලය `TRUE` වන පේළි පමණක් රඳවාගනී; දැනට පවතින තේරීමේ දෛශිකය බිට් මට්ටමින් අන්තර්ක්ෂේපණය කෙරේ.
