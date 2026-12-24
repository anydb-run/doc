# anydb_expr

Thelbi i shprehjeve skalarë me llogaritje të pastër i anydb.

Shprehjet kompilohen si fërgim i sheshtë i `ExprIr`; i njëjti përfaqësim i mesëm shoqëron si vlerësimin me alokim zero për rreshe të vetme, ashtu edhe vlerësimin kolonal në mikro-batcha bazuar në `fearless_simd`. Funksionet e brendshme përfshijnë skolarët e zakonshëm të PostgreSQL 19, numrat e zgjeruar të plotë dhe JSONB.

Nuk varet nga parësues, katalog a inxhinier ruajtjeje dhe mund të funksionojë offline pa lidhje me bazë të dhënash.

## Përdorim

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Shprehje konstante: 2 + 3, rezidon drejtë në segmentin vetëm-për-lexim.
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

// Thjeshtimi i konstanteve kryhet në kohën e kompilimit.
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

// Vlerësim kolonal: i njëjti përfaqësim i mesëm filtron mikro-batchat dhe përditëson vektorin e përzgjedhjes.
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

Për shembull të plotë, shihni `examples/expr.rs`.

## Karakteristikat

Natyrisht asnjë veçori dialekti nuk aktivizohet; kompilohen vetëm kernel-t skolarë të pavarur nga dialekti dhe semantika të PostgreSQL.

- `pg`: semantika të PostgreSQL dhe vendimmarrja për pushdown.
- `mariadb`: aritmetika MariaDB, `ENUM`/`SET`, `YEAR`, konvertimet vektoriale të tekstit, JSON dhe moduli `MATCH AGAINST`.
- `oracle`: funksione të veçanta për Oracle, përfshirë `NVL`, `DECODE`, `TO_CHAR`, degët për datat dhe shprehjet e rregullta.

Çdo crate i lartë aktivizon vetëm dialektin që ai vërtet e vlerëson; prandaj ndërtimet e Valkey dhe të planshëm të kontrollit nuk kompilojnë shprehje dialekti SQL.

## Ndërfaqe

- `ExprIr`, `ExprId`, `ExprNode`: një pemë e sheshtë shprehjesh, ku nyjet dhe argumentet ruhen në dy fërgime të veçanta, me mbështetje për konstante `'static const` dhe thjeshtim në kohën e kompilimit.
- `EvalCtx`, `eval_row`: vlerësim i rresheve të vetme me ekzekutim iterativ mbi një kornizë të fiksuar të stackut; operacionet aritmetike dhe krahasimet nuk alokojnë memoria.
- `eval_batch`, `eval_batch_project`: vlerësim kolonal në mikro-batcha; filtrimi dhe projeksioni i aritmetikës `int4` përdorin SIMD, përditësojnë `SelVec` dhe gjenerojnë rezultate të përshtatshme me vlerësimin e rresheve të vetme.
- `can_cast`, `type_class`: një matricë konvertimeje në kohën e kompilimit, që dallon konvertime implícite, të caktuara dhe të eksplicita.
- `FuncId`, `FUNC_BY_NAME`: regjistër funksionesh të brendshme me hash përsosur `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: vendimmarrës për semantikat e pushdown të TiKV, me memorizim të nën-shprehjeve të përbashkëta brenda `ExprIr`, me kompleksitet `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipet statike të kolonave dhe argumenteve, saktësia `numeric` dhe renditjet e tekstit.

## Funksione të integruara

- Vargje teksti: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; kërkimi i nënvargjeve mbështetet nga `memchr::memmem`.
- Shprehje të rregullta: vetëm operatorët regex të përcaktuar nga përdoruesi dhe funksionet `regexp_*` përdorin `regex` dhe `fancy-regex`.
- Koha dhe UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, si dhe `uuidv4` dhe `uuidv7`.
- JSONB: funksionet për `->`, `->>`, `#>`, `#>>`, `@>` dhe `?`, të mbështetuara nga `sonic-rs`.
- Matematikë dhe hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` etj.
- Vektorë: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokerneli përputhen me `VectorFloat32` të TiKV.
- Kontrollat për mbipopim dhe pjesëtim me zero për numrat e zgjeruar të plotë (`i8` deri në `u128`) delegohen te `anydb_int`.

## Shtytja në TiKV

- `ExactPushable`: operatorët me semantikë plotësisht ekuivalente me TiKV, përfshirë logjikën me tre vlera, `IS NULL`, krahasimet e numrave të plotë dhe të binareve me gjatësi të fiksuar, `vec_l2_norm` dhe `vec_dims`.
- `GuardPushable`: pushdown vetëm kur shtresa e ekzekutimit dëshmon se kushtet e kërkuara plotësohen. Operatorët me numra me pikëzhyrje kërkojnë që operandidet dhe rezultati të jenë vlera të kufizuara; pjesëtimi me numra të plotë kërkon pjesëtues jo-zero dhe shembash që nuk mbipopon; operatorët e distancës vektoriale kërkojnë që akumulimi `f32` të mos mbipopojë; distanca kosinuse kërkon gjithashtu që vektori të jetë jo-zero; `numeric` kërkon saktësi deri në 38 vende.
- `LocalOnly`: operatorët që nuk mund të mbajnë semantikë të përshtatshme me TiKV, si konvertimi numrash me pikëzhyrje në numra të plotë, vlerat `numeric` pa kufij ose më shumë se 38 vende, shprehjet e rregullta `~`/`~*`, renditjet jo-C, `JSONB` dhe `INET`, si dhe literalët `Int128`/`Uint128`/`Uuid` që kompiluesi TiPB nuk i gjeneron dhe argumentet e papërcaktuara.

## Semantika

- Logjika me tre vlera: `AND` dhe `OR` mbështesin vlerësim me shkurtim; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` dhe `NULLIF` ndjekin semantikat e PostgreSQL.
- Mbipopimi kthen `22003`; pjesëtimi me zero kthen `22012`.
- Filtrimi në batch ruan vetëm rreshtet me rezultat `TRUE`; vektori ekzistues i përzgjedhjes kryen operacion AND bit-për-bit.
