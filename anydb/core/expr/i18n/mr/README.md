# anydb_expr

anydb चे शुद्ध गणनात्मक स्केलर एक्सप्रेशन कर्नेल.

एक्सप्रेशन्सना सपाट स्लाइस `ExprIr` मध्ये कंपाइल केले जाते; तेच IR शून्य-अलोकेशन एक-पंक्ती मूल्यांकन आणि `fearless_simd` वर आधारित कॉलम-आधारित मायक्रो-बॅच मूल्यांकन दोन्ही चालवते. अंतर्निहित फंक्शन्समध्ये PostgreSQL 19 मधील वारंवार वापरले जाणारे स्केलर, विस्तारित पूर्णांक आणि JSONB यांचा समावेश आहे.

पार्सर, डायरेक्टरी किंवा स्टोरेज इंजिनवर अवलंबून नसल्यामुळे डेटाबेस कनेक्शनशिवाय ऑफलाइन चालवता येते.

## वापर

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// स्थिरांक एक्सप्रेशन: 2 + 3; थेट रीड-ओनली सेगमेंटमध्ये रेसिडेंट.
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

// स्थिरांक फोल्डिंग कंपाइल-टाइमवर पूर्ण होते.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// एक-पंक्ती मूल्यांकन: कॉलम मूल्ये मूल्यांकन कॉन्टेक्स्टद्वारे पुरवली जातात.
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

// कॉलम-आधारित मूल्यांकन: तेच IR मायक्रो-बॅच फिल्टर करते आणि सिलेक्शन व्हेक्टर अपडेट करते.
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

पूर्ण उदाहरणासाठी `examples/expr.rs` पाहा.

## वैशिष्ट्ये

डीफॉल्टनुसार कोणतेही डायलेक्ट वैशिष्ट्य सक्रिय केलेले नसते; केवळ डायलेक्टपासून स्वतंत्र स्केलर कर्नेल आणि PostgreSQL सिमॅन्टिक्स कंपाइल केली जातात.

- `pg`: PostgreSQL सिमॅन्टिक्स आणि पुशडाउन निर्णय.
- `mariadb`: MariaDB अंकगणित, `ENUM`/`SET`, `YEAR`, व्हेक्टर-टेक्स्ट रूपांतरणे, JSON आणि `MATCH AGAINST` मॉड्यूल.
- `oracle`: Oracle-विशिष्ट फंक्शन्स, ज्यात `NVL`, `DECODE`, `TO_CHAR`, तारीख आणि रेग्युलर एक्सप्रेशन ब्रांचिंग यांचा समावेश आहे.

प्रत्येक उच्च-स्तरीय crate केवळ स्वतः वापरत असलेले डायलेक्ट सक्रिय करते; त्यामुळे Valkey आणि कंट्रोल-प्लेन बिल्डमध्ये SQL डायलेक्ट एक्सप्रेशन्स कंपाइल केले जात नाहीत.

## इंटरफेस

- `ExprIr`, `ExprId`, `ExprNode`: सपाट एक्सप्रेशन ट्री; नोड्स आणि पॅरामीटर्स दोन स्लाइसमध्ये स्वतंत्र संग्रहित केले जातात, तसेच `'static const` स्थिरांक आणि कंपाइल-टाइम फोल्डिंगला समर्थन देते.
- `EvalCtx`, `eval_row`: एक-पंक्ती मूल्यांकन; स्थिर स्टॅक फ्रेम वापरून इटरेटिव्हपणे कार्यान्वित केले जाते आणि अंकगणित व तुलनांसाठी कोणतेही अलोकेशन होत नाही.
- `eval_batch`, `eval_batch_project`: कॉलम-आधारित मायक्रो-बॅच मूल्यांकन; फिल्टरिंग आणि `int4` अंकगणित प्रोजेक्शनसाठी SIMD वापरले जाते, `SelVec` अपडेट केले जाते आणि परिणाम एक-पंक्ती मूल्यांकनासारखेच असतात.
- `can_cast`, `type_class`: कंपाइल-टाइम रूपांतरण मॅट्रिक्स; अंतर्निहित, असाइनमेंट आणि स्पष्ट रूपांतरणे वेगळी केली जातात.
- `FuncId`, `FUNC_BY_NAME`: `phf` पर्फेक्ट हॅशिंगवर आधारित अंतर्निहित फंक्शन रजिस्ट्री.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV पुशडाउन सिमॅन्टिक्स निर्णय; `ExprIr` मधील सार्वजनिक सबएक्सप्रेशन्सचे मेमोइझेशन करून `O(V + E)` कॉम्प्लेक्सिटी साध्य केली जाते.
- `SchemaHint`, `ColumnHint`: कॉलम आणि पॅरामीटर्सचे स्थिर प्रकार, `numeric` अचूकता आणि टेक्स्ट कोलेशन नियम.

## अंतर्निहित फंक्शन्स

- स्ट्रिंग्स: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; सबस्ट्रिंग शोध `memchr::memmem` वर आधारित आहे.
- रेग्युलर एक्सप्रेशन्स: केवळ यूजर-डिफाइंड रेग्युलर ऑपरेटर्स आणि `regexp_*` फंक्शन्स `regex` व `fancy-regex` वापरतात.
- वेळ आणि UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, तसेच `uuidv4` आणि `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` यांना अनुरूप फंक्शन्स; `sonic-rs` वर आधारित.
- गणित आणि हॅशिंग: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` इत्यादी.
- व्हेक्टर्स: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; मायक्रोकोर TiKV च्या `VectorFloat32` शी सुसंगत आहे.
- `i8` ते `u128` पर्यंतच्या विस्तारित पूर्णांकांसाठी ओव्हरफ्लो आणि शून्याने भाग देण्याची तपासणी `anydb_int` कडे सोपवली जाते.

## TiKV पुशडाउन

- `ExactPushable`: त्रिमूल्य लॉजिक, `IS NULL`, पूर्णांक आणि निश्चित-लांबीच्या बाइनरी तुलना, `vec_l2_norm` आणि `vec_dims` यांसारखे सिमॅन्टिक्सदृष्ट्या पूर्णपणे समतुल्य ऑपरेटर्स.
- `GuardPushable`: पुशडाउन करण्यापूर्वी अंमलबजावणी-स्तरीय अटींचा पुरावा आवश्यक. फ्लोटिंग-पॉइंट ऑपरेटर्ससाठी ऑपरेंड्स आणि परिणाम मर्यादित असणे आवश्यक; पूर्णांक भागांकासाठी भाजक शून्य नसणे आणि भागाकार ओव्हरफ्लो न करणे आवश्यक; व्हेक्टर अंतरांसाठी `f32` अॅक्युम्युलेशन ओव्हरफ्लो न करणे आवश्यक; कोसाइन अंतरासाठी शून्येतर व्हेक्टरही आवश्यक; `numeric` साठी अचूकता 38 पेक्षा जास्त नसणे आवश्यक.
- `LocalOnly`: फ्लोटिंग-पॉइंटचे पूर्णांकात रूपांतरण, असीमित किंवा 38 पेक्षा जास्त बिट्सचे `numeric`, रेग्युलर एक्सप्रेशन `~`/`~*`, C-कोलेशनशिवायचे कोलेशन नियम, `JSONB` आणि `INET` यांसारखे TiKV शी सुसंगत राखता न येणारे ऑपरेटर्स, तसेच TiPB कंपाइलरला कार्यान्वित करता न येणारे `Int128`/`Uint128`/`Uuid` लिटरल्स आणि प्रतिस्थापित न केलेले पॅरामीटर्स.

## सिमॅन्टिक्स

- त्रिमूल्य लॉजिक: `AND` आणि `OR` शॉर्ट-सर्किट करतात; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` आणि PostgreSQL सुसंगत आहेत.
- ओव्हरफ्लोसाठी `22003` आणि शून्याने भाग दिल्यास `22012` परत केले जाते.
- बॅच फिल्टरिंगमध्ये केवळ `TRUE` परिणाम असलेल्या पंक्ती राखल्या जातात; विद्यमान सिलेक्शन व्हेक्टरसह बिटवाइज AND घेतले जाते.
