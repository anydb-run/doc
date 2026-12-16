# anydb_expr

Den rene beregningskern for skalærbudtryk i anydb.

Udtryk kompileres til en flad sektion af `ExprIr`; den samme IR driver både evaluering af enkelte rækker uden allokering og `fearless_simd`-baseret evaluering af mikrobatches i kolonneform. Indbyggede funktioner dækker almindelige PostgreSQL 19-skalarer, udvidede heltal og JSONB.

Den har ingen afhængighed af en parser, katalog eller lagringsmotor og kan køre offline uden en databaseforbindelse.

## Brug

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantudtryk: 2 + 3, ligger direkte i det læsebeskyttede segment.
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

// Konstantfoldning gennemføres ved kompilering.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Evaluering af enkelte rækker: kolonneværdierne leveres af evalueringskonteksten.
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

// Kolonneevaluering: den samme IR filtrerer en mikrobatch og opdaterer selektionsvektoren.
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

Se `examples/expr.rs` for et komplet eksempel.

## Funktioner

Som standard er ingen dialektfunktioner aktiverede; kun den dialektuafhængige skalærkern og PostgreSQL-semantikken kompileres.

- `pg`: PostgreSQL-semantik og pushdown-bestemmelse.
- `mariadb`: MariaDB-regnearitmetik, `ENUM`/`SET`, `YEAR`, vektortekstkonvertering, JSON og `MATCH AGAINST`-modulet.
- `oracle`: Oracle-specifikke funktioner, herunder `NVL`, `DECODE`, `TO_CHAR`, dato- og regulære-udtryksgrene.

Hver upstream-kasse aktiverer kun de dialekter, den faktisk evaluerer; Valkey- og kontrolplanebyggerier kompilerer derfor ikke SQL-dialekuttryk.

## Grænseflader

- `ExprIr`, `ExprId`, `ExprNode`: et fladt udtrykstræ, hvor knuder og argumenter lagres i to separate slices, med understøttelse af `'static const`-konstanter og kompileringstidsfoldning.
- `EvalCtx`, `eval_row`: evaluering af én række udført iterativt på en fast stakramme; aritmetik og sammenligninger foretager ingen allokeringer.
- `eval_batch`, `eval_batch_project`: evaluering af kolonnebaserede mikrobatcher; filtrering og `int4`-aritmetiske projektioner anvender SIMD, opdaterer `SelVec` og producerer resultater, der er konsistente med evaluering af én række.
- `can_cast`, `type_class`: en kompileringstidskastematrix, der skelner mellem implícitte, tildelings- og eksplicitte kaster.
- `FuncId`, `FUNC_BY_NAME`: et indbygget funktionsregister, der anvender `phf`-perfekt hashing.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: bestemmelse af TiKV-pushdown-semantik, memoiseret over fælles deludtryk i `ExprIr` med kompleksiteten `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statisk type, `numeric`-præcision og tekstcollationering for kolonner og parametre.

## Indbyggede funktioner

- Strengfunktioner: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; søgning efter substringer understøttes af `memchr::memmem`.
- Regulære udtryk: kun brugerdefinerede regex-operatorer og `regexp_*`-funktioner anvender `regex` og `fancy-regex`.
- Tid og UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` samt `uuidv4` og `uuidv7`.
- JSONB: funktioner svarende til `->`, `->>`, `#>`, `#>>`, `@>` og `?`, understøttet af `sonic-rs`.
- Matematik og hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` og flere.
- Vektorer: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokernen er konsistent med TiKV's `VectorFloat32`.
- Kontroller for overflow og division med nul for udvidede heltal (`i8` til `u128`) delegeres til `anydb_int`.

## TiKV-pushdown

- `ExactPushable`: operatorer, hvis semantik er fuldt ækvivalent med TiKV, herunder treværdig logik, `IS NULL`, sammenligninger af heltal og binære værdier med fast længde, `vec_l2_norm` og `vec_dims`.
- `GuardPushable`: kan kun skubbes efter at udførelseslaget har bevist de nødvendige betingelser. Flydende-komma-operatorer kræver, at operandene og resultaterne er endelige; heltalsdivision kræver en divisor, der ikke er nul, samt et kvotient, der ikke giver overflow; vektorafstandsoperatorer kræver, at `f32`-akkumulering ikke giver overflow; cosinusafstand kræver desuden ikke-nul-vektorer; `numeric` kræver en præcision, der ikke overstiger 38 cifre.
- `LocalOnly`: operatorer, der ikke kan holdes konsistente med TiKV, såsom konvertering fra flydende tal til heltal, ubegrænsede eller >38-cifrede `numeric`-værdier, regex `~`/`~*`, ikke-C-collationer, `JSONB` og `INET` samt `Int128`/`Uint128`/`Uuid`-litteraler og uerstatte parametre, som TiPB-kompilatoren ikke kan generere.

## Semantik

- Treværdig logik: `AND` og `OR` kortslutter; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` og `NULLIF` følger PostgreSQL-semantik.
- Overflow returnerer `22003`; division med nul returnerer `22012`.
- Batchfiltrering bevarer kun de rækker, hvis resultat er `TRUE`; en eksisterende selektionsvektor gennemgås bitvist.
