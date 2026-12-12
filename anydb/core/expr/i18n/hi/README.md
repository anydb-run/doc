# anydb_expr

anydb का शुद्ध गणनात्मक स्केलर एक्सप्रेशन कर्नेल।

एक्सप्रेशन को फ़्लैट स्लाइस `ExprIr` में कंपाइल किया जाता है; वही IR शून्य-अलोकेशन एकल-पंक्ति मूल्यांकन और `fearless_simd` पर आधारित कॉलम-आधारित माइक्रो-बैच मूल्यांकन दोनों को संचालित करता है। अंतर्निहित फ़ंक्शन PostgreSQL 19 के सामान्य स्केलर, विस्तारित पूर्णांक और JSONB को कवर करते हैं।

यह पार्सर, डायरेक्टरी और स्टोरेज इंजन पर निर्भर नहीं करता है तथा डेटाबेस कनेक्शन के बिना ऑफलाइन चल सकता है।

## उपयोग

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// स्थिरांक एक्सप्रेशन: 2 + 3, सीधे रीड-ओनली सेक्शन में निवास करता है।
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

// स्थिरांक फ़ोल्डिंग कंपाइल-टाइम पर पूरी हो जाती है।
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// एकल-पंक्ति मूल्यांकन: कॉलम मान मूल्यांकन संदर्भ द्वारा प्रदान किए जाते हैं।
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

// कॉलम-आधारित मूल्यांकन: वही IR माइक्रो-बैच को फ़िल्टर करता है और सिलेक्शन वेक्टर को अपडेट करता है।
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

पूर्ण उदाहरण के लिए `examples/expr.rs` देखें।

## विशेषताएँ

डिफ़ॉल्ट रूप से कोई भी डायलेक्ट विशेषता सक्षम नहीं होती है; केवल डायलेक्ट-स्वतंत्र स्केलर कर्नेल और PostgreSQL सिमेंटिक्स को कंपाइल किया जाता है।

- `pg`: PostgreSQL सिमेंटिक्स और पुशडाउन निर्धारण।
- `mariadb`: MariaDB अंकगणित, `ENUM`/`SET`, `YEAR`, वेक्टर-टेक्स्ट रूपांतरण, JSON और `MATCH AGAINST` मॉड्यूल।
- `oracle`: Oracle-विशिष्ट फ़ंक्शन, जिनमें `NVL`, `DECODE`, `TO_CHAR`, दिनांक और रेगुलर एक्सप्रेशन शाखाएँ शामिल हैं।

प्रत्येक ऊपरी स्तर का क्रेट केवल उसी डायलेक्ट को सक्षम करता है जिसका वह वास्तव में मूल्यांकन करता है; इसलिए Valkey और कंट्रोल प्लेन बिल्ड SQL डायलेक्ट एक्सप्रेशन को कंपाइल नहीं करते हैं।

## इंटरफ़ेस

- `ExprIr`, `ExprId`, `ExprNode`: फ़्लैट एक्सप्रेशन ट्री, जिसमें नोड और पैरामीटर दो अलग-अलग स्लाइस में संग्रहीत होते हैं; `'static const` स्थिरांक और कंपाइल-टाइम फ़ोल्डिंग का समर्थन करता है।
- `EvalCtx`, `eval_row`: एकल-पंक्ति मूल्यांकन, जो इटरेटिव निष्पादन के लिए निश्चित स्टैक फ़्रेम का उपयोग करता है; अंकगणित और तुलना में कोई अलोकेशन नहीं होता है।
- `eval_batch`, `eval_batch_project`: कॉलम-आधारित माइक्रो-बैच मूल्यांकन; फ़िल्टरिंग और `int4` अंकगणित प्रोजेक्शन SIMD का उपयोग करते हैं, `SelVec` को अपडेट करते हैं, और परिणाम एकल-पंक्ति मूल्यांकन के समान होते हैं।
- `can_cast`, `type_class`: कंपाइल-टाइम रूपांतरण मैट्रिक्स, जो अंतर्निहित, असाइनमेंट और स्पष्ट रूपांतरणों के बीच अंतर करता है।
- `FuncId`, `FUNC_BY_NAME`: `phf` परफेक्ट हैशिंग वाली अंतर्निहित फ़ंक्शन रजिस्ट्री।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV पुशडाउन सिमेंटिक्स निर्धारण, जो `ExprIr` के साझा सब-एक्सप्रेशन को मेमोराइज़ करता है; जटिलता `O(V + E)` है।
- `SchemaHint`, `ColumnHint`: कॉलम और पैरामीटर के स्थिर प्रकार, `numeric` सटीकता और टेक्स्ट सॉर्टिंग नियम।

## अंतर्निहित फ़ंक्शन

- स्ट्रिंग: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; सबस्ट्रिंग खोज `memchr::memmem` पर आधारित है।
- रेगुलर एक्सप्रेशन: केवल उपयोगकर्ता-परिभाषित रेगुलर एक्सप्रेशन ऑपरेटर और `regexp_*` फ़ंक्शन `regex` और `fancy-regex` का उपयोग करते हैं।
- समय और UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, साथ ही `uuidv4`, `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` के अनुरूप फ़ंक्शन, जो `sonic-rs` पर आधारित हैं।
- गणित और हैश: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` आदि।
- वेक्टर: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; माइक्रो-कर्नेल TiKV के `VectorFloat32` के अनुरूप है।
- `i8` से `u128` तक के विस्तारित पूर्णांकों के ओवरफ़्लो और शून्य-विभाजन जाँच `anydb_int` को सौंपी जाती हैं।

## TiKV पुशडाउन

- `ExactPushable`: त्रि-मान लॉजिक, `IS NULL`, पूर्णांक और निश्चित-लंबाई वाले बाइनरी तुलना, `vec_l2_norm` और `vec_dims` जैसे ऑपरेटर, जिनका सिमेंटिक्स पूरी तरह से समतुल्य है।
- `GuardPushable`: पुशडाउन के लिए निष्पादन परत से शर्तों के प्रमाण की आवश्यकता होती है। फ़्लोटिंग-पॉइंट ऑपरेटरों के लिए ऑपरेंड और परिणाम का परिमित होना आवश्यक है; पूर्णांक विभाजन के लिए डिवाइडर का शून्य न होना और भागफल का ओवरफ़्लो न होना आवश्यक है; वेक्टर दूरी के लिए `f32` संचय का ओवरफ़्लो न होना आवश्यक है; कोसाइन दूरी के लिए गैर-शून्य वेक्टर भी आवश्यक हैं; `numeric` के लिए सटीकता 38 से अधिक नहीं होनी चाहिए।
- `LocalOnly`: फ़्लोटिंग-पॉइंट को पूर्णांक में बदलना, असीमित या 38 बिट से अधिक का `numeric`, रेगुलर एक्सप्रेशन `~`/`~*`, गैर-C सॉर्टिंग नियम, `JSONB` और `INET` जैसे ऑपरेटर जो TiKV के साथ संगत नहीं रह सकते, साथ ही TiPB कंपाइलर द्वारा लागू नहीं किए जा सकने वाले `Int128`/`Uint128`/`Uuid` लिटरल और अप्रतिस्थापित पैरामीटर।

## सिमेंटिक्स

- त्रि-मान लॉजिक: `AND`, `OR` शॉर्ट-सर्किट करते हैं; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` PostgreSQL के अनुरूप हैं।
- ओवरफ़्लो पर `22003` लौटाता है, शून्य-विभाजन पर `22012` लौटाता है।
- बैच फ़िल्टरिंग केवल उन पंक्तियों को रखती है जिनका परिणाम `TRUE` होता है; मौजूदा सिलेक्शन वेक्टर के साथ बिटवाइज़ AND किया जाता है।
