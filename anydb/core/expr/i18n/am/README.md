# anydb_expr

የanydb ንጹሕ-ስሌት ስካላር አገላለጽ ከርነል።

አገላለጾች ወደ `ExprIr` ጠፍጣፋ ክፍል ይታረካሉ፤ ይህ IR ምንም አላማዎች ሳይፈጥር የአንድን ረድፍ ግምገማንም ሆነ `fearless_simd`ን የሚጠቀም የኮሎም ማይክሮ-ባች ግምገማን ያስኬዳል። የተዋሃጁ ተግባራት የተለመዱ የPostgreSQL 19 ስካላሮችን፣ የተስፋፉ ኢንቲጀሮችን እና JSONBን ይሸፍናሉ።

ይህ በፓርሰር፣ በካታሎግ ወይም በስቶሬጅ ኢንጂን ላይ ጥገና የለውም፤ ከዳታቤዝ ግንኙነት ውጭ ሰራሪ በሆነ ሁኔታ ሊሠራ ይችላል።

## አጠቃቀም

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ቋሚ አገላለጽ፦ 2 + 3፣ በቀጥታ በንባብ-ብቻ ክፍሉ ውስጥ ይኖራል።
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

// ቋሚ ማጠበቀት በማረካት ጊዜ ይጠናቀቃል።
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

// የኮሎም ግምገማ፤ ይህ IR ማይክሮ-ባችን ይጣራ እና የምርጫ ቬክተሩን ያዘምናል።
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

ሙሉ ምሳሌን ለማየት `examples/expr.rs`ን ይመልከቱ።

## ባህሪያት

በነባሪ ሁኔታ ምንም የዳይሌክት ባህሪያት አይቀላቀሉም፤ ዳይሌክትን ሳይመለከት የሚሠራው ስካላር ከርነል እና የPostgreSQL ሴማንቲክስ ብቻ ይታረካሉ።

- `pg`: የPostgreSQL ሴማንቲክስ እና የፑሽዳውን መወሰን።
- `mariadb`: የMariaDB ስሌት፣ `ENUM`/`SET`፣ `YEAR`፣ የቬክተር ጽሑፍ ለውጥ፣ JSON እና `MATCH AGAINST` ሞዱል።
- `oracle`: `NVL`፣ `DECODE`፣ `TO_CHAR`፣ የቀን እና የመደበኛ አገላለጽ ቅርንጫፎችን ጨምሮ ለOracle የተለዩ ተግባራት።

እያንዳንዱ የላይኛው ደረጃ ክሬት በእውነት የሚገመግማቸውን ዲያሌክቶች ብቻ ያስችላል፤ ስለዚህ የValkey እና የቁጥጥር-ፕሌን ግንባታዎች የSQL ዲያሌክት አገላለጾችን አይሰሩም።

## መገቢያዎች

- `ExprIr`, `ExprId`, `ExprNode`: ኖዶችና አርጉመንቶች በሁለት የተለያዩ ስላይሶች ውስጥ የሚቀመጡበት ጠፍጣፋ የአገላለጽ ዛፍ፤ `'static const` ቋሚዎችን እና በማታተም ጊዜ ማጣፍጥን ይደግፋል።
- `EvalCtx`, `eval_row`: በቋሚ የስታክ ፍሬም ላይ በድጋሚ የሚከናወን የአንድ ረድፍ ግምገማ፤ ስሌቶችና ንጽጽሮች ምንም አሎኬሽን አያደርጉም።
- `eval_batch`, `eval_batch_project`: የኮሎም ማይክሮ-ባች ግምገማ፤ ማጣሪያ እና የ`int4` ስሌት ፕሮጀክሽኖች SIMDን ይጠቀማሉ፣ `SelVec`ን ያዘምናሉ፣ እንዲሁም ከአንድ ረድፍ ግምገማ ጋር የሚስማሙ ውጤቶችን ያመነጫሉ።
- `can_cast`, `type_class`: በማታተም ጊዜ የሚሰራ የማስተላለፍ ማትሪክስ፤ ገለልጤ፣ የማመዳደብ እና ግልጽ ማስተላለፎችን ይለያያል።
- `FuncId`, `FUNC_BY_NAME`: `phf` ፍጹም ሃሽንግን የሚጠቀም የመገኛ ፈንክሽን መዝገብ።
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: የTiKV ፑሽዳውን ስርዓተ-ትርጕም ወሳኝ፤ በ`ExprIr` ውስጥ ለሚገኙ የጋራ ንዑስ አገላለጾች በ`O(V + E)` ውስንነት ሜሞይዝድ ሆኖ ይቀመጣል።
- `SchemaHint`, `ColumnHint`: ለኮሎሞች እና ለመለኪያዎች የቋሚ ዓይነት፣ የ`numeric` ትክክለኛነት እና የጽሑፍ ኮሌሽን መረጃ።

## የመገኛ ፈንክሽኖች

- ጽሑፎች: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; የንዑስ ሕረት ፍለጋ በ`memchr::memmem` ይደገፋል።
- ጥብቅ ግራፎች፦ በተጠቃሚ የተገለጹ የregex ኦፐሬተሮች እና `regexp_*` ፈንክሽኖች ብቻ `regex` እና `fancy-regex`ን ይጠቀማሉ።
- ጊዜ እና UUID፦ `now`፣ `date_trunc`፣ `extract`፣ `age`፣ `timezone`፣ እንዲሁም `uuidv4` እና `uuidv7`።
- JSONB፦ ከ`->`፣ `->>`፣ `#>`፣ `#>>`፣ `@>` እና `?` ጋር ሚዛም ያላቸው ፈንክሽኖች፣ በ`sonic-rs` የተደገፉ።
- ሒሳብ እና ሃሽፎ፦ `abs`፣ `ceil`፣ `floor`፣ `round`፣ `sqrt`፣ `power`፣ `crc32` እና ሌሎችም።
- ቫክተሮች፦ `vec_l1_distance`፣ `vec_l2_distance`፣ `vec_cosine_distance`፣ `vec_negative_inner_product`፣ `vec_l2_norm`፣ `vec_dims`፤ ማይክሮ-ኬርነሉ ከTiKV `VectorFloat32` ጋር ወጥ ነው።
- ለተስፋፉ ኢንቲጀሮች (`i8` እስከ `u128`) የኦቨርፍሎ እና በዜሮ ማካፈል ምርመራዎች ወደ `anydb_int` ይተላለፋሉ።

## TiKV ፑሽዳውን

- `ExactPushable`፦ ሜኒንግሴታቸው ሙሉ በሙሉ ከTiKV ጋር እኩል የሆኑ ኦፐሬተሮች፣ ሦስት-እሴት ሎጂክ፣ `IS NULL`፣ የኢንቲጀር እና የቋሚ ርዝመት ባይነሪ ንጽጽሮች፣ `vec_l2_norm` እና `vec_dims`ን ጨምሮ።
- `GuardPushable`: የሚገፋ የሚችለው የስራ አፈጻጸም ንብርብሩ የሚፈለጉትን ሁኔታዎች ከረጋገጠ በኋላ ብቻ ነው። የወፍራም ቁጥር ኦፐሬተሮች ኦፔራንዶቹና ውጤቶቹ ወሰን ያላቸው እንዲሆኑ ይፈልጋሉ፤ የሙሉ ቁጥር ክፍፍል ዜሮ ያልሆነ ከፋይ እና ከመጠን የማይበልጥ ድርሻ ይፈልጋል፤ የቬክተር-ርቀት ኦፐሬተሮች የ`f32` መዋሃዱ ከመጠን እንዳይበልጥ ይፈልጋሉ፤ የኮሳይን ርቀትም ከዚህ በተጨማሪ ዜሮ ያልሆኑ ቬክተሮችን ይፈልጋል፤ `numeric` ከ38 ምልክቶች የማይበልጥ ትክክለኛነት ይፈልጋል።
- `LocalOnly`: ከTiKV ጋር ወጥነታቸውን ማቆየት የማይቻሉ ኦፐሬተሮች፣ ለምሳሌ ከወፍራም ወደ ሙሉ ቁጥር መለወጥ፣ ወሰን የሌላቸው ወይም ከ38 ምልክቶች በላይ ያላቸው `numeric` እሴቶች፣ regex `~`/`~*`፣ ከ-C ያልሆኑ ኮሌሽኖች፣ `JSONB` እና `INET`፣ እንዲሁም `Int128`/`Uint128`/`Uuid` ሊተራሮች እና TiPB ኮምፓይለር ሊያመነጨው የማይችላቸው የላልተተኩ መለኪያዎች ያካትታሉ።

## ሜካኒክስ

- ሦስት-እሴት ሎጂክ፦ `AND` እና `OR` ክፉ ሁኔታ ሲፈጸም ያቆማሉ፤ `NOT`፣ `IS [NOT] DISTINCT FROM`፣ `CASE`፣ `COALESCE` እና `NULLIF` የPostgreSQLን ሜካኒክስ ይከተላሉ።
- ከመጠን መበልጠት `22003`ን ይመልሳል፤ በዜሮ መክፈል `22012`ን ይመልሳል።
- የባች ማጣሪያ ውጤቱ `TRUE` የሆኑትን ረድፎች ብቻ ይጠብቃል፤ ከቀድሞ የነበረ የምርጫ ቬክተር ጋር በቢት ደረጃ መገናኛ ያደርጋል።
