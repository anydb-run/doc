# anydb_expr

የanydb ንጹሕ-ስሌት ስካላር አገላለጽ ከርነል።

አገላለጾች ወደ `ExprIr` የተዘረጋ ስብስቦች ይቀርጻሉ፤ ተመሳሳዩ የመካከለኛ ውክልና ዜሮ ማስጠባበቂያ ያለው የአንድ-መስመር ስሌትንም ሆነ በ`fearless_simd` ላይ የተመሠረተ የኮሎም-ቤዝድ ማይክሮ-ባች ስሌትን ያስኬዳል። የተዋሃጁ ፈንክሽኖች የተለመዱ የPostgreSQL 19 ስካላሮችን፣ የተስፋፉ ሙሉ ቁጥሮችን እና JSONBን ያካትታሉ።

ከፓርሰር፣ ከዳይሬክቶሪ ወይም ከስቶሬጅ ኢንጂን ጋር አይገናኝም፤ ደባብዝ ግንኙነት ያልባ ሁኔታ ኦፍላይን ሊሠራ ይችላል።

## አጠቃቀም

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ቋሚ አገላለጽ፦ 2 + 3፤ በቀጥታ በማንበብ-ብቻ ክፍል ውስጥ ይቀመጣል።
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

// የቋሚ ማጣፋት በመቀረጽ ጊዜ ይጠፋል።
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// የአንድ ረድፍ ግምገማ፦ የኮሎም እሴቶች በግምገማው አውታረ መረብ ይሰጣሉ።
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

// የኮሎም-ቤዝድ ስሌት፦ ተመሳሳዩ የመካከለኛ ውክልና ማይክሮ-ባቾችን ይጣራል እና የምርጫ ቬክተሩን ያዘምናል።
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

ሙሉ ምሳሌ `examples/expr.rs` ይመልከቱ።

## ባህሪያት

በነባሪ ምንም የዳይሌክት ባህሪ ግባቢ የለም፤ ከዳይሌክት ነፃ የሆኑ ስካላር ኮሮችን እና የPostgreSQL ሴማንቲክስን ብቻ ይቀርጻል።

- `pg`፦ የPostgreSQL ሴማንቲክስ እና የማፍጠን ውሳኔ።
- `mariadb`፦ የMariaDB ስሌት፣ `ENUM`/`SET`፣ `YEAR`፣ የቬክተር ጽሑፍ ለውጥ፣ JSON እና `MATCH AGAINST` ሞዱል።
- `oracle`፦ ለOracle ብቸኛ ፈንክሽኖች፤ `NVL`፣ `DECODE`፣ `TO_CHAR`፣ ቀን እና ሪግዘር ኤክስፕሬሽን ቅርንጫፎችን ያካትታሉ።

እያንዳንዱ የላይኛው ደረጃ crate በእውነት ስሌት የሚያከናውነውን ዳይሌክት ብቻ ያቀላቅላል፤ ስለዚህ Valkey እና የቁጥጥር ፕሌን ግንባታዎች የSQL ዳይሌክት አገላለጾችን አይቀርጹም።

## መገቢያዎች

- `ExprIr`፣ `ExprId`፣ `ExprNode`፦ ኖዶች እና ፓራሜትሮች በሁለት የተለያዩ ስብስቦች ውስጥ የሚቀመጡበት ተዘረጋ የአገላለጽ ዛፍ፤ `'static const` ቋሚዎችን እና በመቀረጽ ጊዜ ማጣፋትን ይደግፋል።
- `EvalCtx`፣ `eval_row`፦ በቋሚ የስታክ ፍሬም ላይ በተደጋጋሚ የሚከናወን የአንድ-መስመር ስሌት፤ ስሌት እና ማነጻጸሪያ ክዋኔዎች ምንም ማስጠባበቂያ አይፈጥሩም።
- `eval_batch`፣ `eval_batch_project`፦ የኮሎም-ቤዝድ ማይክሮ-ባች ስሌት፤ ማጣሪያ እና `int4` የስሌት ፕሮጀክሽን SIMDን ይጠቀማሉ፣ `SelVec`ን ያዘምናሉ እና ከአንድ-መስመር ስሌት ጋር የሚገጥሙ ውጤቶችን ያመነጫሉ።
- `can_cast`፣ `type_class`፦ ግላዊ ለውጦችን፣ የማዕደን ለውጦችን እና ግልጽ ለውጦችን ለመለየት በመቀረጽ ጊዜ የሚሠራ የለውጥ ማትሪክስ።
- `FuncId`፣ `FUNC_BY_NAME`፦ `phf` ፍጹም ሃሽን የሚጠቀም የተዋሃጁ ፈንክሽኖች መዝገበ ቃላት።
- `is_tikv_pushable`፣ `TiKvPushdownPolicy`፣ `PushdownGuard`፦ የTiKV ማፍጠን ሴማንቲክስ መወሰኛዎች፤ በ`ExprIr` ውስጥ ባሉ የጋራ ንዑስ አገላለጾች ላይ ይመዝግባሉ፤ ውስብስብነቱ `O(V + E)` ነው።
- `SchemaHint`፣ `ColumnHint`፦ የኮሎም እና የፓራሜትር ቋሚ ዓይነቶች፣ የ`numeric` ትክክለኛነት እና የጽሑፍ የማደራጀት ስርዓቶች።

## የመገኛ ፈንክሽኖች

- ጽሑፎች፦ `lower`፣ `upper`፣ `casefold`፣ `length`፣ `substr`፣ `strpos`፣ `replace`፣ `split_part`፣ `like`፣ `ilike`፣ `format`፤ የንዑስ ሕረት ማግኘት በ`memchr::memmem` ይደገፋል።
- ሪግዘር ኤክስፕሬሽኖች፦ ተጠቃሚያን የሚገልጹ የregex ኦፐሬተሮች እና `regexp_*` ፈንክሽኖች ብቻ `regex` እና `fancy-regex`ን ይጠቀማሉ።
- ጊዜ እና UUID፦ `now`፣ `date_trunc`፣ `extract`፣ `age`፣ `timezone`፣ እንዲሁም `uuidv4` እና `uuidv7`።
- JSONB፦ `->`፣ `->>`፣ `#>`፣ `#>>`፣ `@>` እና `?` ጋር የሚዛመዱ ፈንክሽኖች፤ በ`sonic-rs` ይደገፋሉ።
- ሒሳብ እና ሃሽ፦ `abs`፣ `ceil`፣ `floor`፣ `round`፣ `sqrt`፣ `power`፣ `crc32` እና ሌሎች።
- ቬክተሮች፦ `vec_l1_distance`፣ `vec_l2_distance`፣ `vec_cosine_distance`፣ `vec_negative_inner_product`፣ `vec_l2_norm`፣ `vec_dims`፤ ማይክሮ-ኮሩ ከTiKV `VectorFloat32` ጋር ይገጥማል።
- የተስፋፉ ሙሉ ቁጥሮች (`i8` እስከ `u128`) መጠን ማሳፈህ እና በዜሮ ማክፈል ምርመራ `anydb_int` ይላካሉ።

## TiKV ፑሽዳውን

- `ExactPushable`፦ ሴማንቲክስ ከTiKV ጋር ሙሉ በሙሉ የሚገጥሙ ኦፐሬተሮች፤ የሦስት-እሴት ሎጂክ፣ `IS NULL`፣ የሙሉ ቁጥር እና የቋሚ ርዝመት ባይነሪ ማነጻጸሪያዎች፣ `vec_l2_norm` እና `vec_dims`ን ያካትታሉ።
- `GuardPushable`፦ በስሌት ንብርብር ላይ የሚያስፈልጉት መስፈርቶች ሲረጋገጡ ብቻ ሊገፉ ይችላሉ። የፍሎት ኦፐሬተሮች ኦፐራንዶቹና ውጤቱ ወሰን ያላቸው እሴቶች እንዲሆኑ ይጠይቃሉ፤ የሙሉ ቁጥር ክፍያ ማካፈያው ዜሮ እንዳይሆን እና ውጤቱ ከመጠን እንዳይበልጥ ይጠይቃል፤ የቬክተር ርቀት ኦፐሬተሮች `f32` መደመር ከመጠን እንዳይበልጥ ይጠይቃሉ፤ የኮሳይን ርቀት ቬክተሩ ዜሮ እንዳይሆን ይጠይቃል፤ `numeric` ትክክለኛነቱ ከ38 አሃዞች እንዳይበልጥ ይጠይቃል።
- `LocalOnly`፦ ከTiKV ጋር ሴማንቲክስን ሊጠብቅ የማይችል ኦፐሬተሮች፤ ለምሳሌ ከፍሎት ወደ ሙሉ ቁጥር ለውጥ፣ ወሰን የሌለው ወይም ከ38 አሃዞች የሚበልጥ `numeric` እሴት፣ የሪግዘር ኤክስፕሬሽን `~`/`~*`፣ ከC ውጭ የማደራጀት ስርዓት፣ `JSONB` እና `INET`፣ እንዲሁም TiPB ኮምፓይለር ሊፈጥራቸው የማይችላቸው `Int128`/`Uint128`/`Uuid` ሊቴራሎች እና ያልተተኩ ፓራሜትሮች።

## ሜካኒክስ

- የሦስት-እሴት ሎጂክ፦ `AND` እና `OR` ምርጥ ሁኔታን ለመጠቀም ይደግፋሉ፤ `NOT`፣ `IS [NOT] DISTINCT FROM`፣ `CASE`፣ `COALESCE` እና `NULLIF` የPostgreSQL ሴማንቲክስን ይከተላሉ።
- መጠን ማሳፈህ `22003`ን ይመልሳል፤ በዜሮ ማከፋፈል ደግሞ `22012`ን ይመልሳል።
- የባች ማጣሪያ `TRUE` የሆነ ውጤት ያላቸውን ሂደቶች ብቻ ይጠብቃል፤ ከዚህ በፊት ካለው የምርጫ ቬክተር ጋር በቢት ደረጃ AND ውግባት ይሠራል።
