# anydb_expr

Kiini cha usemi wa skali wa hisabati tu cha anydb.

Usemi hupangwa kuwa vipande vya tambarare vya `ExprIr`; IR hiyo hiyo huendesha kwa wakati mmoja tathmini ya mstari mmoja isiyo na ugawaji na tathmini ya mikundi midogo ya safu inayotegemea `fearless_simd`. Vitendaji vilivyojengewa ndani vinahusisha skali zinazotumiwa sana za PostgreSQL 19, namba za ziada na JSONB.

Haitegemei uchambuzi, orodha au injini ya uhifadhi, hivyo inaweza kufanya kazi nje ya mtandao bila muunganisho wa hifadhidata.

## Matumizi

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Usemi wa konstanti: 2 + 3, huhifadhiwa moja kwa moja katika sehemu ya kusoma tu.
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

// Kupunguza konstanti hukamilika wakati wa upangaji.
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

// Tathmini ya safu: IR hiyo hiyo huchuja mikundi midogo na kusasisha vekta ya uchaguzi.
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

Mfano kamili upo katika `examples/expr.rs`.

## Sifa

Kwa chaguo-msingi, hakuna sifa za dialekti zinazowashwa; ni kiini cha skali kisichotegemea dialekti na semantiki ya PostgreSQL tu ndizo zinazopangwa.

- `pg`: Semantiki ya PostgreSQL na uamuzi wa kushusha masharti.
- `mariadb`: Hisabati za MariaDB, `ENUM`/`SET`, `YEAR`, ubadilishaji wa maandishi ya vekta, JSON na moduli ya `MATCH AGAINST`.
- `oracle`: Vitendaji maalumu vya Oracle, vikiwemo `NVL`, `DECODE`, `TO_CHAR`, tarehe na matawi ya usemi wa kawaida.

Crate kila moja ya tabaka la juu huwasha dialekti inayohitajika tu kwa tathmini yake; kwa hiyo Valkey na ujenzi wa uso wa udhibiti hawapangi usemi wa dialekti ya SQL.

## Vizio

- `ExprIr`, `ExprId`, `ExprNode`: Mti wa usemi uliotambararishwa, ambapo vifungu na vigezo huhifadhiwa katika vipande viwili; huunga mkono konstanti za `'static const` na kupunguza wakati wa upangaji.
- `EvalCtx`, `eval_row`: Tathmini ya mstari mmoja inayotekelezwa kwa kurudia kutumia fremu thabiti ya steji; hisabati na ulinganishaji havigawaji kumbukumbu.
- `eval_batch`, `eval_batch_project`: Tathmini ya mikundi midogo ya safu; uchujaji na uwasilishaji wa hisabati ya `int4` hutumia SIMD na kusasisha `SelVec`; matokeo yanalingana na ya tathmini ya mstari mmoja.
- `can_cast`, `type_class`: Matriki ya ubadilishaji ya wakati wa upangaji, inayotofautisha ubadilishaji wa kujitegemea, wa kutoa thamani na wa wazi.
- `FuncId`, `FUNC_BY_NAME`: Orodha ya vitendaji vilivyojengewa ndani iliyorekodiwa kwa chaguo-msingi cha `phf` cha hashi kamili.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Uamuzi wa semantiki ya kushusha masharti ya TiKV, unaohifadhi kwa kumbukumbu sehemu za pamoja za `ExprIr` na wenye uchangamfu wa `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Aina thabiti za safu na vigezo, usahihi wa `numeric` na kanuni za upangaji wa maandishi.

## Vitendaji vilivyojengewa ndani

- Mafuniko: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; utafutaji wa sehemu ya funiko hutumia `memchr::memmem`.
- Usemi wa kawaida: Ni opereta za kawaida zinazoongezwa na mtumiaji pamoja na vitendaji vya `regexp_*` tu vinavyotumia `regex` na `fancy-regex`.
- Wakati na UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, pamoja na `uuidv4` na `uuidv7`.
- JSONB: Vitendaji vinavyolingana na `->`, `->>`, `#>`, `#>>`, `@>` na `?`, vinavyotegemea `sonic-rs`.
- Hisabati na hashi: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` na vinginevyo.
- Vekta: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; viini vyake vya mikro vinalingana na `VectorFloat32` ya TiKV.
- Uchunguzi wa kujazana na kugawanya kwa sifuri wa namba za ziada `i8` hadi `u128` huamuliwa na `anydb_int`.

## Kushusha masharti kwa TiKV

- `ExactPushable`: Opereta ambazo semantiki yake inalingana kikamilifu na mantiki ya thamani tatu, `IS NULL`, ulinganishaji wa namba kamili na binari yenye urefu thabiti, `vec_l2_norm`, `vec_dims` na nyinginezo.
- `GuardPushable`: Inahitaji tabaka la utekelezaji kuthibitisha masharti kabla ya kushushwa. Opereta za nukta-songe zinahitaji operendi na matokeo yawe na kikomo; ugawaji wa namba kamili unahitaji kigawaji kisiwe sifuri na gawio lisijazu; umbali wa vekta unahitaji jumla ya `f32` isijaze; umbali wa kosaini pia unahitaji vekta isiyo sifuri; `numeric` inahitaji usahihi usizidi 38.
- `LocalOnly`: Opereta zisizowezi kubaki zikilingana na TiKV: kugeuza nukta-songe kuwa namba kamili, `numeric` isiyo na kikomo au yenye zaidi ya 38, regex `~`/`~*`, kanuni za upangaji zisizo za C, `JSONB` na `INET`, pamoja na litewali za `Int128`/`Uint128`/`Uuid` na vigezo visivyobadilishwa ambazo kizibaji cha TiPB hakiwezi kutekeleza.

## Maana

- Lojia ya thamani tatu: `AND` na `OR` zinatumia mfumo wa kufupisha; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` zinalingana na PostgreSQL.
- Ujazo unarudisha `22003`, kugawanya kwa sifuri unarudisha `22012`.
- Kuchuja kwa kundi huhifadhi tu mistari ambayo matokeo yake ni `TRUE`; vekta ya uteuzi iliyoipo tayari inachanganywa kwa kufanana kwa biti.
