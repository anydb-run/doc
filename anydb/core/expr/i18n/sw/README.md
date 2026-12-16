# anydb_expr

Kiini cha usemi wa skala kinachohesabu tu cha anydb.

Usemi hupangiliwa kuwa kipande tambarare cha `ExprIr`; IR hiyo hiyo ndiyo inayoendesha tathmini ya mstari mmoja isiyo na ugawaji wa kumbukumbu na pia tathmini ya mikataba midogo ya safu inayotegemea `fearless_simd`. Vitendaji vilivyojengewa ndani vinahusisha usemi wa skala unaotumiwa sana wa PostgreSQL 19, namba zilizopanuliwa, na JSONB.

Haina utegemezi wowote kwa kiparsa, katalogi, au injini ya uhifadhi, na inaweza kufanya kazi nje ya mtandao bila muunganisho wa hifadhidata.

## Matumizi

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Usemi thabiti: 2 + 3, uliopo moja kwa moja katika sehemu ya kusoma tu.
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

// Kupunguza thamani thabiti hukamilika wakati wa kupangilia.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Tathmini ya mstari mmoja: thamani za safu hutolewa na muktadha wa tathmini.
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

// Tathmini ya safu: IR hiyo hiyo huchuja mkataba mdogo na kuboresha vekta ya uchaguzi.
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

Angalia `examples/expr.rs` kwa mfano kamili.

## Sifa

Kwa chaguo-msingi, hakuna sifa za dialekti zilizowashwa; ni kiini cha skeli kisichotegemei dialekti na maana za PostgreSQL pekee yanayokusanywa.

- `pg`: Maana za PostgreSQL na utambuzi wa pushdown.
- `mariadb`: Hesabu za MariaDB, `ENUM`/`SET`, `YEAR`, mabadiliko ya maandishi ya vekta, JSON, na moduli ya `MATCH AGAINST`.
- `oracle`: Funksioni za Oracle mahususi, zikiwemo `NVL`, `DECODE`, `TO_CHAR`, na matawi ya tarehe na regex.

Kila crate ya juu inawezesha tu dialekzi ambayo inakagua kwa hakika; kwa hiyo, ujenzi wa Valkey na wa plane ya udhibiti hawafungui usemi wa dialekzi za SQL.

## Violezo

- `ExprIr`, `ExprId`, `ExprNode`: mti wa usemi wa mlalo ambapo vimoja na hoja zimehifadhiwa katika vipande viwili tofauti, ikiwa na vigeu vya `'static const` na kufungwa wakati wa uundaji.
- `EvalCtx`, `eval_row`: tathmini ya mstari mmoja inayotekelezwa kwa kurudia kwenye fremu thabiti ya staki; hesabu na ulinganisho hazitengenezi nafasi yoyote ya hifadhi.
- `eval_batch`, `eval_batch_project`: tathmini ya mikrobati ya safu; kuchuja na miradi ya hesabu za `int4` hutumia SIMD, husasisha `SelVec`, na hutoa matokeo yanayolingana na tathmini ya mstari mmoja.
- `can_cast`, `type_class`: matriki ya kubadilisha wakati wa uundaji inayotofautisha kubadilisha usio dhahiri, wa kuweka, na wa wazi.
- `FuncId`, `FUNC_BY_NAME`: saraka ya vitendaji vilivyojengewa ndani inayotumia uchaji kamili wa `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: uamuzi wa maana za kusukuma kwa TiKV, uliohifadhiwa kwa kutumia sehemu ndogo zinazofanana katika `ExprIr` kwa uchanganyiki wa `O(V + E)`.
- `SchemaHint`, `ColumnHint`: aina thabiti, usahihi wa `numeric`, na uwekanyaji wa maandishi kwa safu na vigezo.

## Vitendaji vilivyojengewa ndani

- Nyenzo: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; utafutaji wa sehemu ya nyenzo unategemea `memchr::memmem`.
- Usemi wa kawaida: ni waendeshaji wa regex waliowekwa na mtumiaji pamoja na vitendaji vya `regexp_*` pekee vinavyotumia `regex` na `fancy-regex`.
- Wakati na UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, pamoja na `uuidv4` na `uuidv7`.
- JSONB: vitendaji vinavyolingana na `->`, `->>`, `#>`, `#>>`, `@>`, na `?`, vinavyotegemea `sonic-rs`.
- Hesabu na uchaji: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, na vinginevyo.
- Vectori: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; kiini kidogo kinalingana na `VectorFloat32` ya TiKV.
- Ukaguzi wa kupita uwezo na kugawanya kwa sifuri kwa nambari kamili zilizopanuliwa (`i8` hadi `u128`) zimeelekwa kwa `anydb_int`.

## Kusukuma kwa TiKV

- `ExactPushable`: waendeshaji ambao maana zao zinalingana kabisa na za TiKV, ikiwa pamoja na mantiki ya thamani tatu, `IS NULL`, ulinganisho wa nambari kamili na vigezo vya binary zenye urefu thabiti, `vec_l2_norm`, na `vec_dims`.
- `GuardPushable`: inaweza kusukumwa baada tu ya tabaka la utekelezaji kuthibitisha masharti yanayohitajika. Vifaa vya hesabu za nukta-uelea vinahitaji viingizo na matokeo kuwa zima; kugawanya nambari kamili kunahitaji mgawo usio sifuri na gawio lisilozidi uwezo; vifaa vya umbali wa vekta vinahitaji ushuru wa `f32` usizidi uwezo; umbali wa kosaini pia unahitaji vekta zisizo sifuri; `numeric` inahitaji usahihi usiopita tarakimu 38.
- `LocalOnly`: vifaa visivyoweza kudumisha ulinganifu na TiKV, kama vile ubadilishaji wa nukta-uelea kuwa nambari kamili, thamani za `numeric` zisizo na kikomo au zenye tarakimu >38, regex `~`/`~*`, mpangilio usio wa C, `JSONB` na `INET`, pamoja na literali za `Int128`/`Uint128`/`Uuid` na vigezo visivyobadilishwa ambavyo kinachochakaza cha TiPB hakiwezi kuzitoa.

## Maana

- Umantiki wa thamani tatu: `AND` na `OR` huzima mapema; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` na `NULLIF` hufuata mantiki ya PostgreSQL.
- Uzidi wa uwezo hurejesha `22003`; kugawanya kwa sifuri hurejesha `22012`.
- Uchujaji wa kikundi huhifadhi tu safu ambazo matokeo yake ni `TRUE`; vekta ya uchaguzi iliyopo hupatikana kwa kukatiza kwa biti.
