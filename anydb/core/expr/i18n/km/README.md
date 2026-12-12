# anydb_expr

ណាវ៉ែលកន្សោមស្កាលែរគណនាសុទ្ធសេររបស់ anydb។

កន្សោមត្រូវបានរួបញ្ជូនទៅជាស្លាកស្តើង `ExprIr` ដែល IR តែមួយជំរុញទាំងការវាយតម្លៃជួរតែមួយដោយមិនបង្កើតកន្លែងស្តុក និងការវាយតម្លៃមីក្រូ-កញ្ចប់ជួរដោយផ្អែកលើ `fearless_simd`។ អនុគមន៍ស្ថិតក្នុងរូបភាពគ្របដណ្តប់ស្កាលែរដែលប្រើជាទូទៅក្នុង PostgreSQL 19 ចំនួនពញ្ញិតពង្រីក និង JSONB។

មិនពឹងផ្អែកលើកម្មវិធីបកស្រាយ កាតាលុក និងម៉ាស៊ីនផ្ទុកទិន្នន័យ អាចដំណើរការដោយអ៊ីនធឺណិតដោយគ្មានការភ្ជាប់មូលទិន្នន័យ។

## ការប្រើប្រាស់

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// កន្សោមថេរ៖ 2 + 3 កំពុងបង់ផ្ទាល់ក្នុងកំណត់បង់តែអាន។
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

// ការប្រមូលផ្តុំថេរត្រូវបានបំរេញក្នុងពេលរួបញ្ជូន។
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// ការវាយតម្លៃជួរតែមួយ៖ តម្លៃជួរត្រូវបានផ្តល់ដោយបរិបទវាយតម្លៃ។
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

// ការវាយតម្លៃជួរ៖ IR តែមួយជ្រើសកម្រាលមីក្រូ-កញ្ចប់ និងធ្វើកំណែតវ៉ិចទ័រជ្រើស។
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

ឧទាហរណ៍ពេញលេញ មើល `examples/expr.rs`។

## លក្ខណៈ

ដោយលំនាំលើ មិនបើកលក្ខណៈសេមាធិអ្វីទាំងអស់ រួបញ្ជូនតែណាវ៉ែលស្កាលែរមិនពាក់ព័ន្ធនឹងសេមាធិ និងវិជ្ជមាន PostgreSQL ប៉ុណ្ណោះ។

- `pg`៖ វិជ្ជមាន PostgreSQL និងការកំណត់រុញចុះ។
- `mariadb`៖ គណិតវិទ្យា MariaDB `ENUM`/`SET` `YEAR` បម្លែងអត្ថបទវ៉ិចទ័រ JSON និងមោឌុល `MATCH AGAINST`។
- `oracle`៖ អនុគមន៍ជាក់លាក់របស់ Oracle រួមទាំង `NVL` `DECODE` `TO_CHAR` ខ្សែកថ្ងៃ និងខ្សែក regex។

មោឌុល crate ស្ថិតកម្រិតខ្ពស់គ្រប់ក្រុម បើកតែសេមាធិដែលវាវាយតម្លៃជាក់ស្តែង ដូច្នេះការសាងសង់ Valkey និងផ្ទៃគ្រប់គ្រងមិនរួបញ្ជូនកន្សោម SQL សេមាធិទេ។

## API

- `ExprIr` `ExprId` `ExprNode`៖ ដើមកន្សោមស្តើង ថ្នាំង និងប៉ារ៉ាម៉ែត្ររក្សាទុកដាច់ពីគ្នាជាស្លាកពីរ គាំទ្រថេរ `'static const` និងការប្រមូលផ្តុំក្នុងពេលរួបញ្ជូន។
- `EvalCtx` `eval_row`៖ ការវាយតម្លៃជួរតែមួយ ប្រើក្របខ័ណ្ឌស្តាគ (stack frame) ថេរដើម្បីដំណើរការជាលំដាប់ គណិតវិទ្យា និងការប្រៀបធៀបមិនបង្កើតកន្លែងស្តុកទេ។
- `eval_batch` `eval_batch_project`៖ ការវាយតម្លៃមីក្រូ-កញ្ចប់ជួរ ការជ្រើស និងគណិតវិទ្យា `int4` ពន្យល់ចេញដើរតាម SIMD ធ្វើកំណែត `SelVec` លទ្ធផលដូចការវាយតម្លៃជួរតែមួយ។
- `can_cast` `type_class`៖ ម៉ាទ្រីសបម្លែងក្នុងពេលរួបញ្ជូន បែងចែកព្យជិត ការបង្ក់ និងច្បាស់លាស់។
- `FuncId` `FUNC_BY_NAME`៖ កម្មវិធីរាយឈ្មោះអនុគមន៍ស្ថិតក្នុងរូបភាពដោយការរំបុះ (hash) ល្អឥតខ្ចោះ `phf`។
- `is_tikv_pushable` `TiKvPushdownPolicy` `PushdownGuard`៖ ការកំណត់វិជ្ជមានរុញចុះ TiKV គ្រុបតុក្ខ៍កត្តាជួរកន្សោមរួមតាម `ExprIr` កម្រិតសម្រាបសម្រែ `O(V + E)`។
- `SchemaHint` `ColumnHint`៖ ប្រភេទថេរជួរ និងប៉ារ៉ាម៉ែត្រ ភាពត្រឹមត្រូវ `numeric` និងច្បាប់រៀបលេខអក្សរ។

## អនុគមន៍ស្ថិតក្នុងរូបភាព

- ខ្សែអក្សរ៖ `lower` `upper` `casefold` `length` `substr` `strpos` `replace` `split_part` `like` `ilike` `format` ស្វែងរកខ្សែរងផ្អែកលើ `memchr::memmem`។
- ក្តារក្តី (regex)៖ តែត្រឹមតែអ្នកប្រើប្រាស់អ៊ុប្រេទ័រ regex និងអនុគមន៍ `regexp_*` ប្រើ `regex` និង `fancy-regex` ប៉ុណ្ណោះ។
- ពេលវេលា និង UUID៖ `now` `date_trunc` `extract` `age` `timezone` ព្រមទាំង `uuidv4` `uuidv7`។
- JSONB៖ អនុគមន៍ដែលត្រូវនឹង `->` `->>` `#>` `#>>` `@>` `?` ផ្អែកលើ `sonic-rs`។
- គណិតវិទ្យា និង hash៖ `abs` `ceil` `floor` `round` `sqrt` `power` `crc32` ជាដើម។
- វ៉ិចទ័រ៖ `vec_l1_distance` `vec_l2_distance` `vec_cosine_distance` `vec_negative_inner_product` `vec_l2_norm` `vec_dims` ណាវ៉ែលតូចមួយដូច TiKV `VectorFloat32`។
- ការពិនិត្យកើតឡើងលើ និងចែកនឹងសូន្យសម្រាប់ចំនួនពញ្ញិតពង្រីកពី `i8` ដល់ `u128` ត្រូវបានប្តូរជូន `anydb_int`។

## រុញចុះ TiKV

- `ExactPushable`៖ ហ្វឺនលូហ្គីកតម្លៃបី `IS NULL` ការប្រៀបធៀបចំនួនពញ្ញិត និងប៊ីនารีកំណត់វិមាត្រ អ៊ុប្រេទ័រដែលវិជ្ជមានស្មើគ្នាទាំងស្រុងដូច `vec_l2_norm` និង `vec_dims`។
- `GuardPushable`៖ ត្រូវការកម្រិតដំណើរការបង្ហាញលក្ខខណ្ឌមុនអាចរុញចុះបាន។ អ៊ុប្រេទ័រចំនួនរង្វង់តម្រូវឱ្យតម្លៃប្រើ និងលទ្ធផលមានដែន; ចែកចំនួនពញ្ញិតតម្រូវឱ្យចំណែកមិនសូន្យ និងផលមិនកើតឡើងលើ; ចម្ងាយវ៉ិចទ័រតម្រូវឱ្យកំណត់បូក `f32` មិនកើតឡើងលើ; ចម្ងាយកូសឺនតម្រូវឱ្យវ៉ិចទ័រមិនសូន្យ; `numeric` តម្រូវឱ្យភាពត្រឹមត្រូវមិនលើស 38។
- `LocalOnly`៖ អ៊ុប្រេទ័រដែលមិនអាចរក្សាស្រដៀងគ្នានឹង TiKV ដូចជា បម្លែងចំនួនរង្វង់ទៅចំនួនពញ្ញិត `numeric` គ្មានដែន ឬលើស 38 កន្សែង regex `~`/`~*` ច្បាប់រៀបលេខមិន C `JSONB` និង `INET` ព្រមទាំង literal `Int128`/`Uint128`/`Uuid` និងប៉ារ៉ាម៉ែត្រមិនជំនួសដែលកម្មវិធីរួបញ្ជូន TiPB មិនអាចបញ្ជាក់បាន។

## វិជ្ជមាន

- ហ្វឺនលូហ្គីកតម្លៃបី៖ `AND` `OR` កាត់ខ្លី; `NOT` `IS [NOT] DISTINCT FROM` `CASE` `COALESCE` `NULLIF` ដូច PostgreSQL។
- កើតឡើងលើត្រឡប់ `22003` ចែកនឹងសូន្យត្រឡប់ `22012`។
- ការជ្រើសកម្រាលក្នុងកញ្ចប់រក្សាតែជួរដែលលទ្ធផលជា `TRUE` វ៉ិចទ័រជ្រើសដែលមានរួចហើយយកអន្តរគមន៍ bit មួយ។
