# anydb_expr

anydb-ৰ শুদ্ধ-গণনা স্কেলাৰ এক্সপ্ৰেছন কাৰ্নেল।

অভিব্যক্তিসমূহ `ExprIr`-ৰ সমতল স্লাইচ হিচাপে কম্পাইল কৰা হয়; একে মধ্যৱৰ্তী উপস্থাপনে শূন্য-বণ্টনীয় এক-শাৰী মূল্যায়ন আৰু `fearless_simd`-ভিত্তিক স্তম্ভীয় সূক্ষ্ম-বেচ মূল্যায়ন—দুয়োটাকে চালিত কৰে। অন্তৰ্নিহিত ফাংচনসমূহে সাধাৰণ PostgreSQL 19 স্কেলাৰ, সম্প্ৰসাৰিত পূৰ্ণসংখ্যা আৰু JSONB অন্তৰ্ভুক্ত কৰে।

ই পাৰ্সাৰ, ক্যাটালগ বা ষ্ট'ৰেজ ইঞ্জিনৰ ওপৰত নিৰ্ভৰ নকৰে আৰু ডাটাবেছ সংযোগবিহীনভাৱে অফলাইনত চলিব পাৰে।

## ব্যৱহাৰ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ধ্ৰুৱক অভিব্যক্তি: 2 + 3, প্ৰত্যক্ষেই কেৱল-পঢ়া খণ্ডত স্থায়ী হয়।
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

// ধ্ৰুৱক ফ'ল্ডিং কম্পাইল সময়তে সম্পন্ন হয়।
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// একক-শাৰী মূল্যায়ন: কলামাৰ মানসমূহ মূল্যায়ন পৰিৱেশে যোগান ধৰে।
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

// স্তম্ভীয় মূল্যায়ন: একে মধ্যৱৰ্তী উপস্থাপনে সূক্ষ্ম-বেচসমূহ ফিল্টাৰ কৰি চয়ন ভেক্টৰ আপডেট কৰে।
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

সম্পূৰ্ণ উদাহৰণৰ বাবে `examples/expr.rs` চাওক।

## বৈশিষ্ট্যসমূহ

ডিফল্টত কোনো ডায়ালেক্ট বৈশিষ্ট্য সক্ৰিয় নহয়; কেৱল ডায়ালেক্ট-নিৰপেক্ষ স্কেলাৰ কৰ্নেল আৰু PostgreSQL অৰ্থবিজ্ঞানহে কম্পাইল কৰা হয়।

- `pg`: PostgreSQL অৰ্থবিজ্ঞান আৰু পুশডাউন নিৰ্ণয়।
- `mariadb`: MariaDB গণিত, `ENUM`/`SET`, `YEAR`, ভেক্টৰ-টেক্সট ৰূপান্তৰ, JSON আৰু `MATCH AGAINST` মডিউল।
- `oracle`: Oracle-বিশেষ ফাংচন, য'ত `NVL`, `DECODE`, `TO_CHAR`, তাৰিখ আৰু ৰেগুলাৰ এক্সপ্ৰেছন শাখা অন্তৰ্ভুক্ত।

প্ৰতিটো আপষ্ট্ৰীম ক্ৰেইটে কেৱল সেয়াই সক্ৰিয় কৰে যাৰ প্ৰকৃত মূল্যায়ন কৰে; সেয়েহে Valkey আৰু ক'ণ্ট্ৰ'ল প্লেন বিল্ডসমূহে SQL ডায়ালেক্ট অভিব্যক্তি কম্পাইল নকৰে।

## ইণ্টাৰফেচসমূহ

- `ExprIr`, `ExprId`, `ExprNode`: এক সমতল অভিব্যক্তি-বৃক্ষ, য'ত ন'ড আৰু পেৰামিটাৰ দুটা পৃথক স্লাইচত সঞ্চিত থাকে; ই `'static const` ধ্ৰুৱক আৰু কম্পাইল-সময়ৰ ফ'ল্ডিং সমৰ্থন কৰে।
- `EvalCtx`, `eval_row`: স্থিৰ ষ্টেক ফ্ৰেমত পুনৰাবৃত্তিমূলকভাৱে নিৰ্বাহ হোৱা এক-শাৰী মূল্যায়ন; অংকগণিত আৰু তুলনা অপাৰেচনে কোনো মেমৰি বণ্টন নকৰে।
- `eval_batch`, `eval_batch_project`: স্তম্ভীয় সূক্ষ্ম-বেচ মূল্যায়ন; ফিল্টাৰিং আৰু `int4` অংকগণিত প্ৰজেকচনে SIMD ব্যৱহাৰ কৰি `SelVec` আপডেট কৰে আৰু এক-শাৰী মূল্যায়নৰ সৈতে সামঞ্জস্যপূৰ্ণ ফলাফল উৎপন্ন কৰে।
- `can_cast`, `type_class`: ইম্প্লিচিট ৰূপান্তৰ, অ্যাসাইনমেণ্ট ৰূপান্তৰ আৰু এক্সপ্লিচিট ৰূপান্তৰ পৃথক কৰিবলৈ ব্যৱহৃত কম্পাইল-সময়ৰ ৰূপান্তৰ মেট্ৰিক্স।
- `FuncId`, `FUNC_BY_NAME`: `phf` পাৰফেক্ট হেছ ব্যৱহাৰ কৰা অন্তৰ্নিহিত ফাংচন ৰেজিষ্ট্ৰি।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV পুশডাউন অৰ্থবিজ্ঞানৰ নিৰ্ণায়কসমূহ; `ExprIr`-ৰ সাধাৰণ উপ-অভিব্যক্তিসমূহৰ বাবে মেম'ৰাইজ কৰে, জটিলতা `O(V + E)`।
- `SchemaHint`, `ColumnHint`: স্তম্ভ আৰু পেৰামিটাৰৰ ষ্টেটিক টাইপ, `numeric`-ৰ প্ৰিচিজন আৰু টেক্সট ক'ৰ'সনিয়ন নিয়ম।

## অন্তৰ্নিহিত ফাংচনসমূহ

- ষ্ট্ৰিং: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; উপ-ষ্ট্ৰিং অনুসন্ধান `memchr::memmem`-ৰ সহায়ত সম্পন্ন হয়।
- ৰেগুলাৰ এক্সপ্ৰেছন: কেৱল ব্যৱহাৰকাৰী-নিৰ্ধাৰিত regex অপাৰেটৰ আৰু `regexp_*` ফাংচনেই `regex` আৰু `fancy-regex` ব্যৱহাৰ কৰে।
- সময় আৰু UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, লগতে `uuidv4` আৰু `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>` আৰু `?`-ৰ সৈতে সংশ্লিষ্ট ফাংচন; `sonic-rs`-ৰ সহায়ত সম্পন্ন হয়।
- গণিত আৰু হেছ: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` আদি।
- ভেক্টৰ: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; সূক্ষ্ম-কৰ্নেলটো TiKV-ৰ `VectorFloat32`-ৰ সৈতে সামঞ্জস্যপূৰ্ণ।
- `i8`-ৰ পৰা `u128`-লৈকে সম্প্ৰসাৰিত পূৰ্ণসংখ্যাৰ অভিয়াৰ আৰু শূন্যৰে ভাগৰ পৰীক্ষা `anydb_int`-লৈ অৰ্পণ কৰা হয়।

## TiKV পুশডাউন

- `ExactPushable`: TiKV-ৰ সৈতে সম্পূৰ্ণ অৰ্থগতভাৱে সমতুল্য অপাৰেটৰসমূহ; য'ত ত্ৰিমূল্যযুক্ত যুক্তি, `IS NULL`, পূৰ্ণসংখ্যা আৰু স্থিৰ-দৈৰ্ঘ্যৰ বাইনাৰি তুলনা, `vec_l2_norm` আৰু `vec_dims` অন্তৰ্ভুক্ত।
- `GuardPushable`: কেৱল নিৰ্বাহ স্তৰে প্ৰয়োজনীয় চৰ্তসমূহ পূৰণ হোৱা বুলি প্ৰমাণ কৰাৰ পিছতহে পুশডাউন কৰিব পাৰি। ফ্ল'ট অপাৰেটৰৰ বাবে অপাৰেণ্ড আৰু ফলাফল—দুয়োটাই সসীম হ'ব লাগিব; পূৰ্ণসংখ্যা ভাগৰ বাবে হৰ শূন্য নহ'ব লাগিব আৰু ভাগফল অভিয়াৰ নহ'ব লাগিব; ভেক্টৰ দূৰত্ব অপাৰেটৰৰ বাবে `f32` সঞ্চয় অভিয়াৰ নহ'ব লাগিব; কোসাইন দূৰত্বৰ বাবে ভেক্টৰটো অশূন্যো হ'ব লাগিব; `numeric`-ৰ প্ৰিচিজন 38 বিটতকৈ অধিক নহ'ব লাগিব।
- `LocalOnly`: TiKV-ৰ সৈতে অৰ্থগত সামঞ্জস্য বজাই ৰাখিব নোৱাৰা অপাৰেটৰসমূহ; যেনে ফ্ল'টক পূৰ্ণসংখ্যালৈ ৰূপান্তৰ, সীমাহীন বা 38 বিটতকৈ অধিক `numeric` মান, ৰেগুলাৰ এক্সপ্ৰেছন `~`/`~*`, C-বাহিৰৰ ক'ৰ'সনিয়ন নিয়ম, `JSONB` আৰু `INET`, লগতে TiPB কম্পাইলাৰে উৎপন্ন কৰিব নোৱাৰা `Int128`/`Uint128`/`Uuid` লিটাৰেল আৰু অপ্ৰতিস্থাপিত পেৰামিটাৰ।

## অৰ্থতত্ত্ব

- ত্ৰিমূল্যযুক্ত যুক্তি: `AND` আৰু `OR`-এ শ্বৰ্ট-চাৰ্চিট মূল্যায়ন সমৰ্থন কৰে; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` আৰু `NULLIF`-এ PostgreSQL অৰ্থবিজ্ঞান অনুসৰণ কৰে।
- অভিয়াৰে `22003` ঘূৰাই দিয়ে; শূন্যৰে ভাগে `22012` ঘূৰাই দিয়ে।
- বেচ ফিল্টাৰিংয়ে কেৱল ফলাফল `TRUE` হোৱা শাৰীবোৰ ৰাখে; পূৰ্বৰুচ্চ চয়ন ভেক্টৰসমূহৰ সৈতে বিট-উইজ আণ্ড অপাৰেচন সম্পন্ন কৰা হয়।
