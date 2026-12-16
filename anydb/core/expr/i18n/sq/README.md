# anydb_expr

Thelbi i shprehjeve skalarë me llogaritje të pastër i anydb.

Shprehjet kompjilohen në një fettë të sheshtë të `ExprIr`; i njëjti IR udhëzon si vlerësimin me një rresht pa alokim, ashtu edhe vlerësimin mikrobazë kolonarë të bazuar në `fearless_simd`. Funksionet e integruara mbulojnë skalarët e zakonshëm të PostgreSQL 19, numrat e zgjeruar dhe JSONB.

Nuk ka varësi nga asnjë parser, katalog ose motor ruajtjeje dhe mund të ekzekutohet jashtë rrjetit pa lidhje me bazën e të dhënave.

## Përdorimi

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Shprehje konstante: 2 + 3, ndodhet drejtpërdrejt në segmentin vetëm për lexim.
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

// Palosja e konstanteve përfundon gjatë kohës së kompjilimit.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Vlerësimi me një rresht: vlerat e kolonave sigurohen nga konteksti i vlerësimit.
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

// Vlerësimi kolonarë: i njëjti IR filtron një mikrobazë dhe përditëson vektorin e përzgjedhjes.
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

Shihni `examples/expr.rs` për një shembull të plotë.

## Karakteristikat

Në mënyrë të parazgjedhur, nuk aktivizohet asnjë karakteristikë e dialektit; kompjilohen vetëm thelbi skalar i pavarur nga dialekti dhe semantika e PostgreSQL.

- `pg`: Semantika e PostgreSQL dhe përcaktimi i shtytjes poshtë.
- `mariadb`: Aritmetika e MariaDB, `ENUM`/`SET`, `YEAR`, shndërrimi i tekstit vektorial, JSON dhe moduli `MATCH AGAINST`.
- `oracle`: Funksione specifike të Oracle, duke përfshirë `NVL`, `DECODE`, `TO_CHAR`, degët e datës dhe të shprehjeve të rregullta.

Çdo kargo sipërme aktivizon vetëm dialektet që vlerëson në të vërtetë; për rrjedhojë, ndërtimet e Valkey dhe të planit të kontrollit nuk kompjilojnë shprehje të dialekteve SQL.

## Ndërfaqe

- `ExprIr`, `ExprId`, `ExprNode`: një pemë e sheshtë shprehjesh, ku nyjet dhe argumentet ruhen në dy feta të veçanta, duke mbështetur konstantet `'static const` dhe palosjen gjatë kohës së kompjilimit.
- `EvalCtx`, `eval_row`: vlerësimi i një rreshti të vetëm, i ekzekutuar në mënyrë përsëritëse mbi një kuadër fikst staku; veprimet aritmetike dhe krahasimet nuk bëjnë asnjë alokim.
- `eval_batch`, `eval_batch_project`: vlerësimi në mikro-batqe kolonare; filtrimi dhe projeksionet aritmetike me `int4` përdorin SIMD, përditësojnë `SelVec` dhe prodhojnë rezultate të përputhshme me vlerësimin e një rreshti të vetëm.
- `can_cast`, `type_class`: një matricë e konvertimeve përcaktuar në kohën e kompjilimit, që dallon konvertimet implikite, të caktimit dhe eksplicite.
- `FuncId`, `FUNC_BY_NAME`: një regjistër i integruar funksionesh që përdor hashimin e përsosur `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: përcaktimi i semantikës së shtytjes në TiKV, i memorizuar mbi nënshprehjet e përbashkëta në `ExprIr` me kompleksitet `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipi statik, precizioni `numeric` dhe kollacioni i tekstit për kolonat dhe parametrat.

## Funksione të integruara

- Varëzat: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; kërkimi i nënvarëzave mbështetet nga `memchr::memmem`.
- Shprehjet e rregullta: vetëm operatorët regex të përcaktuar nga përdoruesi dhe funksionet `regexp_*` përdorin `regex` dhe `fancy-regex`.
- Koha dhe UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, si edhe `uuidv4` dhe `uuidv7`.
- JSONB: funksionet që korrespondojnë me `->`, `->>`, `#>`, `#>>`, `@>` dhe `?`, të mbështetura nga `sonic-rs`.
- Matematika dhe hashimi: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` dhe më shumë.
- Vektorët: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikro-kerneli është në përputhje me `VectorFloat32` të TiKV.
- Kontrollat e tekalimit dhe të pjesëtimit me zero për numrat e plotë të zgjeruar (nga `i8` deri në `u128`) i delegohen `anydb_int`.

## Shtytja në TiKV

- `ExactPushable`: operatorët të cilëve semantika u është plotësisht e barabartë me TiKV, duke përfshirë logjikën me vlera të tria, `IS NULL`, krahasimet e numrave të plotë dhe të binarëve me gjatësi të fiksuar, `vec_l2_norm` dhe `vec_dims`.
- `GuardPushable`: shtyhet vetëm pasi shtresa e ekzekutimit vërteton kushtet e kërkuara. Operatorët me pikë lëvizëse kërkojnë që operandët dhe rezultatet të jenë të fundëm; pjesëtimi me numra të plotë kërkon një pjesëtues jozero dhe një kokuent që nuk depërdor; operatorët e largësisë vektoriale kërkojnë që grumbullimi i `f32` të mos depërdorë; largësia e kosinusit kërkon gjithashtu vektorë jozero; `numeric` kërkon saktësi që nuk tekalon 38 shifra.
- `LocalOnly`: operatorë që nuk mund të mbahen në përputhje me TiKV-në, si shndërrimi nga numri me pikë lëvizëse në numër të plotë, vlerat `numeric` të pakufizuara ose me më shumë se 38 shifra, shprehjet e rregullta `~`/`~*`, bashkërendimet jo-C, `JSONB` dhe `INET`, si edhe literalet `Int128`/`Uint128`/`Uuid` dhe parametrat e pazëvendësuar që kompilatori TiPB nuk i emeton.

## Semantika

- Logjika me tri vlera: `AND` dhe `OR` ndërpriten herët; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` dhe `NULLIF` ndjekin semantikën e PostgreSQL.
- Depërdorimi kthen `22003`; pjesëtimi me zero kthen `22012`.
- Filtrimi në grupe mban vetëm rreshtat me rezultat `TRUE`; një vektor ekzistues përzgjedhjeje ndërthuret bit për bit.
