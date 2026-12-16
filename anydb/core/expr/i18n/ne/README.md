# anydb_expr

anydb को शुद्ध-गणना स्केलर अभिव्यक्ति कर्नेल।

अभिव्यक्तिहरूलाई `ExprIr` को एउटा समतल स्लाइसमा कम्पाइल गरिन्छ; उही IR ले शून्य-अलोकेसन एकल-पङ्क्ति मूल्याङ्कन र `fearless_simd`-आधारित कलमनर माइक्रो-ब्याच मूल्याङ्कन दुवैलाई सञ्चालन गर्छ। अंतर्निहित फलनहरूले सामान्य PostgreSQL 19 स्केलरहरू, विस्तारित पूर्णाङ्कहरू र JSONB लाई समेट्छन्।

यसलाई पार्सर, क्याटलग वा भण्डारण इन्जिनसँग कुनै निर्भरता छैन, र यसलाई डेटाबेस कनेक्सनबिना अफलाइन चलाउन सकिन्छ।

## प्रयोग

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// स्थिर अभिव्यक्ति: 2 + 3, जुन सीधै केवल-पढ्ने खण्डमा रहन्छ।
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

// स्थिर फोल्डिङ कम्पाइल समयमै पूरा हुन्छ।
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

// कलमनर मूल्याङ्कन: उही IR ले एउटा माइक्रो-ब्याचलाई फिल्टर गर्छ र छनोट भेक्टर अपडेट गर्छ।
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

डिफल्ट रूपमा, कुनै पनि डायलेक्ट सुविधा सक्रिय गरिएको हुँदैन; केवल डायलेक्ट-निरपेक्ष स्केलर कर्नेल र PostgreSQL अर्थविज्ञान मात्र कम्पाइल गरिन्छ।

- `pg`: PostgreSQL अर्थविज्ञान र पुशडाउन निर्धारण।
- `mariadb`: MariaDB अंकगणित, `ENUM`/`SET`, `YEAR`, भेक्टर टेक्स्ट रूपान्तरण, JSON र `MATCH AGAINST` मोड्युल।
- `oracle`: Oracle-विशिष्ट फलनहरू, जसमा `NVL`, `DECODE`, `TO_CHAR`, मिति र नियमित-अभिव्यक्ति शाखाहरू समावेश छन्।

प्रत्येक अपस्ट्रिम क्रेटले वास्तवमा मूल्याङ्कन गर्ने डायलेक्टहरू मात्र सक्षम गर्छ; त्यसैले Valkey र कन्ट्रोल-प्लेन बिल्डहरूले SQL डायलेक्ट अभिव्यक्तिहरू कम्पाइल गर्दैनन्।

## इन्टरफेसहरू

- `ExprIr`, `ExprId`, `ExprNode`: नोडहरू र आर्गुमेन्टहरू दुई छुट्टाछुट्टै स्लाइसमा भण्डारण गरिएको फ्ल्याट एक्सप्रेसन ट्री, जुन `'static const` स्थिराङ्कहरू र कम्पाइल-टाइम फोल्डिङलाई समर्थन गर्छ।
- `EvalCtx`, `eval_row`: निश्चित स्ट्याक फ्रेममा पुनरावृत्त रूपमा निष्पादित एकल-पङ्क्ति मूल्याङ्कन; अंकगणित र तुलनाहरूले कुनै पनि एलोकेसन गर्दैनन्।
- `eval_batch`, `eval_batch_project`: कलमनर माइक्रो-ब्याच मूल्याङ्कन; फिल्टरिङ र `int4` अंकगणित प्रोजेक्सनहरूले SIMD प्रयोग गर्छन्, `SelVec` लाई अपडेट गर्छन्, र एकल-पङ्क्ति मूल्याङ्कनसँग सङ्गत नतिजाहरू उत्पन्न गर्छन्।
- `can_cast`, `type_class`: कम्पाइल-टाइम कास्ट म्याट्रिक्स, जसले निहित, असाइनमेन्ट र स्पष्ट कास्टहरू छुट्याउँछ।
- `FuncId`, `FUNC_BY_NAME`: `phf` पर्फेक्ट ह्यासिङ प्रयोग गर्ने अंतर्निहित फङ्सन रजिस्ट्री।
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV पुशडाउन सिमान्टिक्स निर्धारण, जुन `ExprIr` का साझा उप-अभिव्यक्तिहरूमा `O(V + E)` जटिलतासहित मेमोइज गरिएको छ।
- `SchemaHint`, `ColumnHint`: कलम र प्यारामिटरहरूका लागि स्थिर टाइप, `numeric` परिशुद्धता, र टेक्स्ट कोलेसन।

## अंतर्निहित फङ्सनहरू

- स्ट्रिङहरू: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; सबस्ट्रिङ खोज `memchr::memmem` द्वारा समर्थित छ।
- नियमित अभिव्यक्तिहरू: केवल प्रयोगकर्ता-परिभाषित regex अपरेटरहरू र `regexp_*` फङ्सनहरूले `regex` र `fancy-regex` प्रयोग गर्छन्।
- समय र UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, साथै `uuidv4` र `uuidv7`।
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, र `?` सँग सम्बन्धित फङ्सनहरू, जुन `sonic-rs` द्वारा समर्थित छन्।
- गणित र ह्यासिङ: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, र अरू पनि।
- भेक्टरहरू: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; माइक्रो-कर्नेल TiKV को `VectorFloat32` सँग सङ्गत छ।
- विस्तारित पूर्णाङ्कहरू (`i8` देखि `u128` सम्म) का लागि ओभरफ्लो र शून्यद्वारा भाग गर्ने जाँचहरू `anydb_int` लाई सुम्पिएका छन्।

## TiKV पुशडाउन

- `ExactPushable`: TiKV सँग सिमान्टिक्स पूर्णतः समान अपरेटरहरू, जसमा त्रि-मान तर्क, `IS NULL`, पूर्णाङ्क र निश्चित-लम्बाइका बाइनरी तुलनाहरू, `vec_l2_norm`, र `vec_dims` समावेश छन्।
- `GuardPushable`: निष्पादन तहले आवश्यक सर्तहरू पूरा भएको प्रमाणित गरेपछि मात्र धकेल्न सकिने। फ्लोटिङ-पोइन्ट अपरेटरहरूको लागि अपरेन्ड र परिणामहरू सीमित हुनुपर्छ; पूर्णाङ्क भागको लागि शून्य नभएको भाजक र ओभरफ्लो नहुने भागफल आवश्यक छ; भेक्टर-दूरी अपरेटरहरूको लागि `f32` सञ्चय ओभरफ्लो हुनुहुन्न; कोसाइन दूरीको लागि थप रूपमा शून्य नभएका भेक्टरहरू आवश्यक हुन्; `numeric` को लागि परिशुद्धता 38 अङ्कभन्दा बढी हुनुहुन्न।
- `LocalOnly`: TiKV सँग सुसङ्गत राख्न नसकिने अपरेटरहरू, जस्तै फ्लोट-देखि-पूर्णाङ्क रूपान्तरण, असीमित वा >38-अङ्क `numeric` मानहरू, regex `~`/`~*`, गैर-C कोलेसनहरू, `JSONB`, र `INET`, साथै `Int128`/`Uint128`/`Uuid` लिटरलहरू र TiPB कम्पाइलरले उत्सर्जन गर्न नसक्ने अप्रतिस्थापित प्यारामिटरहरू।

## अर्थशास्त्र

- त्रि-मानी तर्क: `AND` र `OR` शर्ट-सर्किट गर्छन्; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, र `NULLIF` PostgreSQL को अर्थशास्त्र पछ्याउँछन्।
- ओभरफ्लोले `22003` फिर्ता गर्छ; शून्यले भाग गर्दा `22012` फिर्ता गर्छ।
- ब्याच फिल्टरिङले परिणाम `TRUE` भएका पङ्क्तिहरू मात्र राख्छ; मौज्दात चयन भेक्टर बिटवाइज रूपमा प्रतिच्छेदन गरिन्छ।
