# anydb_expr

anydb-ৰ শুদ্ধ-গণনা স্কেলাৰ এক্সপ্ৰেছন কাৰ্নেল।

এক্সপ্ৰেছনসমূহক `ExprIr`-ৰ এক সমতল স্লাইচলৈ কম্পাইল কৰা হয়; একেটা IR-এ শূন্য-বণ্টনৰ একক-শাৰী মূল্যায়ন আৰু `fearless_simd`-ভিত্তিক কলামাৰ মাইক্ৰ'বেচ মূল্যায়ন—উভয়কে চালায়। অন্তৰ্নিহিত ফাংচনসমূহে সাধাৰণ PostgreSQL 19 স্কেলাৰ, সম্প্ৰসাৰিত পূৰ্ণসংখ্যা আৰু JSONB অন্তৰ্ভুক্ত কৰে।

ইয়াৰ parser, catalog বা storage engine-ৰ ওপৰত কোনো নিৰ্ভৰশীলতা নাই, আৰু ই ডেটাবেছ সংযোগবিহীন অৱস্থাতো চলিব পাৰে।

## ব্যৱহাৰ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ধ্ৰুৱক এক্সপ্ৰেছন: 2 + 3, পঢ়া-কেৱল ছেগমেণ্টত পোনপটীয়াকৈ থাকে।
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

// ধ্ৰুৱক ফ'ল্ডিং কম্পাইল সময়তেই সম্পূৰ্ণ হয়।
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

// কলামাৰ মূল্যায়ন: একেটা IR-এ এটা মাইক্ৰ'বেচক ফিল্টাৰ কৰি সিলেকচন ভেক্টৰ আপডেট কৰে।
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

ডিফ'ল্টভাৱে কোনো dialect বৈশিষ্ট্য সক্ৰিয় নহয়; কেৱল dialect-নিৰপেক্ষ স্কেলাৰ কাৰ্নেল আৰু PostgreSQL অৰ্থব্যৱস্থা কম্পাইল কৰা হয়।

- `pg`: PostgreSQL অৰ্থব্যৱস্থা আৰু pushdown নিৰ্ধাৰণ।
- `mariadb`: MariaDB অংকগণিত, `ENUM`/`SET`, `YEAR`, ভেক্টৰ টেক্সট ৰূপান্তৰ, JSON আৰু `MATCH AGAINST` মডিউল।
- `oracle`: Oracle-নিৰ্দিষ্ট ফাংচনসমূহ, যাৰ ভিতৰত `NVL`, `DECODE`, `TO_CHAR`, তাৰিখ আৰু regular-expression শাখাসমূহ অন্তৰ্ভুক্ত।

প্ৰতিটো আপষ্ট্ৰীম ক্ৰেইটে কেৱল সেইবোৰ ডায়ালেক্টহে সক্ৰিয় কৰে যিবোৰ ই প্ৰকৃততে মূল্যায়ন কৰে; সেয়েহে Valkey আৰু কণ্ট্ৰোল-প্লেন বিল্ডসমূহে SQL ডায়ালেক্ট এক্সপ্ৰেছন কম্পাইল নকৰে।

## ইণ্টাৰফেচসমূহ

- `ExprIr`, `ExprId`, `ExprNode`: এটা সমতল এক্সপ্ৰেছন ট্ৰী, য’ত ন’ড আৰু আৰ্গুমেণ্টসমূহ দুটা পৃথক স্লাইচত সঞ্চিত থাকে; ই `'static const` কনষ্টেণ্ট আৰু কম্পাইল-টাইম ফ’ল্ডিংক সমৰ্থন কৰে।
- `EvalCtx`, `eval_row`: এটা স্থিৰ ষ্টেক ফ্ৰেমত পুনৰাবৃত্তিমূলকভাৱে নিৰ্বাহ কৰা একক-শাৰী মূল্যায়ন; অংকগণিত আৰু তুলনাত কোনো এল’কেচন নকৰা হয়।
- `eval_batch`, `eval_batch_project`: কলামভিত্তিক মাইক্ৰ’-বেচ মূল্যায়ন; ফিল্টাৰিং আৰু `int4` অংকগণিত প্ৰজেক্শনে SIMD ব্যৱহাৰ কৰে, `SelVec` আপডেট কৰে আৰু একক-শাৰী মূল্যায়নৰ সৈতে সামঞ্জস্যপূৰ্ণ ফলাফল উৎপন্ন কৰে।
- `can_cast`, `type_class`: কম্পাইল-টাইম কাষ্ট মেট্ৰিক্স, যিয়ে ইম্প্লিচিট, এছাইনমেণ্ট আৰু এক্সপ্লিচিট কাষ্টসমূহ পৃথক কৰে।
- `FuncId`, `FUNC_BY_NAME`: `phf` পাৰফেক্ট হেছিং ব্যৱহাৰ কৰা এটা অন্তৰ্নিহিত ফাংচন ৰেজিষ্ট্ৰী।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV পুশডাউন ছেমেণ্টিক্স নিৰ্ধাৰণ, `ExprIr`-ৰ সাধাৰণ ছাবএক্সপ্ৰেছনসমূহৰ ওপৰত মেম’ইজ কৰা, জটিলতা `O(V + E)`।
- `SchemaHint`, `ColumnHint`: কলাম আৰু পেৰামিটাৰসমূহৰ বাবে স্থিৰ টাইপ, `numeric` প্ৰিচিজন আৰু টেক্সট ক’লেচন।

## অন্তৰ্নিহিত ফাংচনসমূহ

- ষ্ট্ৰিং: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; উপ-ষ্ট্ৰিং সন্ধান `memchr::memmem`-ৰ সহায়ত কাৰ্যকৰী।
- ৰেগুলাৰ এক্সপ্ৰেছন: কেৱল ব্যৱহাৰকাৰী-নিৰ্ধাৰিত regex অপাৰেটৰ আৰু `regexp_*` ফাংচনসমূহেই `regex` আৰু `fancy-regex` ব্যৱহাৰ কৰে।
- সময় আৰু UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, লগতে `uuidv4` আৰু `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, আৰু `?`-ৰ সৈতে সংশ্লিষ্ট ফাংচনসমূহ, `sonic-rs`-ৰ সহায়ত কাৰ্যকৰী।
- গণিত আৰু হেছিং: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, আৰু আনবোৰ।
- ভেক্টৰসমূহ: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; মাইক্ৰ’-কাৰ্নেলটো TiKV-ৰ `VectorFloat32`-ৰ সৈতে সামঞ্জস্যপূৰ্ণ।
- সম্প্ৰসাৰিত পূৰ্ণসংখ্যা (`i8`-ৰ পৰা `u128`-লৈ)ৰ অৱৰ্ফ্ল’ আৰু শূন্যৰে ভাগৰ পৰীক্ষা `anydb_int`-ল

## TiKV পুশডাউন

- `ExactPushable`: TiKV-ৰ সৈতে সম্পূৰ্ণৰূপে সমতুল্য অৰ্থবিজ্ঞান থকা অপাৰেটৰসমূহ, যাৰ ভিতৰত ত্ৰি-মুখী যুক্তি, `IS NULL`, পূৰ্ণসংখ্যা আৰু স্থিৰ-দৈৰ্ঘ্যৰ বাইনাৰি তুলনা, `vec_l2_norm`, আৰু `vec_dims` অন্তৰ্ভুক্ত।
- `GuardPushable`: নিৰ্বাহ স্তৰে প্ৰয়োজনীয় চৰ্তসমূহ প্ৰমাণ কৰাৰ পিছতহে পুশ কৰিব পৰা। ফ্লোটিং-পইণ্ট অপাৰেটৰসমূহে অপাৰেণ্ড আৰু ফলাফল সসীম হোৱাটো প্ৰয়োজন; পূৰ্ণসংখ্যা ভাগত শূন্য নহওঁতা ভাজক আৰু অৱৰ্ধিত নহোৱা ভাগফল প্ৰয়োজন; ভেক্টৰ-দূৰত্ব অপাৰেটৰসমূহে `f32` সঞ্চয় অৱৰ্ধিত নহোৱাটো প্ৰয়োজন; কোছাইন দূৰত্বে অতিৰিক্তভাৱে অশূন্য ভেক্টৰ প্ৰয়োজন; `numeric`-ত 38টা অংকতকৈ অধিক নিৰ্ভুলতা নথকাটো প্ৰয়োজন।
- `LocalOnly`: TiKV-ৰ সৈতে সামঞ্জস্য বজাই ৰাখিব নোৱাৰা অপাৰেটৰসমূহ, যেনে ফ্লোট-ৰ পৰা পূৰ্ণসংখ্যালৈ ৰূপান্তৰ, অসীম বা >38টা অংকৰ `numeric` মান, ৰেগেক্স `~`/`~*`, অ-C কোলেচন, `JSONB` আৰু `INET`, লগতে `Int128`/`Uint128`/`Uuid` লিটাৰেল আৰু TiPB কম্পাইলাৰে উৎপন্ন কৰিব নোৱাৰা অপ্ৰতিস্থাপিত পেৰামিটাৰ।

## অৰ্থতত্ত্ব

- ত্ৰিমূল্যযুক্ত যুক্তি: `AND` আৰু `OR` শ্বৰ্ট-চাৰ্কিট কৰে; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` আৰু `NULLIF`-এ PostgreSQL-ৰ অৰ্থতত্ত্ব অনুসৰণ কৰে।
- অৱৰ্ধনে `22003` ঘূৰাই দিয়ে; শূন্যৰে ভাগ কৰিলে `22012` ঘূৰাই দিয়ে।
- বেচ ফিল্টাৰিংয়ে কেৱল ফলাফল `TRUE` হোৱা শাৰীবোৰ ৰাখে; বিদ্যমান নিৰ্বাচন ভেক্টৰটোৰ সৈতে বিট-ভিত্তিক ইণ্টাৰসেকচন কৰা হয়।
