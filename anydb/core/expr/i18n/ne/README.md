# anydb_expr

anydb को शुद्ध गणनात्मक स्केलर अभिव्यक्ति कर्नेल।

अभिव्यक्तिहरूलाई फ्ल्याट स्लाइस `ExprIr` मा कम्पाइल गरिन्छ; एउटै IR ले शून्य-अलोकेसन एक-पङ्क्ति मूल्याङ्कन र `fearless_simd` मा आधारित कोलम-आधारित माइक्रो-ब्याच मूल्याङ्कन दुवैलाई सञ्चालन गर्छ। अंतर्निहित फलनहरूले PostgreSQL 19 का सामान्य स्केलर, विस्तारित पूर्णाङ्क र JSONB लाई समेट्छन्।

पार्सर, डायरेक्टरी वा स्टोरेज इन्जिनमा निर्भर नभएर डेटाबेस कनेक्सनबिनै अफलाइन चल्न सक्छ।

## प्रयोग

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// स्थिर अभिव्यक्ति: 2 + 3, सिधै रिड-ओन्ली खण्डमा स्थायी रूपमा राखिन्छ।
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

// स्थिराङ्क फोल्डिङ कम्पाइल समयमै पूरा हुन्छ।
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// एक-पङ्क्ति मूल्याङ्कन: कोलमका मानहरू मूल्याङ्कन सन्दर्भबाट उपलब्ध गराइन्छन्।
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

// कोलम-आधारित मूल्याङ्कन: एउटै IR ले माइक्रो-ब्याचहरू फिल्टर गर्छ र सिलेक्सन भेक्टर अपडेट गर्छ।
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

पूर्ण उदाहरणका लागि `examples/expr.rs` हेर्नुहोस्।

## विशेषताहरू

डिफल्ट रूपमा कुनै पनि डायलेक्ट विशेषता सक्रिय हुँदैन; केवल डायलेक्टबाट स्वतन्त्र स्केलर कर्नेल र PostgreSQL अर्थशास्त्र कम्पाइल गरिन्छ।

- `pg`: PostgreSQL अर्थशास्त्र र पुशडाउन निर्णय।
- `mariadb`: MariaDB अंकगणित, `ENUM`/`SET`, `YEAR`, भेक्टर-टेक्स्ट रूपान्तरण, JSON र `MATCH AGAINST` मोड्युल।
- `oracle`: Oracle-विशिष्ट फलनहरू, जसमा `NVL`, `DECODE`, `TO_CHAR`, मिति र रेगुलर एक्सप्रेसन शाखाहरू समावेश छन्।

प्रत्येक उच्च-स्तरीय crate ले आफूले वास्तवमा मूल्याङ्कन गर्ने डायलेक्ट मात्र सक्रिय गर्छ; त्यसैले Valkey र कन्ट्रोल प्लेन बिल्डहरूले SQL डायलेक्ट अभिव्यक्तिहरू कम्पाइल गर्दैनन्।

## इन्टरफेसहरू

- `ExprIr`, `ExprId`, `ExprNode`: फ्ल्याट अभिव्यक्ति ट्री; नोड र प्यारामिटरलाई दुई स्लाइसमा छुट्टाछुट्टै भण्डारण गरिन्छ, र `'static const` स्थिराङ्क तथा कम्पाइल-समय फोल्डिङ समर्थन गरिन्छ।
- `EvalCtx`, `eval_row`: एक-पङ्क्ति मूल्याङ्कन; निश्चित स्ट्याक फ्रेम प्रयोग गरी पुनरावृत्तिमा निष्पादन गरिन्छ, र अंकगणित तथा तुलनामा कुनै अलोकेसन हुँदैन।
- `eval_batch`, `eval_batch_project`: कोलम-आधारित माइक्रो-ब्याच मूल्याङ्कन; फिल्टरिङ र `int4` अंकगणित प्रोजेक्सनले SIMD प्रयोग गर्छ, `SelVec` अपडेट गर्छ, र परिणाम एक-पङ्क्ति मूल्याङ्कनसँग एउटै हुन्छ।
- `can_cast`, `type_class`: कम्पाइल-समय रूपान्तरण म्याट्रिक्स; इन्प्लिसिट, असाइनमेन्ट र एक्स्प्लिसिट रूपान्तरण छुट्याइन्छ।
- `FuncId`, `FUNC_BY_NAME`: `phf` पर्फेक्ट ह्यासमा आधारित अंतर्निहित फलन रजिस्ट्री।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV पुशडाउन अर्थशास्त्र निर्णय; `ExprIr` का साझा उप-अभिव्यक्तिहरूलाई मेमोइज गर्छ र यसको जटिलता `O(V + E)` हुन्छ।
- `SchemaHint`, `ColumnHint`: कोलम र प्यारामिटरका स्थिर प्रकार, `numeric` परिशुद्धता र टेक्स्ट सॉर्टिङ नियम।

## अंतर्निहित फलनहरू

- स्ट्रिङ: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; सबस्ट्रिङ खोजी `memchr::memmem` मा आधारित छ।
- रेगुलर एक्सप्रेसन: केवल प्रयोगकर्ता-परिभाषित रेगुलर एक्सप्रेसन अपरेटर र `regexp_*` फलनहरूले `regex` र `fancy-regex` प्रयोग गर्छन्।
- समय र UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, साथै `uuidv4` र `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, `?` सँग सम्बन्धित फलनहरू; `sonic-rs` मा आधारित।
- गणित र ह्यास: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` आदि।
- भेक्टर: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; माइक्रो-कर्नेल TiKV को `VectorFloat32` सँग अनुरूप छ।
- `i8` देखि `u128` सम्मका विस्तारित पूर्णाङ्कका ओभरफ्लो र शून्य-भाग निरीक्षण `anydb_int` लाई सौंपिन्छ।

## TiKV पुशडाउन

- `ExactPushable`: त्रिमान तार्किकता, `IS NULL`, पूर्णाङ्क र निश्चित-लम्बाइ बाइनरी तुलना, `vec_l2_norm` र `vec_dims` जस्ता पूर्णतः समतुल्य अर्थशास्त्र भएका अपरेटरहरू।
- `GuardPushable`: कार्यान्वयन तहबाट सर्त प्रमाणित भएपछि मात्र पुशडाउन गर्न सकिन्छ। फ्लोटिङ-पोइन्ट अपरेटरहरूका लागि इनपुट र परिणाम सीमित हुनुपर्छ; पूर्णाङ्क भागमा भाजक शून्य नहुनु र भागफल ओभरफ्लो नहुनुपर्छ; भेक्टर दूरीमा `f32` सञ्चय ओभरफ्लो नहुनुपर्छ; कोसाइन दूरीमा शून्य नभएको भेक्टर पनि आवश्यक हुन्छ; `numeric` को परिशुद्धता 38 नाघ्नु हुँदैन।
- `LocalOnly`: फ्लोटिङ-पोइन्टलाई पूर्णाङ्कमा रूपान्तरण, असीमित वा 38 बिटभन्दा बढी `numeric`, रेगुलर एक्सप्रेसन `~`/`~*`, C-सम्बन्धित नभएका सॉर्टिङ नियम, `JSONB` र `INET` जस्ता TiKV सँग एकरूपता कायम राख्न नसकिने अपरेटरहरू, साथै TiPB कम्पाइलरले कार्यान्वयन गर्न नसक्ने `Int128`/`Uint128`/`Uuid` लिटरल र प्रतिस्थापन नगरिएका प्यारामिटरहरू।

## अर्थशास्त्र

- त्रिमान तार्किकता: `AND` र `OR` शर्ट-सर्किट गर्छन्; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` र PostgreSQL सँग एउटै हुन्।
- ओभरफ्लोले `22003` र शून्य-भागले `22012` फिर्ता गर्छ।
- ब्याच फिल्टरिङले परिणाम `TRUE` भएका पङ्क्तिहरू मात्र राख्छ; पहिलेबाट रहेको सिलेक्सन भेक्टरसँग बिटवाइज AND गरिन्छ।
