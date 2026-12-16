# anydb_expr

anydb-এর বিশুদ্ধ-গণনাভিত্তিক স্কেলার এক্সপ্রেশন কর্নেল।

এক্সপ্রেশনগুলো `ExprIr`-এর একটি সমতল স্লাইসে কম্পাইল করা হয়; একই IR শূন্য-অ্যালোকেশন একক-সারি মূল্যায়ন এবং `fearless_simd`-ভিত্তিক কলামার মাইক্রো-ব্যাচ মূল্যায়ন—উভয়কেই পরিচালনা করে। অন্তর্নির্মিত ফাংশনগুলো সাধারণ PostgreSQL 19 স্কেলার, সম্প্রসারিত পূর্ণসংখ্যা এবং JSONB অন্তর্ভুক্ত করে।

এর কোনো পার্সার, ক্যাটালগ বা স্টোরেজ ইঞ্জিনের ওপর নির্ভরতা নেই, এবং এটি ডেটাবেস সংযোগ ছাড়াই অফলাইনে চলতে পারে।

## ব্যবহার

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// ধ্রুবক এক্সপ্রেশন: 2 + 3, যা সরাসরি রিড-ওনলি সেগমেন্টে অবস্থিত।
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

// একক-সারি মূল্যায়ন: কলামের মানগুলো মূল্যায়ন কনটেক্স্ট দ্বারা সরবরাহ করা হয়।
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

// কলামার মূল্যায়ন: একই IR একটি মাইক্রো-ব্যাচ ফিল্টার করে এবং সিলেকশন ভেক্টর আপডেট করে।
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

সম্পূর্ণ উদাহরণের জন্য `examples/expr.rs` দেখুন।

## বৈশিষ্ট্য

ডিফল্টভাবে কোনো ডায়ালেক্ট বৈশিষ্ট্য সক্রিয় নেই; শুধুমাত্র ডায়ালেক্ট-নিরপেক্ষ স্কেলার কর্নেল এবং PostgreSQL সিমান্টিক্স কম্পাইল করা হয়।

- `pg`: PostgreSQL সিমান্টিক্স এবং পুশডাউন নির্ধারণ।
- `mariadb`: MariaDB-এর অঙ্কগণিত, `ENUM`/`SET`, `YEAR`, ভেক্টর টেক্সট রূপান্তর, JSON এবং `MATCH AGAINST` মডিউল।
- `oracle`: Oracle-নির্দিষ্ট ফাংশন, যার মধ্যে রয়েছে `NVL`, `DECODE`, `TO_CHAR`, তারিখ এবং রেগুলার এক্সপ্রেশন-সংক্রান্ত শাখা।

প্রতিটি আপস্ট্রিম ক্রেট কেবল সেই ডায়ালেক্টগুলোই সক্রিয় করে যেগুলো সে প্রকৃতপক্ষে মূল্যায়ন করে; তাই Valkey এবং কন্ট্রোল-প্লেন বিল্ডগুলো SQL ডায়ালেক্ট এক্সপ্রেশন কম্পাইল করে না।

## ইন্টারফেস

- `ExprIr`, `ExprId`, `ExprNode`: একটি ফ্ল্যাট এক্সপ্রেশন ট্রি, যেখানে নোড এবং আর্গুমেন্ট দুটি পৃথক স্লাইসে সংরক্ষিত থাকে; এটি `'static const` কনস্ট্যান্ট এবং কম্পাইল-টাইম ফোল্ডিং সমর্থন করে।
- `EvalCtx`, `eval_row`: একটি নির্দিষ্ট স্ট্যাক ফ্রেমে পুনরাবৃত্তিমূলকভাবে নির্বাহিত একক-সারি মূল্যায়ন; আর্থেটিক এবং তুলনামূলক অপারেশনে কোনো অ্যালোকেশন ঘটে না।
- `eval_batch`, `eval_batch_project`: কলামভিত্তিক মাইক্রো-ব্যাচ মূল্যায়ন; ফিল্টারিং এবং `int4` আর্থেটিক প্রজেকশন SIMD ব্যবহার করে, `SelVec` আপডেট করে এবং একক-সারি মূল্যায়নের সঙ্গে সামঞ্জস্যপূর্ণ ফলাফল তৈরি করে।
- `can_cast`, `type_class`: একটি কম্পাইল-টাইম কাস্ট ম্যাট্রিক্স, যা ইমপ্লিসিট, অ্যাসাইনমেন্ট এবং এক্সপ্লিসিট কাস্ট পার্থক্য করে।
- `FuncId`, `FUNC_BY_NAME`: `phf` পারফেক্ট হ্যাশিং ব্যবহারকারী একটি বিল্ট-ইন ফাংশন রেজিস্ট্রি।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV পুশডাউন সেমান্টিক্স নির্ধারণ; এটি `ExprIr`-এর সাধারণ সাবএক্সপ্রেশনগুলোর ওপর মেমোইজড এবং এর কমপ্লেক্সিটি `O(V + E)`।
- `SchemaHint`, `ColumnHint`: কলাম এবং প্যারামিটারের জন্য স্থির টাইপ, `numeric` প্রিসিশন এবং টেক্সট কোলেশন।

## বিল্ট-ইন ফাংশন

- স্ট্রিং: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; সাবস্ট্রিং সার্চ `memchr::memmem` দ্বারা সমর্থিত।
- রেগুলার এক্সপ্রেশন: কেবল ইউজার-ডিফাইন্ড regex অপারেটর এবং `regexp_*` ফাংশনগুলো `regex` ও `fancy-regex` ব্যবহার করে।
- সময় এবং UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, সেইসঙ্গে `uuidv4` এবং `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, এবং `?`-এর সঙ্গে সামঞ্জস্যপূর্ণ ফাংশন, যেগুলো `sonic-rs` দ্বারা সমর্থিত।
- গণিত এবং হ্যাশিং: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, ইত্যাদি।
- ভেক্টর: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; মাইক্রো-কার্নেলটি TiKV-এর `VectorFloat32`-এর সঙ্গে সামঞ্জস্যপূর্ণ।
- সম্প্রসারিত পূর্ণসংখ্যার (`i8` থেকে `u128`) ওভারফ্লো এবং শূন্য দ্বারা ভাগের পরীক্ষা `anydb_int`-এ ন্যস্ত।

## TiKV পুশডাউন

- `ExactPushable`: এমন অপারেটর, যাদের সেমান্টিক্স TiKV-এর সঙ্গে পুরোপুরি সমতুল্য; এর মধ্যে রয়েছে থ্রি-ভ্যালুড লজিক, `IS NULL`, পূর্ণসংখ্যা এবং নির্দিষ্ট-দৈর্ঘ্যের বাইনারি তুলনা, `vec_l2_norm` এবং `vec_dims`।
- `GuardPushable`: নির্বাহ স্তর প্রয়োজনীয় শর্তাবলি প্রমাণ করার পরেই এটি পুশযোগ্য। ফ্লোটিং-পয়েন্ট অপারেটরগুলোর অপার্যান্ড ও ফলাফল সসীম হতে হবে; পূর্ণসংখ্যা ভাগের জন্য ভাজক শূন্য নয় এবং ভাগফল ওভারফ্লো না করে থাকতে হবে; ভেক্টর-দূরত্ব অপারেটরগুলোর জন্য `f32` সঞ্চয় ওভারফ্লো না করে থাকতে হবে; কোসাইন দূরত্বের জন্য অতিরিক্তভাবে শূন্য নয় এমন ভেক্টর প্রয়োজন; `numeric`-এর জন্য 38 অঙ্কের বেশি পরিশুদ্ধতা না থাকতে হবে।
- `LocalOnly`: এমন অপারেটর, যাগুলো TiKV-এর সঙ্গে সামঞ্জস্যপূর্ণ রাখা যায় না—যেমন ফ্লোট থেকে পূর্ণসংখ্যায় রূপান্তর, অসীম বা 38 অঙ্কের বেশি `numeric` মান, রেগুলার এক্সপ্রেশন `~`/`~*`, নন-C কোলেশন, `JSONB` এবং `INET`, এছাড়াও `Int128`/`Uint128`/`Uuid` লিটারেল এবং TiPB কম্পাইলার যা উৎপন্ন করতে পারে না এমন অপ্রতিস্থাপিত প্যারামিটার।

## সিমান্টিক্স

- ত্রিমূল্যবিশিষ্ট যুক্তি: `AND` ও `OR` শর্ট-সার্কিট করে; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` এবং `NULLIF` PostgreSQL-এর সিমান্টিক্স অনুসরণ করে।
- ওভারফ্লো হলে `22003` ফেরত দেয়; শূন্য দ্বারা ভাগ করলে `22012` ফেরত দেয়।
- ব্যাচ ফিল্টারিং শুধু সেই সারিগুলোই বজায় রাখে, যাদের ফলাফল `TRUE`; বিদ্যমান সিলেকশন ভেক্টরের সঙ্গে বিটভিত্তিক ইন্টারসেকশন করা হয়।
