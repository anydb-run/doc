# anydb_expr

anydb-ৰ কেৱল গণনামূলক স্কেলাৰ এক্সপ্ৰেছন কাৰ্নেল।

এক্সপ্ৰেছনসমূহক সমতল স্লাইচ `ExprIr`-লৈ কম্পাইল কৰা হয়; একেটা IR-এ একে সময়তে শূন্য-বণ্টনীয় এক-লাইন মূল্যায়ন আৰু `fearless_simd`-ভিত্তিক কলামীয় মাইক্ৰ'বেচ মূল্যায়ন চলায়। অন্তৰ্নিহিত ফাংচনসমূহে PostgreSQL 19-ৰ সচৰাচৰ ব্যৱহৃত স্কেলাৰ, সম্প্ৰসাৰিত পূৰ্ণসংখ্যা আৰু JSONB-ক অন্তৰ্ভুক্ত কৰে।

পাৰ্সাৰ, ডাইৰেক্টৰি বা ষ্ট'ৰেজ ইঞ্জিনৰ ওপৰত নিৰ্ভৰ নকৰে; ডেটাবেছ সংযোগবিহীনভাৱে অফলাইনতো চলিব পাৰে।

## ব্যৱহাৰ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ধ্ৰুৱক এক্সপ্ৰেছন: 2 + 3, প্ৰত্যক্ষেই কেৱল-পঢ়া অংশত স্থায়ীভাৱে সংৰক্ষিত।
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

// এক-লাইন মূল্যায়ন: কলামৰ মানসমূহ মূল্যায়ন পৰিৱেশৰ পৰা প্ৰদান কৰা হয়।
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

// কলামীয় মূল্যায়ন: একেটা IR-এ মাইক্ৰ'বেচসমূহ ফিল্টাৰ কৰি চয়ন ভেক্টৰ আপডেট কৰে।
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

## বৈশিষ্ট্য

ডিফ'ল্টত কোনো ডায়ালেক্ট বৈশিষ্ট্য সক্ৰিয় নকৰা হয়; কেৱল ডায়ালেক্ট-নিৰপেক্ষ স্কেলাৰ কাৰ্নেল আৰু PostgreSQL অৰ্থবিজ্ঞান কম্পাইল কৰা হয়।

- `pg`: PostgreSQL অৰ্থবিজ্ঞান আৰু পুশডাউন নিৰ্ণয়।
- `mariadb`: MariaDB অংকগণিত, `ENUM`/`SET`, `YEAR`, ভেক্টৰ-টেক্সট ৰূপান্তৰ, JSON আৰু `MATCH AGAINST` মডিউল।
- `oracle`: Oracle-বিশেষ ফাংচন, যাৰ ভিতৰত `NVL`, `DECODE`, `TO_CHAR`, তাৰিখ আৰু ৰেগুলাৰ এক্সপ্ৰেছন শাখা অন্তৰ্ভুক্ত।

প্ৰতিটো উচ্চস্তৰৰ crate-এ কেৱল নিজে বাস্তৱত মূল্যায়ন কৰা ডায়ালেক্টহে সক্ৰিয় কৰে; সেয়ে Valkey আৰু কণ্ট্ৰ'ল প্লেন বিল্ডসমূহে SQL ডায়ালেক্ট এক্সপ্ৰেছন কম্পাইল নকৰে।

## ইণ্টাৰফেচ

- `ExprIr`, `ExprId`, `ExprNode`: সমতল এক্সপ্ৰেছন ট্ৰী; ন'ড আৰু পাৰামিটাৰ দুটা স্লাইচত পৃথকে সংৰক্ষিত হয়, আৰু `'static const` ধ্ৰুৱক তথা কম্পাইল-সময়ৰ ফ'ল্ডিংক সমৰ্থন কৰে।
- `EvalCtx`, `eval_row`: এক-লাইন মূল্যায়ন; স্থিৰ ষ্টেক ফ্ৰেম ব্যৱহাৰ কৰি পুনৰাবৃত্তিমূলকভাৱে নিৰ্বাহ কৰা হয়, আৰু অংকগণিত তথা তুলনাত কোনো বণ্টন নহয়।
- `eval_batch`, `eval_batch_project`: কলামীয় মাইক্ৰ'বেচ মূল্যায়ন; ফিল্টাৰিং আৰু `int4` অংকগণিত প্ৰজেক্চনে SIMD ব্যৱহাৰ কৰে, `SelVec` আপডেট কৰে, আৰু ফলাফল এক-লাইন মূল্যায়নৰ সৈতে একে।
- `can_cast`, `type_class`: কম্পাইল-সময়ৰ ৰূপান্তৰ মেট্ৰিক্স; অন্তৰ্নিহিত, অ্যাসাইনমেণ্ট আৰু প্ৰকাশ্য ৰূপান্তৰ পৃথক কৰে।
- `FuncId`, `FUNC_BY_NAME`: `phf` পৰিপূৰ্ণ হেছৰ অন্তৰ্নিহিত ফাংচন ৰেজিষ্ট্ৰি।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV পুশডাউন অৰ্থবিজ্ঞান নিৰ্ণয়; `ExprIr`-ৰ সাধাৰণ উপ-এক্সপ্ৰেছনসমূহ মেম'ৰাইজ কৰি জটিলতা `O(V + E)` ৰাখে।
- `SchemaHint`, `ColumnHint`: কলাম আৰু পাৰামিটাৰৰ স্থিৰ টাইপ, `numeric`-ৰ নিৰ্ভুলতা আৰু টেক্সট ক্ৰমবিন্যাস নিয়ম।

## অন্তৰ্নিহিত ফাংচন

- ষ্ট্ৰিং: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; উপ-ষ্ট্ৰিং অনুসন্ধান `memchr::memmem`-ৰ ওপৰত ভিত্তি কৰি হয়।
- ৰেগুলাৰ এক্সপ্ৰেছন: কেৱল ব্যৱহাৰকাৰীৰ ৰেগুলাৰ অপাৰেটৰ আৰু `regexp_*` ফাংচনে `regex` আৰু `fancy-regex` ব্যৱহাৰ কৰে।
- সময় আৰু UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, লগতে `uuidv4`, `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?`-ৰ সৈতে সংশ্লিষ্ট ফাংচন; `sonic-rs`-ৰ ওপৰত ভিত্তি কৰি নিৰ্মিত।
- গণিত আৰু হেছ: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` আদি।
- ভেক্টৰ: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; মাইক্ৰ'কৰ আৰু TiKV-ৰ `VectorFloat32`-ৰ সৈতে সামঞ্জস্যপূৰ্ণ।
- `i8`-ৰ পৰা `u128`-লৈ সম্প্ৰসাৰিত পূৰ্ণসংখ্যাৰ অভিয়ায় আৰু শূন্যৰে ভাগৰ পৰীক্ষা `anydb_int`-লৈ অৰ্পণ কৰা হয়।

## TiKV পুশডাউন

- `ExactPushable`: ত্ৰিমূল্যযুক্ত তৰ্ক, `IS NULL`, পূৰ্ণসংখ্যা আৰু নিৰ্দিষ্ট-দৈৰ্ঘ্যৰ বাইনাৰি তুলনা, `vec_l2_norm` আৰু `vec_dims` আদি অৰ্থবিজ্ঞানৰ সৈতে সম্পূৰ্ণ সমতুল্য অপাৰেটৰ।
- `GuardPushable`: নিৰ্বাহ স্তৰে চৰ্ত প্ৰমাণ কৰাৰ পিছতহে পুশডাউন কৰিব পাৰি। ফ্লোটিং-পইণ্ট অপাৰেটৰৰ ক্ষেত্ৰত অপাৰেণ্ড আৰু ফলাফল সসীম হ'ব লাগে; পূৰ্ণসংখ্যা ভাগৰ ক্ষেত্ৰত ভাজক শূন্য নহ'ব লাগে আৰু ভাগফল অভিয়ায় নকৰিব লাগে; ভেক্টৰ দূৰত্বৰ ক্ষেত্ৰত `f32` সংযোজন অভিয়ায় নকৰিব লাগে; কোসাইন দূৰত্বৰ ক্ষেত্ৰত অশূন্য ভেক্টৰো প্ৰয়োজন; `numeric`-ৰ নিৰ্ভুলতা 38-তকৈ বেছি নহ'ব লাগে।
- `LocalOnly`: ফ্লোটিং-পইণ্টক পূৰ্ণসংখ্যালৈ ৰূপান্তৰ, অসীম বা 38 বিটতকৈ বেছি `numeric`, ৰেগুলাৰ `~`/`~*`, C-বাহিৰৰ ক্ৰমবিন্যাস নিয়ম, `JSONB` আৰু `INET` আদি TiKV-ৰ সৈতে সামঞ্জস্য বজাই ৰাখিব নোৱাৰা অপাৰেটৰ; লগতে TiPB কম্পাইলাৰে বাস্তৱায়িত কৰিব নোৱাৰা `Int128`/`Uint128`/`Uuid` লিটেৰেল আৰু অপৰিবৰ্তিত পাৰামিটৰ।

## অৰ্থবিজ্ঞান

- ত্ৰিমূল্যযুক্ত তৰ্ক: `AND`, `OR`-ৰ শ্বৰ্ট-চাৰ্কিট; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` PostgreSQL-ৰ সৈতে একে।
- অভিয়ায় ঘটিলে `22003` আৰু শূন্যৰে ভাগ কৰিলে `22012` ঘূৰাই দিয়ে।
- বেচ ফিল্টাৰিংত কেৱল ফলাফল `TRUE` হোৱা শাৰীসমূহ ৰখা হয়; পূৰ্বৰে থকা চয়ন ভেক্টৰসমূহৰ বিট-উইজ ইণ্টাৰচেক্চন লোৱা হয়।
