# anydb_expr

anydb चा शुद्ध-संगणना स्केलर अभिव्यक्ती कर्नेल.

एक्सप्रेशन्स `ExprIr` च्या फ्लॅट स्लिस्मध्ये कम्पाइल केल्या जातात; त्याच मध्यांतर प्रतिनिधित्वामुळे शून्य-allocation एक-रेष मूल्यांकन आणि `fearless_simd`-आधारित कॉलम-आधारित सूक्ष्म-बॅच मूल्यांकन हे दोन्ही चालू ठेवले जाते. इन-बिल्ट फंक्शन्स सामान्य PostgreSQL 19 स्केलर, विस्तारित पूर्णांक आणि JSONB यांचा समावेश करतात.

यात पार्सर, कॅटलॉग किंवा स्टोरेज इंजिनवर अवलंबून नसते, त्यामुळे डेटाबेस कनेक्शनशिवाय ऑफलाइन चालवता येते.

## वापरा

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// स्थिर अभिव्यक्ती: 2 + 3, ही थेट read-only segment मध्ये राहते.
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

// Constant folding कम्पायल-टाइमाला पूर्ण होते.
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

// कॉलम-आधारित मूल्यांकन: त्याच मध्यांतर प्रतिनिधित्वामुळे सूक्ष्म-बॅचवर फिल्टरिंग करून selection vector अपडेट केला जातो.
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

डफॉल्टने कोणतेही डायलेक्ट फीचर्स सक्षम केलेले नाहीत; फक्त डायलेक्ट-निर्धारात्मक स्केलर कर्नेल आणि PostgreSQL सेमेंटिक्स कम्पाइल केली जातात.

- `pg`: PostgreSQL सेमेंटिक्स आणि pushdown निर्णय.
- `mariadb`: MariaDB अंकगणित, `ENUM`/`SET`, `YEAR`, vector text conversion, JSON आणि `MATCH AGAINST` मॉड्यूल.
- `oracle`: Oracle-निर्दिष्ट फंक्शन्स, ज्यामध्ये `NVL`, `DECODE`, `TO_CHAR`, तारीक आणि regex शाखांचा समावेश आहे.

प्रत्येक upstream crate फक्त त्याच्या प्रत्यक्ष मूल्यांकन होणाऱ्या डायलےक्टला सक्षम करते; त्यामुळे Valkey आणि control plane build मध्ये SQL डायलेक्ट एक्सप्रेशन्स कम्पाइल केल्या जात नाहीत.

## इंटरफेस

- `ExprIr`, `ExprId`, `ExprNode`: एक फ्लॅट एक्सप्रेशन ट्री, जिथे nodes आणि parameters दोन स्वतंत्र स्लिस्मध्ये साठवले जातात, ज्यामुळे `'static const` स्थिरांक आणि कम्पायल-टाइम constant folding समर्थित.
- `EvalCtx`, `eval_row`: स्थिर stack frame वर iterative execution करणारी एक-रेष मूल्यांकन; अंकगणितीय आणि तुलनात्मक ऑपरेशन मेमरी allocate करत नाहीत.
- `eval_batch`, `eval_batch_project`: कॉलम-आधारित सूक्ष्म-बॅच मूल्यांकन; फिल्टरिंग आणि `int4` अंकगणितीय projection SIMD वापरतात, `SelVec` अपडेट करतात, आणि एक-रेष मूल्यांकनाशी सुसंगत परिणाम निर्माण करतात.
- `can_cast`, `type_class`: एक कम्पायल-टाइम cast matrix, जो implicit conversion, assignment conversion आणि explicit conversion यांना विभाजित करतो.
- `FuncId`, `FUNC_BY_NAME`: `phf` perfect hashing वापरणाऱ्या इन-बिल्ट फंक्शन रजिस्ट्री.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: `ExprIr` मधील सामायिक उप-एक्सप्रेशनसाठी memoized TiKV pushdown सेमेंटिक्स निर्णायक, जटिलता `O(V + E)`.
- `SchemaHint`, `ColumnHint`: कॉलम्स आणि parameters च्या स्थिर types, `numeric` precision आणि text collation.

## अंतर्निहित फंक्शन्स

- स्ट्रिंग्स: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; substring search `memchr::memmem` द्वारे समर्थित.
- Regex: फक्त वापरकर्ता-व्याख्याकृत regex operators आणि `regexp_*` फंक्शन्स `regex` आणि `fancy-regex` वापरतात.
- वेळ आणि UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, तसेच `uuidv4` आणि `uuidv7`.
- JSONB: `->`, `->>`, `#>`, `#>>`, `@>` आणि `?` शी संबंधित फंक्शन्स, `sonic-rs` द्वारे समर्थित.
- गणित आणि hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` इत्यादी.
- व्हेक्टर: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; micro-kernel TiKV च्या `VectorFloat32` शी सुसंगत.
- विस्तारित पूर्णांक (`i8` ते `u128`) ची overflow आणि division-by-zero तपासणी `anydb_int` ला सोपवली आहे.

## TiKV पुशडाउन

- `ExactPushable`: TiKV सह पूर्णपणे समतुल्य सेमेंटिक्स असलेले operators, ज्यामध्ये three-valued logic, `IS NULL`, पूर्णांक आणि fixed-length binary तुलना, `vec_l2_norm` आणि `vec_dims` यांचा समावेश आहे.
- `GuardPushable`: फक्त execution layer ने आवश्यक अटी पूर्ण झाल्याचे सिद्ध केल्यावरच pushdown करता येते. Float operators साठी operands आणि result दोन्ही finite values असणे आवश्यक; integer division साठी divisor zero नसणे आणि quotient overflow न होणे आवश्यक; vector distance operators साठी `f32` accumulation overflow न होणे आवश्यक; cosine distance साठी vector zero नसणे आवश्यक; `numeric` साठी precision 38 digits पेक्षा जास्त नसावी.
- `LocalOnly`: TiKV सह सेमेंटिक्स एकसारखे ठेवता न येणारे operators, जसे की float ते int cast, unbounded किंवा 38 digits पेक्षा जास्त असलेले `numeric` values, regex `~`/`~*`, non-C collation, `JSONB` आणि `INET`, तसेच TiPB compiler निर्माण करू न शकणारे `Int128`/`Uint128`/`Uuid` literals आणि un-substituted parameters.

## अर्थशास्त्र

- Three-valued logic: `AND` आणि `OR` short-circuit evaluation समर्थित करतात; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` आणि `NULLIF` PostgreSQL सेमेंटिक्सनुसार असतात.
- Overflow `22003` परतवतो; division-by-zero `22012` परतवते.
- Batch filtering फक्त `TRUE` परिणाम असलेल्या रांगा जपते; आधीच असलेला selection vector bitwise AND ने जोडला जातो.
