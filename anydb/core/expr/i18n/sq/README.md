# anydb_expr

Bërthama e shprehjeve skalarë me llogaritje të pastër anydb.

Shprehjet kompjilohen në një fett të sheshtë `ExprIr`; e njëjta IR drejton njëkohësisht vlerësimin në një rresht pa alokim dhe vlerësimin mikrobarkodues kolonal bazuar në `fearless_simd`. Funksionet e integruara mbulojnë skalarët e zakonshëm të PostgreSQL 19, numrat e plotë të zgjeruar dhe JSONB.

Nuk varet nga analizuesi, katalogu apo motori i ruajtjes; mund të ekzekutohet jashtë vijës pa lidhje me bazën e të dhënave.

## Përdorimi

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Shprehje konstante: 2 + 3, vendoset drejtpërdrejt në segmentin vetëm lexues.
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

// Palosja e konstanteve përfundon gjatë kompjilimit.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Vlerësimi në një rresht: vlerat e kolonës sigurohen nga konteksti i vlerësimit.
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

// Vlerësimi kolonal: e njëjta IR filtron mikrobarkodet dhe përditëson vektorin e përzgjedhjes.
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

Shembullin e plotë shihni në `examples/expr.rs`.

## Karakteristikat

Në mënyrë të parazgjedhur nuk aktivizohet asnjë karakteristikë dialektore; kompjilohen vetëm bërthamat skalarë të pavarura nga dialekti dhe semantika e PostgreSQL.

- `pg`: Semantika e PostgreSQL dhe përcaktimi i shtytjes.
- `mariadb`: Aritmetika e MariaDB, `ENUM`/`SET`, `YEAR`, shndërrimet e vektorëve tekstile, JSON dhe moduli `MATCH AGAINST`.
- `oracle`: Funksionet specifike të Oracle, duke përfshirë `NVL`, `DECODE`, `TO_CHAR`, datat dhe degët e shprehjeve të rregullta.

Cdo crate i nivelit të lartë aktivizon vetëm dialektin që përdor realisht për vlerësim; për këtë arsye, ndërtimi i Valkey dhe i shtresës së kontrollit nuk kompjilon shprehjet dialektore SQL.

## Ndërfaqet

- `ExprIr`, `ExprId`, `ExprNode`: Pemë shprehjesh të sheshta, ku nyjet dhe argumentet ruhen në dy feta të ndara; mbështesin konstantet `'static const` dhe palosjen gjatë kompjilimit.
- `EvalCtx`, `eval_row`: Vlerësimi në një rresht, duke përdorur një kuadër staku të fiksuar për ekzekutim iterativ; aritmetika dhe krahasimet nuk alokojnë kujtesë.
- `eval_batch`, `eval_batch_project`: Vlerësimi mikrobarkodues kolonal; filtrimi dhe projektimi aritmetik me `int4` përdorin SIMD, përditësojnë `SelVec` dhe japin rezultate të njëjta me vlerësimin në një rresht.
- `can_cast`, `type_class`: Matrica shndërrimi gjatë kompjilimit, që dallon shndërrimet implikite, të cilituara dhe eksplicite.
- `FuncId`, `FUNC_BY_NAME`: Regjistri i funksioneve të integruara me hashim të përsosur `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Përcaktimi i semantikës së shtytjes në TiKV, me memorizim të nënshprehjeve të përbashkëta të `ExprIr`, me kompleksitet `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Llojet statike të kolonave dhe argumenteve, saktësia e `numeric` dhe rregullat e renditjes tekstile.

## Funksionet e integruara

- Varje: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; kërkimi i nënvarjeve bazohet në `memchr::memmem`.
- Shprehje të rregullta: Vetëm operatorët e përdoruesit të shprehjeve të rregullta dhe funksionet `regexp_*` përdorin `regex` dhe `fancy-regex`.
- Koha dhe UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, si dhe `uuidv4` dhe `uuidv7`.
- JSONB: Funksionet përkatëse për `->`, `->>`, `#>`, `#>>`, `@>`, `?`, të bazuara në `sonic-rs`.
- Matematikë dhe hashim: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` etj.
- Vektorë: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrobërthamat përputhen me `VectorFloat32` të TiKV.
- Kontrolli i mbipopullimit dhe i pjesëtimit me zero për numrat e plotë të zgjeruar nga `i8` deri në `u128` i delegohet `anydb_int`.

## Shtytja në TiKV

- `ExactPushable`: Operatorë me semantikë plotësisht të barabartë, përfshirë logjikën me tri vlera, `IS NULL`, krahasimet e numrave të plotë dhe të binarëve me gjatësi të fiksuar, si dhe `vec_l2_norm` dhe `vec_dims`.
- `GuardPushable`: Mund të shtyhen vetëm pasi shtresa e ekzekutimit vërteton kushtet. Operatorët me pikë të lëvizshme kërkojnë që argumentet dhe rezultati të jenë të fundëm; pjesëtimi i numrave të plotë kërkon që pjestuesi të mos jetë zero dhe pjesëtuesi të mos mbipopullohet; largësitë vektoriale kërkojnë që mbledhja e `f32` të mos mbipopullohet; largësia kosinore kërkon gjithashtu vektorë jozero; `numeric` kërkon që saktësia të mos tejkalojë 38.
- `LocalOnly`: Operatorë që nuk mund të ruajnë përputhshmëri me TiKV, si shndërrimi i pikës së lëvizshme në numër të plotë, `numeric` pa kufi ose me më shumë se 38 shifra, `~`/`~*` me shprehje të rregullta, rregulla renditjeje që nuk janë C, `JSONB` dhe `INET`, si dhe letra `Int128`/`Uint128`/`Uuid` dhe argumente të pazëvendësuara që kompilatori TiPB nuk i zbaton.

## Semantika

- Logjikë me tri vlera: `AND` dhe `OR` ndërpriten kur mundësohet; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` përputhen me PostgreSQL.
- Mbipopullimi kthen `22003`, ndërsa pjesëtimi me zero kthen `22012`.
- Filtrimi në grupe mban vetëm rreshtat me rezultat `TRUE`; vektorët ekzistues të përzgjedhjes ndërthuren me AND bitë.
