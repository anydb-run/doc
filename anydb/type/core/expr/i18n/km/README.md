# anydb_expr

គ្រោងស្កាលែរកន្សោមពិគ្រាណសុទ្ធរបស់ anydb។

កន្សោមត្រូវបានកុំប៊ីលទៅជាស្លាយស្មត់នៃ `ExprIr`; តំណាងមធ្យមដូចគ្នានេះជំរុញទាំងការវាយតម្លៃមួយបន្ទាត់ដោយគ្មានការកក់ចំណាក់ស្ពុក និងការវាយតម្លៃមីក្រូបាច់បែបជួរដោយផ្អែកលើ `fearless_simd`។ អនុគមន៍ក្នុងស្រុកគ្របដណ្ដប់លើអនុគមន៍ស្កាលែរ PostgreSQL 19 ទូទៅ ចំនួនពេញពង្រីក និង JSONB។

វាមិនពឹងផ្អែកលើកម្មវិធីវិភាគ បញ្ជីឬម៉ាស៊ីនផ្ទុកទិន្នន័យទេ ហើយអាចដំណើរការក្រៅបណ្ដាញដោយគ្មានការតភ្ជាប់ទៅមូលដាតាបាន។

## របៀបប្រើ

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// កន្សោមថេរ៖ 2 + 3 ត្រូវបានរក្សាទុកដោយផ្ទាល់ក្នុងផ្នែកអានតែប៉ុណ្ណោះ។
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

// ការបត់ថេរត្រូវបានធ្វើឡើងនៅពេលកុំប៊ីល។
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// ការវាយតម្លៃមួយជួរ៖ តម្លៃជួរត្រូវបានផ្គត់ផ្គង់ដោយបរិបទវាយតម្លៃ។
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

// ការវាយតម្លៃបែបជួរ៖ តំណាងមធ្យមដូចគ្នាត្រូវបានប្រើដើម្បីត្រួតពិនិត្យមីក្រូបាច់ និងធ្វើបច្ចុប្បន្នភាពវ៉ិចទ័រជម្រើស។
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
បន្ថែមជួរឈរមួយទៅក្នុង batch ដោយប្រើ Datum::Null?;

កំណត់ filter ជា ExprIr ដែលបានបង្កើតពី node_li(FILTER_NODE_LI);
វាយតម្លៃ batch ដោយប្រើ filter, ExprId(2), batch ដែលអាចកែប្រែបាន និងអារេទទេ?;
ផ្ទៀងផ្ទាត់ថា អារេដែលបានប្រមូលពី batch.selected() ស្មើនឹង vec![1];
# Ok::<(), anydb_expr::Error>(())
```

ឧទាហរណ៍ពេញលេញ សូមមើល `examples/expr.rs`។

## លក្ខណៈពិសេស

ជាធម្មតា គ្មានលក្ខណៈពិសេសរបស់ឌីយ៉ាឡិចណាមួយត្រូវបានបើកឡើយ; មានតែខ្លោងទ្រុងស្កាលែរដែលមិនពឹងផ្អែកលើឌីយ៉ាឡិច និងសេម៉ង់ទិក PostgreSQL ប៉ុណ្ណោះដែលត្រូវបានកុំប៊ីល។

- `pg`៖ សេម៉ង់ទិក PostgreSQL និងការកំណត់សម្រាប់ការរុញចុះ។
- `mariadb`៖ គណិតវិទ្យា MariaDB, `ENUM`/`SET`, `YEAR`, ការបម្លែងអក្សរជាវ៉ិចទ័រ, JSON និងម៉ូឌុល `MATCH AGAINST`។
- `oracle`៖ អនុគមន៍ពិសេសរបស់ Oracle រួមមាន `NVL`, `DECODE`, `TO_CHAR`, ការបំបែកផ្នែកពាក់ព័ន្ធនឹងកាលបរិច្ឆេទ និងកន្សោមប្រកប។

crate ខាងលើនីមួយៗបើកតែឌីយ៉ាឡិចដែលខ្លួនពិតជាប្រើសម្រាប់វាយតម្លៃប៉ុណ្ណោះ; ដូច្នេះ Valkey និងការកសាងផ្នែកគ្រប់គ្រងមិនកុំប៊ីលកន្សោមឌីយ៉ាឡិច SQL ទេ។

## ចំណុចប្រទាក់

- `ExprIr`, `ExprId`, `ExprNode`៖ ដើមកន្សោមស្មត់មួយ ដែលថ្នាំង និងប៉ារ៉ាម៉ែត្រត្រូវបានរក្សាទុកក្នុងស្លាយពីរដាច់ដោយឡែកពីគ្នា ដោយគាំទ្រថេរ `'static const` និងការបត់នៅពេលកុំប៊ីល។
- `EvalCtx`, `eval_row`៖ ការវាយតម្លៃមួយបន្ទាត់ដែលដំណើរការជាបន្តបន្ទាប់លើស្តេកកំណត់ទំហំ; ប្រមាណវិធីគណិតវិទ្យា និងការប្រៀបធៀបមិនកក់ចំណាក់ស្ពុកទេ។
- `eval_batch`, `eval_batch_project`៖ ការវាយតម្លៃមីក្រូបាច់បែបជួរ; ការត្រួតពិនិត្យ និងការបញ្ចេញផលគណិតវិទ្យា `int4` ប្រើ SIMD ដើម្បីធ្វើបច្ចុប្បន្នភាព `SelVec` និងបង្កើតលទ្ធផលដែលស្របគ្នានឹងការវាយតម្លៃមួយបន្ទាត់។
- `can_cast`, `type_class`៖ ម៉ាទ្រីសបម្លែងនៅពេលកុំប៊ីលមួយ សម្រាប់បែងចែករវាងការបម្លែងដោយស្របតាមធម្មជាតិ ការបម្លែងដោយការប្រគល់ និងការបម្លែងដោយច្បាស់លាស់។
- `FuncId`, `FUNC_BY_NAME`៖ បញ្ជីកំណត់អនុគមន៍ក្នុងស្រុកដែលប្រើហាសឌីក្រាមល្អឥតខ្ចោះរបស់ `phf`។
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`៖ កម្មវិធីកំណត់សម្រាប់សេម៉ង់ទិករុញចុះរបស់ TiKV ដែលរក្សាទុកលទ្ធផលនៃកន្សោមរងរួមក្នុង `ExprIr` ដោយមានភាពស្មុគស្មាញ `O(V + E)`។
- `SchemaHint`, `ColumnHint`៖ ប្រភេទថេររបស់ជួរ និងប៉ារ៉ាម៉ែត្រ, ភាពជាក់លាក់របស់ `numeric` និងក្បួនសម្រាប់ការរៀបលំដាប់អក្សរ។

## មុខងារក្នុងតួ

- អក្សរ៖ `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; ការស្វែងរកអក្សររងត្រូវបានគាំទ្រដោយ `memchr::memmem`។
- កន្សោមប្រកប៖ មានតែប្រមាណវិធី regex ដែលអ្នកប្រើកំណត់ និងអនុគមន៍ `regexp_*` ប៉ុណ្ណោះដែលប្រើ `regex` និង `fancy-regex`។
- ពេលវេលា និង UUID៖ `now`, `date_trunc`, `extract`, `age`, `timezone` ព្រមទាំង `uuidv4` និង `uuidv7`។
- JSONB៖ អនុគមន៍ដែលត្រូវគ្នានឹង `->`, `->>`, `#>`, `#>>`, `@>` និង `?` ដែលត្រូវបានគាំទ្រដោយ `sonic-rs`។
- គណិតវិទ្យា និងហាស៖ `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` និងដទៃទៀត។
- វ៉ិចទ័រ៖ `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; មីក្រូខ្លោងទ្រុងនេះស្របគ្នានឹង `VectorFloat32` របស់ TiKV។
- ការត្រួតពិនិត្យលើការលន់ និងការចែកជាមួយសូន្យសម្រាប់ចំនួនពេញពង្រីក (`i8` ដល់ `u128`) ត្រូវបានប្រគល់ទៅ `anydb_int`។

## TiKV pushdown

- `ExactPushable`៖ ប្រមាណវិធីដែលមានសេម៉ង់ទិកស្របគ្នាទាំងស្រុងនឹង TiKV រួមមានតក្កវិជ្ជាតម្លៃបី, `IS NULL`, ការប្រៀបធៀបចំនួនពេញ និងប៊ីនារីទំហំថេរ, `vec_l2_norm` និង `vec_dims`។
- `GuardPushable`៖ អាចរុញចុះបានតែក្រោយពេលស្រទាប់ដំណើរការបញ្ជាក់ថា លក្ខខណ្ឌដែលត្រូវការត្រូវបានបំពេញប៉ុណ្ណោះ។ ប្រមាណវិធីភពរង់មានតម្រូវឱ្យទាំងអង្គប្រមាណ និងលទ្ធផលជាតម្លៃមានកម្មិត; ការចែកចំនួនពេញតម្រូវឱ្យចំនួនចែកមិនសូន្យ និងផលចែកមិនលន់; ប្រមាណវិធីចម្ងាយវ៉ិចទ័រតម្រូវឱ្យការបូក `f32` មិនលន់; ចម
- `LocalOnly`៖ អូប៉េរ៉ង់ដែលមិនអាចរក្សាសេម៉ានទិកដូច TiKV បាន ដូចជា ការបំប្លែង floating-point ទៅ integer តម្លៃ `numeric` គ្មានព្រំដែន ឬលើស 38 ខ្ទង់ regex `~`/`~*` លំដាប់មិនមែន C `JSONB` និង `INET` លើសពីនេះ TiPB compiler មិនអាច generate literal `Int128`/`Uint128`/`Uuid` និង parameter មិនបាន replace បាន។

## សេម៉ង់ទិក

- សេម៉ានទិកតម្លៃបី៖ `AND` និង `OR` គាំទ្រ short-circuit evaluation ចំណែក `NOT` ឯ `IS [NOT] DISTINCT FROM` ឯ `CASE` ឯ `COALESCE` និង `NULLIF` ប្រព្រឹត្តតាមសេម៉ានទិក PostgreSQL។
- Overflow ត្រឡប់ `22003` ការចែកនឹង 0 ត្រឡប់ `22012`។
- Batch filter រក្សាត្រឹមជួរដែលលទ្ធផលជា `TRUE` ប៉ុណ្ណោះ ចំណែក selection vector ដែលមានរួចហើយ នឹងធ្វើ bitwise AND។
