# anydb_expr

የanydb ንጹህ ስሌት ስኬላር ፎርሙላ ኬርነል።

ፎርሙላዎች ወደ ጠፍጣፍ ጣቢያ `ExprIr` ይጠጠላሉ፤ አንድኛው IR ዛሬ ዜሮ-ክፍያ ማንኛውም ረድፍ ግምት እና በ `fearless_simd` ላይ የተመሠረተ ኮሉምን ማይክሮ-ባች ግምትን ይንቀሳቀሳል። የተገበሩ ተግባራት የPostgreSQL 19 ዋና ዋና ስኬላሮችን፣ ማሳጋገሪ ፍራፅሞችን እና JSONBን ይጥጋሉ።

ከፋሽሬር፣ ካታሎግ እና የመዝገብ ኢንጂን አያድገም፤ ከመቀለ ጥምር ያለ ውጫዊ ሥራ ይችላል።

## መጠቀም

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ምስጢራዊ ፎርሙላ፦ 2 + 3፣ ቀጥታ በንባብ-ማታ ስገር ይገኛል።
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

// ምስጢራዊ ማጥቢያ በቤት-ጊዜ ይጠናቀቃል።
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// ማንኛውም ረድፍ ግምት፦ ኮሉምን ዋጋዎች በግምት ሁኔታ ይሰጣሉ።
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

// ኮሉምን ግምት፦ አንድኛው IR ማይክሮ-ባቾችን ያጣምራል እና የምረጫ ቬክተርን ያዘምናል።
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

ሙሉ ምሳሌ በ `examples/expr.rs` ውስጥ ይገኛል።

## ባህሪያት

በቅድመ-ግምት ምንም ዳያሌክት ባህሪ አይነቃም፤ ዳያሌክት-ካል-ዝም ስኬላር ኬርነል እና የPostgreSQL ምንገዲ ብቻ ይጠጠላል።

- `pg`፦ የPostgreSQL ምንገዲ እና ማውረድ ውሳነ።
- `mariadb`፦ የMariaDB ሥሌት፣ `ENUM`/`SET`፣ `YEAR`፣ ቬክተር ጽሑፍ ቀያሚ፣ JSON እና `MATCH AGAINST` ክፍሎች።
- `oracle`፦ የOracle ልዩ ተግባራት፣ `NVL`፣ `DECODE`፣ `TO_CHAR`፣ ዕለታት እና ሪግላር ኢክስፕረሽን ጃንቦችን ጨምሮ።

ያንዳንዱ ላይከተል crate ታገምታቸው ያለውን ዳያሌክት ብቻ ያነቃል፣ ስለዚህ Valkey እና የመቆጣጠሪያ ምዕራፍ ልውውጦች SQL ዳያሌክት ፎርሙላዎችን አያጠጥኑም።

## መገብ

- `ExprIr`፣ `ExprId`፣ `ExprNode`፦ ጠፍጣፍ ፎርሙላ ዛፍ፤ ኖዶች እና ተለዋዋጮች በሁለት ጣቢያዎች ይከፈላሉ፤ `'static const` ምስጢራት እና የቤት-ጊዜ ማጥቢያ ይደግፋል።
- `EvalCtx`፣ `eval_row`፦ ማንኛውም ረድፍ ግምት፤ ጽንጻ-ስታክ ፍሬም በተደጋጋሚ ሥራ ይጠቀማል፤ ሥሌት እና ማወዳደሪያ አይክፍሉም።
- `eval_batch`፣ `eval_batch_project`፦ ኮሉምን ማይክሮ-ባች ግምት፤ ማጣመር እና `int4` ሥሌት ፕሮጀክሽን SIMD ይጠቀማሉ፤ `SelVec` ይቀይራሉ፤ ውጤቱ ከማንኛውም ረድፍ ግምት ጋር አንስ ይሆናል።
- `can_cast`፣ `type_class`፦ የቤት-ጊዜ ቀያሪ ማትሪክስ፤ ተመታጭ፣ ምዝገባ እና ውጫዊን ይለያያል።
- `FuncId`፣ `FUNC_BY_NAME`፦ `phf` ፍጹም ስከተር የተገበረ ተግባር መመዝገቢያ።
- `is_tikv_pushable`፣ `TiKvPushdownPolicy`፣ `PushdownGuard`፦ የTiKV ማውረድ ምንገዲ ውሳነ፤ በ `ExprIr` የጋራ ውስጣዊ ፎርሙላዎች ይታቀዳል፤ ድባብ `O(V + E)`።
- `SchemaHint`፣ `ColumnHint`፦ ኮሉምን እና ተለዋዋጮች ስታቲክ ዓይነት፣ `numeric` ትክክለኝነት እና ጽሑፍ ወርወራ ህገናት።

## ባዕላዊ ተግባራት

- ጽሑፍ፦ `lower`፣ `upper`፣ `casefold`፣ `length`፣ `substr`፣ `strpos`፣ `replace`፣ `split_part`፣ `like`፣ `ilike`፣ `format`፤ ጥንቃዝ ፍለጋ በ `memchr::memmem` ላይ ይመሰራል።
- ሪግላር ኢክስፕረሽን፦ ተጠቃማሪ ሪግላር ኦፐሬተሮች እና `regexp_*` ተግባራት ብቻ `regex` እና `fancy-regex` ይጠቀማሉ።
- ጊዜ እና UUID፦ `now`፣ `date_trunc`፣ `extract`፣ `age`፣ `timezone`፣ እንዲሁም `uuidv4`፣ `uuidv7`።
- JSONB፦ `->`፣ `->>`፣ `#>`፣ `#>>`፣ `@>`፣ `?` የተገመጩ ተግባራት፣ በ `sonic-rs` ላይ የተመሠረተ።
- ሒሳብ እና ሻፍ፦ `abs`፣ `ceil`፣ `floor`፣ `round`፣ `sqrt`፣ `power`፣ `crc32` ወዘተ።
- ቬክተር፦ `vec_l1_distance`፣ `vec_l2_distance`፣ `vec_cosine_distance`፣ `vec_negative_inner_product`፣ `vec_l2_norm`፣ `vec_dims`፤ ማይክሮ-ኬርነል ከTiKV `VectorFloat32` ጋር አንስ ይሆናል።
- ማሳጋገሪ ፍራፅሞች `i8` እስከ `u128` ድረስ ኦቀርፍሎው እና በዜሮ መክፈያ ክትባት `anydb_int` ይወሰዳል።

## TiKV ማውረድ

- `ExactPushable`፦ ሶስት-እሙጋት ሎጂክ፣ `IS NULL`፣ ፍራፅሞች እና ረጅም-ይዘን ባይነሪ ማወዳደሪያ፣ `vec_l2_norm` እና `vec_dims` ወዘተ ምንገዲ ተመሳሳይ ኦፐሬተሮች።
- `GuardPushable`፦ ከስራ-ቅርንጫፍ ማስረጃ ሁኔታዎች በኋላ ብቻ ሊመረጥ ይችላል። ፈሳራዊ ኦፐሬተሮች ተለዋዋጮች እና ውጤት ገቢ ይሆናሉ፤ ፍራፅሞች ማከፋፈያ ማከፋፈሪ ዜሮ አይሆንም እና ውጤት ኦቀርፍሎው አይሆንም፤ ቬክተር ርቀት `f32` ጭማሪ ኦቀርፍሎው አይሆንም፤ ኮሳይን ርቀት በተጨማሪ ዜሮ-ካል-ሆነ ቬክተር ይጠይቃል፤ `numeric` ትክክለኝነት ከ38 አይቆጥበም።
- `LocalOnly`፦ ፈሳራዊ ወደ ፍራፅም ማደመር፣ ወሰን-ካል-ሆነ ወይም ከ38 ቢት በላይ `numeric`፣ ሪግላር `~`/`~*`፣ C-ካል-ሆነ ወርወራ፣ `JSONB` እና `INET` ወዘተ ከTiKV ጋር አይመሳሹም፣ እና TiPB ኮምፓይለሩ ሊፈጥር አልሚችለውም `Int128`/`Uint128`/`Uuid` ምስጢራቶች እና ያልተተኩ ተለዋዋጮች።

## ምንገዲ

- ሶስት-እሙጋት ሎጂክ፦ `AND`፣ `OR` አጭር-ማቋረጥ፤ `NOT`፣ `IS [NOT] DISTINCT FROM`፣ `CASE`፣ `COALESCE`፣ `NULLIF` ከPostgreSQL ጋር አንስ።
- ኦቀርፍሎው `22003` ይመልሳል፣ ዜሮ ማካፈያ `22012` ይመልሳል።
- ባች ማጣመር የ`TRUE` ውጤት ያላቸውን ረድፎች ብቻ ይቆጥባል፤ የሚገኝ የምረጫ ቬክተር በቢት ጋር ይገናኛል።
