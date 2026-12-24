# anydb_expr

anydb को शुद्ध-गणना स्केलर अभिव्यक्ति कर्नेल।

अभिव्यक्तिलाई `ExprIr` को फ्ल्याट स्लाइसमा कम्पाइल गरिन्छ; यही मध्यवर्ती निरूपणले शून्य-अलोकेशन एक-पङ्क्ति मूल्याङ्कन र `fearless_simd` मा आधारित कोलम-आधारित माइक्रो-ब्याच मूल्याङ्कन दुवैलाई सञ्चालन गर्छ। अन्तर्निहित फलनहरूमा सामान्य PostgreSQL 19 स्केलर, विस्तारित पूर्णाङ्क र JSONB समावेश छन्।

यो पार्सर, क्याटेलोग वा स्टोर इन्जिनमा निर्भर हुँदैन र डेटाबेस कनेक्सनबिना अफलाइन चल्न सक्छ।

## प्रयोग

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// स्थिर अभिव्यक्ति: 2 + 3, जुन सिधै केवल-पढ्ने खण्डमा बस्छ।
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

// स्थिर मान फोल्डिङ कम्पाइल समयमै पूरा हुन्छ।
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// एकल-पङ्क्ति मूल्याङ्कन: कलमन मानहरू मूल्याङ्कन सन्दर्भद्वारा उपलब्ध गराइन्छन्।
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

// कोलम-आधारित मूल्याङ्कन: यही मध्यवर्ती निरूपणले माइक्रो-ब्याचहरूलाई फिल्टर गर्छ र चयन भेक्टर अपडेट गर्छ।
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

## सुविधाहरू

डिफोल्ट रूपमा कुनै पनि डायलेक्ट फिचर सक्रिय हुँदैन; केवल डायलेक्टबाट स्वतन्त्र स्केलर कर्नेल र PostgreSQL सेम्यान्टिक्स मात्र कम्पाइल हुन्छ।

- `pg`: PostgreSQL सेम्यान्टिक्स र पुशडाउन निर्णय।
- `mariadb`: MariaDB अंकगणित, `ENUM`/`SET`, `YEAR`, भेक्टर पाठ रूपान्तरण, JSON र `MATCH AGAINST` मोड्युल।
- `oracle`: Oracle-विशिष्ट फलनहरू, जसमा `NVL`, `DECODE`, `TO_CHAR`, मिति र रेगुलर एक्सप्रेसन शाखाहरू समावेश छन्।

प्रत्येक अपस्ट्रिम crate ले वास्तवमै मूल्याङ्कन गर्ने डायलेक्ट मात्र सक्रिय गर्छ; त्यसैले Valkey र कन्ट्रोल प्लेन बिल्डहरूले SQL डायलेक्ट अभिव्यक्तिहरू कम्पाइल गर्दैनन्।

## इन्टरफेसहरू

- `ExprIr`, `ExprId`, `ExprNode`: एउटा फ्ल्याट अभिव्यक्ति वृक्ष, जसमा नोड र प्यारामिटर दुई छुट्टाछुट्टै स्लाइसमा भण्डारण गरिन्छ र `'static const` स्थिर मान तथा कम्पाइल-समय फोल्डिङलाई समर्थन गर्छ।
- `EvalCtx`, `eval_row`: निश्चित स्ट्याक फ्रेममा पुनरावृत्ति गरी कार्यान्वयन हुने एक-पङ्क्ति मूल्याङ्कन; अंकगणित र तुलना सञ्चालनले कुनै मेमोरी अलोकेट गर्दैनन्।
- `eval_batch`, `eval_batch_project`: कोलम-आधारित माइक्रो-ब्याच मूल्याङ्कन; फिल्टरिङ र `int4` अंकगणित प्रक्षेपणले SIMD प्रयोग गर्छ, `SelVec` अपडेट गर्छ र एक-पङ्क्ति मूल्याङ्कनसँग सुसंगत परिणाम उत्पादन गर्छ।
- `can_cast`, `type_class`: एउटा कम्पाइल-समय रूपान्तरण म्याट्रिक्स, जसले अप्रत्यक्ष रूपान्तरण, असाइनमेन्ट रूपान्तरण र स्पष्ट रूपान्तरण छुट्याउँछ।
- `FuncId`, `FUNC_BY_NAME`: `phf` पर्फेक्ट ह्यास प्रयोग गर्ने अन्तर्निहित फलन रेजिस्ट्री।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV पुशडाउन सेम्यान्टिक्सका निर्णायकहरू, जुन `ExprIr` मा रहेका साझा उप-अभिव्यक्तिहरूका लागि मेमोइजेसन गर्छ, जटिलता `O(V + E)` हुन्छ।
- `SchemaHint`, `ColumnHint`: कलम र प्यारामिटरका स्थिर प्रकारहरू, `numeric` परिशुद्धता र पाठ कोरियसन नियमहरू।

## अंतर्निहित फङ्सनहरू

- स्ट्रिङ: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; उप-स्ट्रिङ खोजी `memchr::memmem` द्वारा सञ्चालित हुन्छ।
- रेगुलर एक्सप्रेसन: प्रयोगकर्ता-परिभाषित regex अपरेटर र `regexp_*` फलनहरू मात्र `regex` र `fancy-regex` प्रयोग गर्छन्।
- समय र UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, साथै `uuidv4` र `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>` र `?` सँग सम्बन्धित फलनहरू, जुन `sonic-rs` द्वारा सञ्चालित छन्।
- गणित र ह्यास: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` आदि।
- भेक्टर: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; माइक्रो-कर्नेल TiKV को `VectorFloat32` सँग मेल खान्छ।
- विस्तारित पूर्णाङ्क (`i8` देखि `u128` सम्म) को ओभरफ्लो र शून्य-भाजन जाँच `anydb_int` लाई सुम्पिन्छ।

## TiKV पुशडाउन

- `ExactPushable`: TiKV सँग सेम्यान्टिक रूपमा पूर्णतः समतुल्य अपरेटरहरू, जसमा त्रि-मानिक तर्क, `IS NULL`, पूर्णाङ्क र निश्चित-लम्बाइ बाइनरी तुलना, `vec_l2_norm` र `vec_dims` समावेश छन्।
- `GuardPushable`: कार्यकारी तहले आवश्यक सर्तहरू पूरा भएको प्रमाणित गरेपछि मात्र पुशडाउन गर्न सकिन्छ। फ्लोट अपरेटरहरूका लागि अपरेन्ड र परिणाम दुवै सीमित मान हुनुपर्छ; पूर्णाङ्क भाजनका लागि भाजक शून्य नहुनु र भागफल ओभरफ्लो नहुनुपर्छ; भेक्टर दूरी अपरेटरहरूका लागि `f32` सञ्चय ओभरफ्लो नहुनुपर्छ; कोसाइन दूरीका लागि भेक्टर शून्य नहुनुपर्छ; `numeric` का लागि परिशुद्धता 38 अंकभन्दा बढी हुनु हुँदैन।
- `LocalOnly`: TiKV सँग सेम्यान्टिक रूपमा सुसंगत रहन नसक्ने अपरेटरहरू, जस्तै फ्लोटलाई पूर्णाङ्कमा रूपान्तरण, असीमित वा 38 अंकभन्दा बढी `numeric` मानहरू, रेगुलर एक्सप्रेसन `~`/`~*`, C बाहिरका कोरियसन नियमहरू, `JSONB` र `INET`, साथै TiPB कम्पाइलरले उत्पादन गर्न नसक्ने `Int128`/`Uint128`/`Uuid` लिटरलहरू र प्रतिस्थापन नगरिएका प्यारामिटरहरू।

## अर्थशास्त्र

- त्रि-मानिक तर्क: `AND` र `OR` ले शर्ट-सर्किट मूल्याङ्कन समर्थन गर्छन्; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` र `NULLIF` ले PostgreSQL सेम्यान्टिक्स पछ्याउँछन्।
- ओभरफ्लोले `22003` फिर्ता गर्छ; शून्य-भाजनले `22012` फिर्ता गर्छ।
- ब्याच फिल्टरिङले परिणाम `TRUE` भएका पङ्क्तिहरू मात्र राख्छ; पहिलेकै चयन भेक्टरसँग बिटवाइज AND सञ्चालन गरिन्छ।
