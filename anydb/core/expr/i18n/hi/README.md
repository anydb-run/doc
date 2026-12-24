# anydb_expr

anydb का शुद्ध-गणना स्केलर अभिव्यक्ति कर्नेल।

अभिव्यक्तियों को `ExprIr` के फ़्लैट स्लाइस में कंपाइल किया जाता है; वही मध्यवर्ती निरूपण शून्य-अलोकेशन एकल-पंक्ति मूल्यांकन और `fearless_simd` पर आधारित कॉलम-आधारित माइक्रो-बैच मूल्यांकन दोनों को संचालित करता है। अंतर्निहित फ़ंक्शन सामान्य PostgreSQL 19 स्केलर, विस्तारित पूर्णांक और JSONB को शामिल करते हैं।

यह किसी पार्सर, कैटैलॉग या स्टोरेज इंजन पर निर्भर नहीं करता, और बिना डेटाबेस कनेक्शन के ऑफ़लाइन चलाया जा सकता है।

## उपयोग

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// स्थिर अभिव्यक्ति: 2 + 3, जो सीधे रीड-ओनली सेगमेंट में निवास करती है।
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

// स्थिर-मान संकलन (constant folding) कंपाइलेशन टाइम पर पूर्ण होता है।
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// एकल-पंक्ति मूल्यांकन: कॉलम मान मूल्यांकन संदर्ग द्वारा प्रदान किए जाते हैं।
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

// कॉलम-आधारित मूल्यांकन: वही मध्यवर्ती निरूपण माइक्रो-बैच को फ़िल्टर करता है और सेलेक्शन वेक्टर को अपडेट करता है।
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

## सुविधाएँ

डिफ़ॉल्ट रूप से कोई भी डायलेक्ट सुविधा सक्षम नहीं होती है; केवल डायलेक्ट-स्वतंत्र स्केलर कर्नेल और PostgreSQL अर्थविज्ञान को संकलित किया जाता है।

- `pg`: PostgreSQL अर्थविज्ञान और पुशडाउन निर्धारण।
- `mariadb`: MariaDB अंकगणित, `ENUM`/`SET`, `YEAR`, वेक्टर टेक्स्ट रूपांतरण, JSON और `MATCH AGAINST` मॉड्यूल।
- `oracle`: Oracle-विशिष्ट फ़ंक्शन, जिनमें `NVL`, `DECODE`, `TO_CHAR`, तिथि और रेगुलर एक्सप्रेशन शाखाएँ शामिल हैं।

प्रत्येक अपस्ट्रीम क्रेट केवल उसी डायलेक्ट को सक्षम करता है जिसका वह वास्तव में मूल्यांकन करता है; इसलिए Valkey और कंट्रोल प्लेन बिल्ड SQL डायलेक्ट अभिव्यक्तियों को संकलित नहीं करते हैं।

## इंटरफ़ेस

- `ExprIr`, `ExprId`, `ExprNode`: एक फ़्लैट अभिव्यक्ति ट्री, जिसमें नोड और पैरामीटर दो अलग-अलग स्लाइस में संग्रहीत होते हैं; यह `'static const` स्थिरांकों और संकलन-समय फ़ोल्डिंग का समर्थन करता है।
- `EvalCtx`, `eval_row`: एक निश्चित स्टैक फ़्रेम पर पुनरावृत्त रूप से निष्पादित होने वाला एकल-पंक्ति मूल्यांकन; अंकगणित और तुलना संचालन मेमोरी आवंटन नहीं करते हैं।
- `eval_batch`, `eval_batch_project`: कॉलम-आधारित माइक्रो-बैच मूल्यांकन; फ़िल्टरिंग और `int4` अंकगणित प्रक्षेपण SIMD का उपयोग करते हैं, `SelVec` को अपडेट करते हैं, और एकल-पंक्ति मूल्यांकन के अनुरूप परिणाम उत्पन्न करते हैं।
- `can_cast`, `type_class`: एक संकलन-समय रूपांतरण मैट्रिक्स, जो अंतर्निहित रूपांतरण, असाइनमेंट रूपांतरण और स्पष्ट रूपांतरण के बीच अंतर करने के लिए उपयोग किया जाता है।
- `FuncId`, `FUNC_BY_NAME`: `phf` परफेक्ट हैशिंग का उपयोग करने वाली अंतर्निहित फ़ंक्शन रजिस्ट्री।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV पुशडाउन अर्थविज्ञान के निर्धारक, जो `ExprIr` में साझा उप-अभिव्यक्तियों के लिए मेमोराइज़ेशन करते हैं, जिसकी जटिलता `O(V + E)` है।
- `SchemaHint`, `ColumnHint`: कॉलम और पैरामीटर के स्थिर प्रकार, `numeric` परिशुद्धता और टेक्स्ट कोलेशन नियम।

## अंतर्निहित फ़ंक्शन

- स्ट्रिंग: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; सबस्ट्रिंग खोज `memchr::memmem` द्वारा संचालित होती है।
- रेगुलर एक्सप्रेशन: केवल उपयोगकर्ता-परिभाषित regex ऑपरेटर और `regexp_*` फ़ंक्शन `regex` और `fancy-regex` का उपयोग करते हैं।
- समय और UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, साथ ही `uuidv4` और `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>` और `?` के अनुरूप फ़ंक्शन, `sonic-rs` द्वारा संचालित।
- गणित और हैश: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` आदि।
- वेक्टर: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; माइक्रो-कर्नेल TiKV के `VectorFloat32` के अनुरूप है।
- विस्तारित पूर्णांक (`i8` से `u128`) के ओवरफ़्लो और शून्य-विभाजन जाँच `anydb_int` को सौंपी जाती हैं।

## TiKV पुशडाउन

- `ExactPushable`: TiKV के साथ पूरी तरह से समतुल्य अर्थविज्ञान वाले ऑपरेटर, जिनमें त्रि-मान तार्किकता, `IS NULL`, पूर्णांक और निश्चित-लंबाई वाले बाइनरी तुलना, `vec_l2_norm` और `vec_dims` शामिल हैं।
- `GuardPushable`: केवल तभी पुशडाउन किया जा सकता है जब निष्पादन परत द्वारा आवश्यक शर्तों का प्रमाण दिया जाए। फ़्लोटिंग-पॉइंट ऑपरेटरों के लिए ऑपरेंड और परिणाम दोनों का परिमित होना आवश्यक है; पूर्णांक विभाजन के लिए डिवाइडर का शून्य न होना और भागफल का ओवरफ़्लो न होना आवश्यक है; वेक्टर दूरी ऑपरेटरों के लिए `f32` संचय का ओवरफ़्लो न होना आवश्यक है; कोसाइन दूरी के लिए वेक्टर का गैर-शून्य होना भी आवश्यक है; `numeric` के लिए परिशुद्धता 38 अंकों से अधिक नहीं होनी चाहिए।
- `LocalOnly`: वे ऑपरेटर जो TiKV के साथ समतुल्य अर्थविज्ञान बनाए नहीं रख सकते, जैसे फ़्लोटिंग-पॉइंट से पूर्णांक में रूपांतरण, असीमित या 38 अंकों से अधिक के `numeric` मान, रेगुलर एक्सप्रेशन `~`/`~*`, गैर-C कोलेशन, `JSONB` और `INET`, साथ ही TiPB कंपाइलर द्वारा उत्पन्न नहीं किए जा सकने वाले `Int128`/`Uint128`/`Uuid` लिटरल और अप्रतिस्थापित पैरामीटर।

## अर्थविज्ञान

- त्रि-मान तार्किकता: `AND` और `OR` शॉर्ट-सर्किट मूल्यांकन का समर्थन करते हैं; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` और `NULLIF` PostgreSQL अर्थविज्ञान का पालन करते हैं।
- ओवरफ़्लो पर `22003` लौटाता है; शून्य-विभाजन पर `22012` लौटाता है।
- बैच फ़िल्टरिंग केवल उन पंक्तियों को रखती है जिनका परिणाम `TRUE` होता है; मौजूदा चयन वेक्टर पर बिटवाइज़ AND संचालन किया जाएगा।
