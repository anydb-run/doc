# anydb_expr

anydb-এর বিশুদ্ধ গাণিতিক স্কেলার এক্সপ্রেশন কর্নেল।

এক্সপ্রেশনগুলো সমতল স্লাইস `ExprIr`-এ কম্পাইল হয়; একই IR একই সাথে শূন্য-অ্যালোকেশন এক-লাইন মূল্যায়ন এবং `fearless_simd`-ভিত্তিক কলাম-ভিত্তিক মাইক্রো-ব্যাচ মূল্যায়ন পরিচালনা করে। অন্তর্নিহিত ফাংশনগুলো PostgreSQL 19-এর সাধারণ স্কেলার, সম্প্রসারিত পূর্ণসংখ্যা এবং JSONB-কে অন্তর্ভুক্ত করে।

পার্সার, ক্যাটালগ বা স্টোরেজ ইঞ্জিনের ওপর নির্ভর করে না; ডেটাবেস সংযোগ ছাড়াই অফলাইনে চালানো যায়।

## ব্যবহার

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ধ্রুবক এক্সপ্রেশন: 2 + 3, সরাসরি রিড-ওনলি সেগমেন্টে স্থায়ীভাবে সংরক্ষিত।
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

// ধ্রুবক ফোল্ডিং কম্পাইল সময়েই সম্পন্ন হয়।
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// এক-লাইন মূল্যায়ন: কলামের মান মূল্যায়ন কনটেক্স্ট থেকে প্রদান করা হয়।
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

// কলাম-ভিত্তিক মূল্যায়ন: একই IR মাইক্রো-ব্যাচ ফিল্টার করে এবং সিলেকশন ভেক্টর আপডেট করে।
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

পূর্ণাঙ্গ উদাহরণের জন্য `examples/expr.rs` দেখুন।

## বৈশিষ্ট্য

ডিফল্টভাবে কোনো ডায়ালেক্ট বৈশিষ্ট্য সক্রিয় করা হয় না; শুধু ডায়ালেক্ট-নিরপেক্ষ স্কেলার কর্নেল এবং PostgreSQL সিমান্টিক্স কম্পাইল করা হয়।

- `pg`: PostgreSQL সিমান্টিক্স এবং পুশডাউন নির্ণয়।
- `mariadb`: MariaDB-এর আর্থমেটিক্স, `ENUM`/`SET`, `YEAR`, ভেক্টর-টেক্সট রূপান্তর, JSON এবং `MATCH AGAINST` মডিউল।
- `oracle`: Oracle-নির্দিষ্ট ফাংশন, যার মধ্যে রয়েছে `NVL`, `DECODE`, `TO_CHAR`, তারিখ এবং রেগুলার এক্সপ্রেশন শাখা।

প্রতিটি উচ্চস্তরের crate শুধু নিজে বাস্তবে মূল্যায়ন করা ডায়ালেক্টগুলোই সক্রিয় করে; ফলে Valkey এবং কন্ট্রোল প্লেন বিল্ডে SQL ডায়ালেক্ট এক্সপ্রেশন কম্পাইল করা হয় না।

## ইন্টারফেস

- `ExprIr`, `ExprId`, `ExprNode`: সমতল এক্সপ্রেশন ট্রি; নোড ও প্যারামিটার আলাদা দুটি স্লাইসে সংরক্ষিত, `'static const` ধ্রুবক এবং কম্পাইল-সময়ের ফোল্ডিং সমর্থন করে।
- `EvalCtx`, `eval_row`: এক-লাইন মূল্যায়ন; স্থির স্ট্যাক ফ্রেম ব্যবহার করে পুনরাবৃত্তিমূলক নির্বাহ, আর্থমেটিক্স ও তুলনায় কোনো অ্যালোকেশন হয় না।
- `eval_batch`, `eval_batch_project`: কলাম-ভিত্তিক মাইক্রো-ব্যাচ মূল্যায়ন; ফিল্টারিং এবং `int4` আর্থমেটিক্স প্রজেকশনে SIMD ব্যবহার করে, `SelVec` আপডেট করে এবং ফলাফল এক-লাইন মূল্যায়নের সঙ্গে সামঞ্জস্যপূর্ণ।
- `can_cast`, `type_class`: কম্পাইল-সময়ের রূপান্তর ম্যাট্রিক্স; ইমপ্লিসিট, অ্যাসাইনমেন্ট ও এক্সপ্লিসিট রূপান্তর আলাদা করে।
- `FuncId`, `FUNC_BY_NAME`: `phf`-এর পরিপূর্ণ হ্যাশযুক্ত অন্তর্নিহিত ফাংশন রেজিস্ট্রি।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV পুশডাউন সিমান্টিক্স নির্ণয়; `ExprIr`-এর কমন সাব-এক্সপ্রেশন মেমোরাইজ করে, জটিলতা `O(V + E)`।
- `SchemaHint`, `ColumnHint`: কলাম ও প্যারামিটারের স্থির টাইপ, `numeric`-এর প্রিসিশন এবং টেক্সট সর্টিং নিয়ম।

## অন্তর্নিহিত ফাংশন

- স্ট্রিং: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; সাবস্ট্রিং অনুসন্ধান `memchr::memmem`-এর ওপর ভিত্তি করে।
- রেগুলার এক্সপ্রেশন: শুধু ইউজার-ডেফাইন্ড রেগুলার অপারেটর এবং `regexp_*` ফাংশন `regex` ও `fancy-regex` ব্যবহার করে।
- সময় ও UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, এবং `uuidv4`, `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?`-এর সঙ্গে সংশ্লিষ্ট ফাংশন; `sonic-rs`-এর ওপর ভিত্তি করে।
- গণিত ও হ্যাশ: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ইত্যাদি।
- ভেক্টর: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; মাইক্রোকোর এবং TiKV-এর `VectorFloat32`-এর সঙ্গে সামঞ্জস্যপূর্ণ।
- `i8` থেকে `u128` পর্যন্ত সম্প্রসারিত পূর্ণসংখ্যার ওভারফ্লো ও শূন্য দ্বারা ভাগের পরীক্ষা `anydb_int`-এ ন্যস্ত।

## TiKV পুশডাউন

- `ExactPushable`: ত্রিমান তার্ক, `IS NULL`, পূর্ণসংখ্যা ও স্থির-দৈর্ঘ্যের বাইনারি তুলনা, `vec_l2_norm` ও `vec_dims`-এর মতো সম্পূর্ণ সমতুল্য সিমান্টিক্সবিশিষ্ট অপারেটর।
- `GuardPushable`: নির্বাহ স্তরে শর্ত প্রমাণের পরেই পুশডাউন করা যায়। ফ্লোটিং-পয়েন্ট অপারেটরের ক্ষেত্রে অপারেন্ড ও ফলাফল সসীম হতে হবে; পূর্ণসংখ্যা ভাগের ক্ষেত্রে ডিভিসর শূন্য নয় এবং ভাগফল ওভারফ্লো করবে না; ভেক্টর দূরত্বের ক্ষেত্রে `f32` অ্যাকুমুলেশন ওভারফ্লো করবে না; কোসাইন দূরত্বের ক্ষেত্রে অশূন্য ভেক্টরও প্রয়োজন; `numeric`-এর প্রিসিশন 38-এর বেশি হতে পারবে না।
- `LocalOnly`: ফ্লোটিং-পয়েন্টকে পূর্ণসংখ্যায় রূপান্তর, সীমাহীন বা 38 বিটের বেশি `numeric`, রেগুলার এক্সপ্রেশনের `~`/`~*`, C-স্টাইল ছাড়া সর্টিং নিয়ম, `JSONB` ও `INET`-এর মতো TiKV-এর সঙ্গে সামঞ্জস্য বজায় রাখা অসম্ভব অপারেটর, এবং TiPB কম্পাইলারে বাস্তবায়ন করা যায় না এমন `Int128`/`Uint128`/`Uuid` লিটারেল ও প্রতিস্থাপন না হওয়া প্যারামিটার।

## সিমান্টিক্স

- ত্রিমান তার্ক: `AND` ও `OR` শর্ট-সার্কিট করে; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` PostgreSQL-এর সঙ্গে সামঞ্জস্যপূর্ণ।
- ওভারফ্লো হলে `22003` এবং শূন্য দ্বারা ভাগ হলে `22012` ফেরত দেয়।
- ব্যাচ ফিল্টারিং শুধু ফলাফল `TRUE` হওয়া লাইনগুলো রাখে; বিদ্যমান সিলেকশন ভেক্টরগুলোর বিট-ভিত্তিক ইন্টারসেকশন নেওয়া হয়।
