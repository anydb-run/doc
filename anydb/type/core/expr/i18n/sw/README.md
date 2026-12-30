# anydb_expr

Kiini cha usemi wa skala kinachohesabu tu cha anydb.

Hisehemu hizi zinatungwa kuwa mpangilio uliolainishwa wa `ExprIr`; uwakilishi huo huo wa kati unaoendeshia tathmini ya mstari mmoja isiyo na ugawaji, pamoja na tathmini ya mikundi midogo ya safu inayotegemea `fearless_simd`. Vitendaji vilivyojengewa ndani vinajumuisha vitendaji vya kawaida vya scalar vya PostgreSQL 19, namba zilizopanuliwa, na JSONB.

Haitegemei uchambuzi, orodha au injini ya uhifadhi, na inaweza kufanya kazi nje ya mtandao bila muunganisho wa hifadhidata.

## Matumizi

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Hisehemu ya thabiti: 2 + 3, inahifadhiwa moja kwa moja katika sehemu ya kusoma tu.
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

// Ufupishaji wa maadili ya thabiti hufanywa wakati wa utungaji.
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

// Tathmini ya safu: uwakilishi huo huo wa kati hunyaga mikundi midogo na kusasisha vekta ya uchaguzi.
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

Kwa mfano kamili, tazama `examples/expr.rs`.

## Sifa

Kwa chaguo-msingi, hakuna sifa za lahaja zinazowashwa; ni viini vya scalar visivyotegemea lahaja pamoja na maana ya PostgreSQL tu ndivyo vinavyotungwa.

- `pg`: Maana ya PostgreSQL na uamuzi wa upushaji.
- `mariadb`: Hesabu za MariaDB, `ENUM`/`SET`, `YEAR`, ubadilishaji wa maandishi ya vekta, JSON, na moduli ya `MATCH AGAINST`.
- `oracle`: Vitendaji maalumu vya Oracle, vikiwemo `NVL`, `DECODE`, `TO_CHAR`, tarehe, na matawi ya misimbo ya kawaida.

Kila crate ya juu huwasha tu lahaja inayotumika kweli katika tathmini yake; kwa hiyo, ujenzi wa Valkey na wa jukwaa la udhibiti hautungii hishemu za lahaja za SQL.

## Violezo

- `ExprIr`, `ExprId`, `ExprNode`: Mti uliolainishwa wa hishemu ambapo nodi na vigezo huhifadhiwa katika mapangilio mawili tofauti, huku ikidhamini maadili ya thabiti ya `'static const` na ufupishaji wa wakati wa utungaji.
- `EvalCtx`, `eval_row`: Tathmini ya mstari mmoja inayotekelezwa kwa kurudia kwenye fremu thabiti ya staki; shughuli za hesabu na kulinganisha hazigawii kumbukumbu.
- `eval_batch`, `eval_batch_project`: Tathmini ya mikundi midogo ya safu; unyagaji na uwasilishaji wa hesabu za `int4` hutumia SIMD, husasisha `SelVec`, na hutokeza matokeo yanayolingana na tathmini ya mstari mmoja.
- `can_cast`, `type_class`: Matriki ya ubadilishaji ya wakati wa utungaji inayotumika kutofautisha ubadilishaji chafu, ubadilishaji wa uwekaji, na ubadilishaji dhahiri.
- `FuncId`, `FUNC_BY_NAME`: Orodha ya usajili wa vitendaji vilivyojengewa ndani inayotumia hashing kamili ya `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Viamuzi vya maana ya upushaji wa TiKV vinavyohifadhi kwa kumbukumbu hishemu za pamoja ndani ya `ExprIr`, kwa uchangamano wa `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Aina thabiti za safu na vigezo, usahihi wa `numeric`, na kanuni za upangaji wa maandishi.

## Vitendaji vilivyojengewa ndani

- Andishi: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; utafutaji wa sehemu za andishi unategemea `memchr::memmem`.
- Misimbo ya kawaida: Ni opereta za regex zilizobainishwa na mtumiaji pamoja na vitendaji vya `regexp_*` tu vinavyotumia `regex` na `fancy-regex`.
- Wakati na UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, pamoja na `uuidv4` na `uuidv7`.
- JSONB: Vitendaji vinavyolingana na `->`, `->>`, `#>`, `#>>`, `@>`, na `?`, vinavyotegemea `sonic-rs`.
- Hesabu na hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, na kadhalika.
- Vekta: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; kiini kidogo hiki kinalingana na `VectorFloat32` ya TiKV.
- Uchunguzi wa kupita uwezo na kugawanya kwa sifuri kwa namba zilizopanuliwa (kutoka `i8` hadi `u128`) unapelekwa kwa `anydb_int`.

## Kusukuma kwa TiKV

- `ExactPushable`: Opereta zenye maana inayolingana kabisa na ya TiKV, zikiwemo mantiki ya thamani tatu, `IS NULL`, kulinganisha namba na data za binary zenye urefu thabiti, `vec_l2_norm`, na `vec_dims`.
- `GuardPushable`: Zinaweza kupushwa tu baada ya tabaka la utekelezaji kuthibitisha kwamba masharti yanayohitajika yametimizwa. Opereta za nukta-safii zinahitaji vigezo na matokeo yote yawe maadili yenye thamani ya mwisho; kugawanya namba kunahitaji mgawo usiwe sifuri na gawio lisipite uwezo; opereta za umbali wa vekta zinahitaji kuongezeka kwa `f32` kutoweza kupita uwezo; umbali wa kosaini pia unahitaji vekta isiwe sifuri; `numeric` inahitaji usahihi usizidi bit 38.
- `LocalOnly`: Opereta ambazo maana yake haiwezi kulingana na TiKV, kama vile kubadilisha nukta-safii kuwa namba, maadili ya `numeric` yasiyo na kikomo au yaliyozidi bit 38, opereta za misimbo ya kawaida `~`/`~*`, kanuni za upangaji zisizo za C, `JSONB` na `INET`, pamoja na maadili ya `Int128`/`Uint128`/`Uuid` ambayo kiunganishi cha TiPB hakiwezi kuyatengeneza, na vigezo visivyobadilishwa.

## Maana

- Mantiki ya thamani tatu: `AND` na `OR` zinadhamini tathmini ya mfupisho; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, na `NULLIF` zinafuata maana ya PostgreSQL.
- Kupita uwezo hurejesha `22003`; kugawanya kwa sifuri hurejesha `22012`.
- Unyagaji wa vikundi huhifadhi tu mistari ambayo matokeo yake ni `TRUE`; vekta ya uchaguzi iliyopo hufanyiwa opereta ya AND ya kibiti.
