# anydb_expr

anydb चा शुद्ध-संगणना स्केलर अभिव्यक्ती कर्नेल.

अभिव्यक्तींचे संकलन `ExprIr` च्या एका सपाट स्लाइसमध्ये केले जाते; हाच IR शून्य-अलोकेशन एक-पंक्ती मूल्यांकन आणि `fearless_simd`-आधारित स्तंभीय मायक्रो-बॅच मूल्यांकन या दोन्हींना चालवतो. अंतर्निहित फलनांमध्ये PostgreSQL 19 मधील सामान्य स्केलर, विस्तारित पूर्णांक आणि JSONB यांचा समावेश आहे.

याचा पार्सर, कॅटलॉग किंवा स्टोरेज इंजिनशी कोणतेही अवलंबित्व नसून, डेटाबेस कनेक्शनशिवायही हे ऑफलाइन चालू शकते.

## वापर

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// स्थिर अभिव्यक्ती: 2 + 3, थेट वाचन-अधिकार क्षेत्रात असते.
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

// स्थिर-मूल्य संकलन संकलन-वेळीच पूर्ण होते.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// एक-पंक्ती मूल्यांकन: स्तंभांची मूल्ये मूल्यांकन संदर्भाद्वारे दिली जातात.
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

// स्तंभीय मूल्यांकन: हाच IR एका मायक्रो-बॅचमधील डेटा गाळतो आणि निवड वेक्टर अपडेट करतो.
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

डीफॉल्टनुसार कोणतेही बोली-विशिष्ट वैशिष्ट्ये सक्रिय केलेली नसतात; केवळ बोली-निरपेक्ष स्केलर कर्नेल आणि PostgreSQL अर्थविज्ञानच संकलित केले जाते.

- `pg`: PostgreSQL अर्थविज्ञान आणि पुशडाउन निर्धारण.
- `mariadb`: MariaDB अंकगणित, `ENUM`/`SET`, `YEAR`, वेक्टर मजकूर रूपांतरण, JSON आणि `MATCH AGAINST` मॉड्यूल.
- `oracle`: Oracle-विशिष्ट फलने, ज्यांत `NVL`, `DECODE`, `TO_CHAR`, तारीख आणि नियमित-अभिव्यक्ती शाखांचा समावेश आहे.

प्रत्येक अपस्ट्रीम क्रेट केवळ त्याच्याद्वारे प्रत्यक्षात मूल्यांकन केलेल्या SQL बोलींचाच आधार देतो; त्यामुळे Valkey आणि कंट्रोल-प्लेन बिल्डमध्ये SQL बोलींच्या अभिव्यक्तींचा संकलन केला जात नाही.

## इंटरफेस

- `ExprIr`, `ExprId`, `ExprNode`: नोड्स आणि आर्ग्युमेंट्स दोन स्वतंत्र स्लाइसमध्ये संग्रहित असलेला एक सपाट अभिव्यक्ती-वृक्ष, जो `'static const` स्थिरांकांना आणि कंपाइल-टाइम फोल्डिंगला आधार देतो.
- `EvalCtx`, `eval_row`: एका निश्चित स्टॅक फ्रेमवर पुनरावृत्तीने चालवला जाणारा एक-रांग मूल्यांकन; अंकगणित आणि तुलनांमध्ये कोणतेही अलोकेशन होत नाही.
- `eval_batch`, `eval_batch_project`: स्तंभात्मक मायक्रो-बॅच मूल्यांकन; फिल्टरिंग आणि `int4` अंकगणित प्रक्षेपणांसाठी SIMD वापरले जाते, `SelVec` अपडेट केले जाते आणि एक-रांग मूल्यांकनाशी सुसंगत निकाल मिळतात.
- `can_cast`, `type_class`: गुप्त, नियुक्ती आणि स्पष्ट कास्टमध्ये भेद करणारी कंपाइल-टाइम कास्ट मॅट्रिक्स.
- `FuncId`, `FUNC_BY_NAME`: `phf` परफेक्ट हॅशिंग वापरणारी अंतर्निहित फंक्शन रजिस्ट्री.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV पुशडाउन सेमँटिक्सचे निर्धारण, जे `ExprIr` मधील सामान्य उप-अभिव्यक्तींवर मेमोइझ्ड असून त्याची जटिलता `O(V + E)` असते.
- `SchemaHint`, `ColumnHint`: स्तंभ आणि पॅरामीटर्ससाठी स्थिर टाइप, `numeric` अचूकता आणि मजकूर कोलेशन.

## अंतर्निहित फंक्शन्स

- स्ट्रिंग्स: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; सबस्ट्रिंग शोधासाठी `memchr::memmem` वापरले जाते.
- रेग्युलर एक्सप्रेशन्स: केवळ वापरकर्त्याने परिभाषित केलेले regex ऑपरेटर्स आणि `regexp_*` फंक्शन्सच `regex` आणि `fancy-regex` वापरतात.
- वेळ आणि UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, तसेच `uuidv4` आणि `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>`, आणि `?` यांना अनुरूप फंक्शन्स, जी `sonic-rs` द्वारे सपोर्ट केलेली आहेत.
- गणित आणि हॅशिंग: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, आणि बरेच काही.
- व्हेक्टर्स: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; मायक्रो-कर्नेल TiKV च्या `VectorFloat32` शी सुसंगत आहे.
- विस्तारित पूर्णांकांसाठी (`i8` ते `u128`) ओव्हरफ्लो आणि शून्याने भागाकार तपासणी `anydb_int` कडे सोपवली जाते.

## TiKV पुशडाउन

- `ExactPushable`: अशा ऑपरेटर्स, ज्यांची सेमँटिक्स TiKV सारखी पूर्णपणे समतुल्य आहे; यात तीन-मूल्यीय लॉजिक, `IS NULL`, पूर्णांक आणि निश्चित-लांबी बिनरी तुलना, `vec_l2_norm` आणि `vec_dims` यांचा समावेश आहे.
- `GuardPushable`: कार्यान्वयन स्तराने आवश्यक अटींची पुरवा केलेल्यानंतरच पुश करता येते. फ्लोटिंग-पॉइंट ऑपरेटर्ससाठी ऑपरेंड्स आणि परिणाम दोन्ही सीमित (finite) असणे आवश्यक आहे; पूर्णांक भागाकारासाठी भाजक शून्य नसणे आणि भागाकार (quotient) अतिप्रवाहित (overflow) होऊ नये; वेक्टर-अंतर ऑपरेटर्ससाठी `f32` संचयन अतिप्रवाहित होऊ नये; कोसाइन अंतरासाठी अतिरिक्तपणे वेक्टर शून्येतर असणे आवश्यक आहे; `numeric` साठी अचूकता (precision) 38 अंकांपेक्षा जास्त नसावी.
- `LocalOnly`: TiKV शी सुसंगत ठेवता न येणारे ऑपरेटर्स, उदा. फ्लोट-तो-पूर्णांक रूपांतरण, असीमित किंवा 38 अंकांपेक्षा जास्त अंकांचे `numeric` मूल्ये, regex `~`/`~*`, गैर-C कोलेशन्स, `JSONB` आणि `INET`, तसेच `Int128`/`Uint128`/`Uuid` लिटरल्स आणि TiPB संकेतकांनी उत्सर्जित करता न येणारे अप्रतिस्थापित पॅरामीटर्स.

## अर्थशास्त्र

- त्रिमूल्य तर्कशास्त्र: `AND` आणि `OR` शॉर्ट-सर्किट करतात; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` आणि `NULLIF` हे PostgreSQL अर्थशास्त्राचे अनुसरण करतात.
- अतिप्रवाहित झाल्यास `22003` परत येते; शून्याने भागल्यास `22012` परत येते.
- बॅच फिल्टरिंगमध्ये केवळ `TRUE` परिणाम असलेल्या रो-जा राखल्या जातात; विद्यमान निवड-वेक्टरचा बिट-दर्याने छेदनबिंदू (bitwise intersection) घेतला जातो.
