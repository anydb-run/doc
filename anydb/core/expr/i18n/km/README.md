# anydb_expr

គ្រោងស្កាលែរកន្សោមពិគ្រាណសុទ្ធរបស់ anydb។

កន្សោមត្រូវបានកុំប៊ីលទៅជាស្លាយសរសៃរាបស្មើនៃ `ExprIr`; IR ដូចគ្នានេះបញ្ជាទាំងការវាយតម្លៃមួយជួរដែលមិនប្រើការកក់ចំណាំ ទាំងការវាយតម្លៃមីក្រូបាច់តាមជួរដោយផ្អែកលើ `fearless_simd`។ អនុគមន៍ក្នុងខ្លួនគ្របដណ្ដប់លើស្កាលែរ PostgreSQL 19 ដែលគេប្រើជាទូទៅ ចំនួនគត់ពង្រីក និង JSONB។

វាមិនពឹងផ្អែកលើកម្មវិធីវិភាគ កាតាឡុក ឬម៉ាស៊ីនផ្ទុកទិន្នន័យ ហើយអាចដំណើរការក្រៅបណ្ដាញដោយមិនត្រូវការការតភ្ជាប់មូលដ្ឋានទិន្នន័យ។

## ការប្រើប្រាស់

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// កន្សោមថេរ៖ 2 + 3 ស្ថិតផ្ទាល់ក្នុងផ្នែកអានតែមួយគត់។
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

// ការបត់ថេរត្រូវបានបញ្ចប់នៅពេលកុំប៊ីល។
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

// ការវាយតម្លៃតាមជួរ៖ IR ដូចគ្នានេះត្រួតពិនិត្យមីក្រូបាច់មួយ ហើយធ្វើបច្ចុប្បន្នភាពវ៉ិចទ័រជ្រើសរើស។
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

សូមមើល `examples/expr.rs` សម្រាប់ឧទាហរណ៍ពេញលេញ។

## លក្ខណៈពិសេស

តាមលំនាំដើម គ្មានលក្ខណៈពិសេសណាមួយសម្រាប់ dialect ត្រូវបានបើកដំណើរការទេ; មានតែស្នូល scalar ដែលមិនពឹងផ្អែកលើ dialect និងន័យវិជ្ជា PostgreSQL ប៉ុណ្ណោះដែលត្រូវបានកុំប៊ីល។

- `pg`: ន័យវិជ្ជា PostgreSQL និងការកំណត់ pushdown។
- `mariadb`: គណនារូបវិទ្យារបស់ MariaDB, `ENUM`/`SET`, `YEAR`, ការបម្លែងអត្ថបទវ៉ិចទ័រ, JSON និងម៉ូឌុល `MATCH AGAINST`។
- `oracle`: អនុគមន៍ជាពិសេសរបស់ Oracle រួមទាំង `NVL`, `DECODE`, `TO_CHAR`, ការបំបែកតាមកាលបរិច្ឆេទ និង regular-expression។

គ្រប់ crate ខាងលើអនុញ្ញាតតែ dialect ដែលវាពិតជាវាយតម្លៃប៉ុណ្ណោះ; ដូច្នេះការ build Valkey និង control-plane មិន compile កន្លែងសម្តី dialect SQL ទេ។

## ចំណុចប្រទាក់

- `ExprIr`, `ExprId`, `ExprNode`: ដើមឈើកន្លែងសម្តីរាបស្មើ ដែល node និង argument ត្រូវបានរក្សាទុកក្នុង slice ពីរដាច់ដោយឡែកពីគ្នា ដោយគាំទ្រ constant `'static const` និងការ fold នៅពេល compile។
- `EvalCtx`, `eval_row`: ការវាយតម្លៃមួយជួរដែលដំណើរការជាបន្តបន្ទាប់លើ stack frame ថេរ; ការគណិតវិទ្យា និងការប្រៀបធៀបមិនបង្កើត allocation ទេ។
- `eval_batch`, `eval_batch_project`: ការវាយតម្លៃ micro-batch បែប columnar; ការដោះ និង projection គណិតវិទ្យា `int4` ប្រើ SIMD ធ្វើបច្ចុប្បន្នភាព `SelVec` និងផលិតលទ្ធផលដែលស្របនឹងការវាយតម្លៃមួយជួរ។
- `can_cast`, `type_class`: matrix ការ cast នៅពេល compile ដែលបែងចែក cast ប្រភេទ implicit, assignment និង explicit។
- `FuncId`, `FUNC_BY_NAME`: បញ្ជីមុខងារក្នុងតួ ដែលប្រើ perfect hashing `phf`។
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: ការកំណត់ semantics របស់ TiKV pushdown ដែលត្រូវបាន memoize លើ subexpression រួមនៅក្នុង `ExprIr` ដោយមាន complexity `O(V + E)`។
- `SchemaHint`, `ColumnHint`: ប្រភេទ static, ភាពជាក់លាក់ `numeric` និង collation អក្សរសម្រាប់ column និង parameter។

## មុខងារក្នុងតួ

- អក្សរ: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; ការស្វែងរក substring គាំទ្រដោយ `memchr::memmem`។
- Regular expression: មានតែ operator regex ដែលអ្នកប្រើកំណត់ និងមុខងារ `regexp_*` ប៉ុណ្ណោះដែលប្រើ `regex` និង `fancy-regex`។
- ពេលវេលា និង UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` ព្រមទាំង `uuidv4` និង `uuidv7`។
- JSONB: មុខងារដែលត្រូវនឹង `->`, `->>`, `#>`, `#>>`, `@>`, និង `?` ដែលគាំទ្រដោយ `sonic-rs`។
- គណិតវិទ្យា និង hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` និងផ្សេងទៀត។
- វ៉ិចទ័រ: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; micro-kernel ស្របនឹង `VectorFloat32` របស់ TiKV។
- ការត្រួតពិនិត្យ overflow និងការចែកដោយសូន្យសម្រាប់ integer ពង្រីក (`i8` ដល់ `u128`) ត្រូវបានប្រគល់ទៅ `anydb_int`។

## TiKV pushdown

- `ExactPushable`: operator ដែល semantics របស់វាស្មើគ្នាទាំងស្រុងនឹង TiKV រួមមាន logic តម្លៃបី, `IS NULL`, ការប្រៀបធៀប integer និង binary ប្រវែងថេរ, `vec_l2_norm` និង `vec_dims`។
- អាចរុញបានតែក្រោយពីស្រទាប់ប្រតិបត្តិបង្ហាញថាលក្ខខណ្ឌចាំបាច់ត្រូវបានបំពេញប៉ុណ្ណោះ។ ប្រមាណវិធីចំនួនអណ្តែតតម្រូវឱ្យអង្គប្រតិបត្តិ និងលទ្ធផលមានតម្លៃកំណត់; ការចែកចំនួនគត់តម្រូវឱ្យចំនួនបែងចែកមិនសូន្យ និងភាគចែកមិនលើសដែនកំណត់; ប្រមាណវិធីគណនាចម្ងាយវ៉ិចទ័រតម្រូវឱ្យការបូកសរុប `f32` មិនលើសដែនកំណត់; ចម្ងាយកូស៊ីនបន្ថែមតម្រូវឱ្យវ៉ិចទ័រមិនសូន្យ; `numeric` តម្រូវឱ្យភាពជាក់លាក់មិនលើសពី 38 ខ្ទង់។
- ប្រមាណវិធីដែលមិនអាចរក្សាភាពស៊ីសង្វាក់គ្នាជាមួយ TiKV បាន ដូចជា ការបម្លែងចំនួនអណ្តែតទៅជាចំនួនគត់, តម្លៃ `numeric` គ្មានដែនកំណត់ ឬមានលើសពី 38 ខ្ទង់, កន្សោមរ៉េក្ស៊ី `~`/`~*`, ការរៀបចំតាមកូឡេស្យុងមិនមែន C, `JSONB` និង `INET`, ព្រមទាំងលីទែរ៉ាល់ `Int128`/`Uint128`/`Uuid` និងប៉ារ៉ាម៉ែត្រដែលមិនទាន់ត្រូវបានជំនួស ដែលកម្មវិធីចងក្រង TiPB មិនអាចបញ្ចេញបាន។

## សេម៉ង់ទិក

- តក្កវិជ្ជាតម្លៃបី៖ `AND` និង `OR` វាយតម្លៃបែបខ្លីសៀគ្វី; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` និង `NULLIF` អនុវត្តតាមសេម៉ង់ទិករបស់ PostgreSQL។
- ការលើសដែនត្រឡប់ `22003`; ការចែកដោយសូន្យត្រឡប់ `22012`។
- ការតម្រងជាក្រុមរក្សាទុកតែជួរដែលលទ្ធផលជា `TRUE` ប៉ុណ្ណោះ; វ៉ិចទ័រជ្រើសរើសដែលមានស្រាប់ត្រូវបានប្រសព្វគ្នាតាមប៊ីត។
