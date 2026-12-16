# anydb_expr

anydb का शुद्ध-गणना स्केलर अभिव्यक्ति कर्नेल।

अभिव्यक्तियों को `ExprIr` के एक समतल स्लाइस में संकलित किया जाता है; यही IR शून्य-आवंटन एकल-पंक्ति मूल्यांकन और `fearless_simd`-आधारित कॉलमन माइक्रो-बैच मूल्यांकन दोनों को संचालित करता है। अंतर्निहित फ़ंक्शन सामान्य PostgreSQL 19 स्केलर, विस्तारित पूर्णांक और JSONB को कवर करते हैं।

इसका किसी पार्सर, कैटलॉग या स्टोरेज इंजन पर कोई निर्भरता नहीं है, और यह डेटाबेस कनेक्शन के बिना ऑफ़लाइन चल सकता है।

## उपयोग

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// स्थिर अभिव्यक्ति: 2 + 3, सीधे केवल-पढ़ने वाले सेगमेंट में स्थित है।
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

// स्थिर फोल्डिंग संकलन समय पर पूर्ण हो जाती है।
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

// कॉलमन मूल्यांकन: यही IR एक माइक्रो-बैच को छँटाई करता है और चयन सदिश को अपडेट करता है।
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

डिफ़ॉल्ट रूप से

- `pg`: PostgreSQL सिमेंटिक्स और पुशडाउन निर्धारण।
- `mariadb`: MariaDB अंकगणित, `ENUM`/`SET`, `YEAR`, वेक्टर टेक्स्ट रूपांतरण, JSON, और `MATCH AGAINST` मॉड्यूल।
- `oracle`: Oracle-विशिष्ट फ़ंक्शन, जिनमें `NVL`, `DECODE`, `TO_CHAR`, तिथि और रेगुलर-एक्सप्रेशन शाखाएँ शामिल हैं।

प्रत्येक अपस्ट्रीम क्रेट केवल उन्हीं बोली को सक्षम करता है जिनका वह वास्तव में मूल्यांकन करता है; अतः Valkey और कंट्रोल-प्लेन बिल्ड SQL बोली अभिव्यक्तियों को कंपाइल नहीं करते।

## इंटरफ़ेस

- `ExprIr`, `ExprId`, `ExprNode`: एक फ़्लैट एक्सप्रेशन ट्री जिसमें नोड्स और आर्ग्यूमेंट्स को दो अलग-अलग स्लाइस में संग्रहीत किया जाता है, जो `'static const` स्थिरांकों और कंपाइल-टाइम फ़ोल्डिंग का समर्थन करता है।
- `EvalCtx`, `eval_row`: एक निश्चित स्टैक फ़्रेम पर पुनरावृत्त रूप से निष्पादित एकल-पंक्ति मूल्यांकन; अंकगणित और तुलनाएँ कोई एलोकेशन नहीं करती हैं।
- `eval_batch`, `eval_batch_project`: कॉलमर माइक्रो-बैच मूल्यांकन; फ़िल्टरिंग और `int4` अंकगणित प्रोजेक्शन SIMD का उपयोग करते हैं, `SelVec` को अपडेट करते हैं, और एकल-पंक्ति मूल्यांकन के अनुरूप परिणाम उत्पन्न करते हैं।
- `can_cast`, `type_class`: एक कंपाइल-टाइम कास्ट मैट्रिक्स जो निहित, असाइनमेंट और स्पष्ट कास्ट के बीच अंतर करती है।
- `FuncId`, `FUNC_BY_NAME`: `phf` परफ़ेक्ट हैशिंग का उपयोग करने वाली अंतर्निहित फ़ंक्शन रजिस्ट्री।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV पुशडाउन सिमेंटिक्स का निर्धारण, जिसे `ExprIr` में सामान्य सबएक्सप्रेशन पर `O(V + E)` जटिलता के साथ मेमोइज़ किया जाता है।
- `SchemaHint`, `ColumnHint`: कॉलमों और पैरामीटरों के लिए स्थिर प्रकार, `numeric` परिशुद्धता और टेक्स्ट कोलेशन।

## अंतर्निहित फ़ंक्शन

- स्ट्रिंग्स: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; सबस्ट्रिंग खोज `memchr::memmem` द्वारा समर्थित है।
- रेगुलर एक्सप्रेशन: केवल उपयोगकर्ता-परिभाषित regex ऑपरेटर और `regexp_*` फ़ंक्शन ही `regex` और `fancy-regex` का उपयोग करते हैं।
- समय और UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, साथ ही `uuidv4` और `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, और `?` के अनुरूप फ़ंक्शन, जो `sonic-rs` द्वारा समर्थित हैं।
- गणित और हैशिंग: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, और अधिक।
- वेक्टर: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; माइक्रो-कर्नेल TiKV के `VectorFloat32` के अनुरूप है।
- विस्तारित पूर्णांकों (`i8` से `u128` तक) के लिए ओवरफ़्लो और शून्य-से-विभाजन जाँचें `anydb_int` को सौंपी जाती हैं।

## TiKV पुशडाउन

- `ExactPushable`: वे ऑपरेटर जिनका सिमेंटिक्स TiKV के साथ पूरी तरह समतुल्य है, जिसमें त्रि-मान तर्क, `IS NULL`, पूर्णांक और निश्चित-लंबाई वाले बाइनरी तुलनाएँ, `vec_l2_norm`, और `vec_dims` शामिल हैं।
- `GuardPushable`: केवल तभी पुश किया जा सकता है जब निष्पादन परत आवश्यक शर्तों को साबित कर दे। फ्लोटिंग-पॉइंट ऑपरेटरों के लिए ऑपरेंड और परिणामों का परिमित होना आवश्यक है; पूर्णांक भाग के लिए शून्येतर भाजक और ऐसा भागफल आवश्यक है जो ओवरफ्लो न हो; वेक्टर-दूरी ऑपरेटरों के लिए यह आवश्यक है कि `f32` संचय ओवरफ्लो न हो; कोसाइन दूरी के लिए अतिरिक्त रूप से शून्येतर वेक्टर आवश्यक हैं; `numeric` के लिए 38 अंकों से अधिक परिशुद्धता नहीं होनी चाहिए।
- `LocalOnly`: वे ऑपरेटर जिन्हें TiKV के साथ सुसंगत नहीं रखा जा सकता, जैसे कि फ्लोट-से-पूर्णांक रूपांतरण, असीमित या 38 अंकों से अधिक वाले `numeric` मान, regex `~`/`~*`, गैर-C कोलेशन, `JSONB`, और `INET`, साथ ही `Int128`/`Uint128`/`Uuid` लिटरल और वे अप्रतिस्थापित पैरामीटर जिन्हें TiPB कंपाइलर उत्सर्जित नहीं कर सकता।

## अर्थविज्ञान

- त्रि-मान तर्क: `AND` और `OR` शॉर्ट-सर्किट करते हैं; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, और `NULLIF` PostgreSQL अर्थविज्ञान का पालन करते हैं।
- ओवरफ्लो पर `22003` लौटाया जाता है; शून्य से भाग पर `22012` लौटाया जाता है।
- बैच फ़िल्टरिंग केवल उन पंक्तियों को बनाए रखती है जिनका परिणाम `TRUE` होता है; मौजूदा चयन वेक्टर का बिटवाइज़ इंटरसेक्शन किया जाता है।
