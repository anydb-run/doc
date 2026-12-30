# anydb_expr

Den rene beregningskern for skalærbudtryk i anydb.

Udtrykket kompileres til et fladt slice af `ExprIr`; den samme mellemrepræsentation driver både nul-allokerende evaluering af enkelte rækker og kolonnebaseret mikrobatchevaluering baseret på `fearless_simd`. De indbyggede funktioner omfatter almindelige skalare funktioner i PostgreSQL 19, udvidede heltal samt JSONB.

Det er ikke afhængigt af en parser, katalog eller lagringsmotor og kan køre offline uden databaseforbindelse.

## Brug

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantudtryk: 2 + 3, som bor direkte i et read-only-område.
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

// Konstantfoldning udføres under kompileringen.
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

// Kolonnebaseret evaluering: Den samme mellemrepræsentation filtrerer mikrobatches og opdaterer selektionsvektoren.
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

Som standard aktiveres ingen dialektfunktioner; der kompileres kun skalare kerner, der er uafhængige af dialekten, samt PostgreSQL-semantik.

- `pg`: PostgreSQL-semantik samt afgørelse af pushdown.
- `mariadb`: MariaDB-aritmetik, `ENUM`/`SET`, `YEAR`, vektorbaseret tekstkonvertering, JSON samt `MATCH AGAINST`-modulet.
- `oracle`: Oracle-specifikke funktioner, herunder `NVL`, `DECODE`, `TO_CHAR`, datoer samt regulære udtryk.

Hvert upstream-crate aktiverer kun den dialekt, det faktisk evaluerer; derfor kompilerer Valkey- og kontrolplanbyggeriet ikke SQL-dialektudtryk.

## Grænseflader

- `ExprIr`, `ExprId`, `ExprNode`: Et fladt udtrykstræ, hvor noder og parametre lagres i to separate slices, med støtte for `'static const`-konstanter og foldning under kompileringen.
- `EvalCtx`, `eval_row`: Evaluering af enkelte rækker, iterativt udført inden for en fast stakramme; aritmetiske operationer og sammenligninger allokerer ikke hukommelse.
- `eval_batch`, `eval_batch_project`: Kolonnebaseret mikrobatchevaluering; filtrering og `int4`-aritmetiske projektioner anvender SIMD, opdaterer `SelVec` og producerer resultater, der er konsistente med evaluering af enkelte rækker.
- `can_cast`, `type_class`: En konverteringsmatrix ved kompileringstid, der skelner mellem implicitte konverteringer, tildelingskonverteringer og eksplicitte konverteringer.
- `FuncId`, `FUNC_BY_NAME`: Et register over indbyggede funktioner, der anvender perfekt hashing med `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Afgørere for TiKV-pushdown-semantik, der memoiserer fælles deludtryk i `ExprIr` med en kompleksitet på `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Statiske typer for kolonner og parametre, `numeric`-præcision samt sorteringsregler for tekst.

## Indbyggede funktioner

- Strengfunktioner: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; substringsøgning understøttes af `memchr::memmem`.
- Regulære udtryk: Kun brugerdefinerede regex-operatorer samt `regexp_*`-funktioner anvender `regex` og `fancy-regex`.
- Tid og UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` samt `uuidv4` og `uuidv7`.
- JSONB: Funktioner, der svarer til `->`, `->>`, `#>`, `#>>`, `@>` og `?`, understøttet af `sonic-rs`.
- Matematik og hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` m.fl.
- Vektorer: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokernen er kompatibel med TiKV's `VectorFloat32`.
- Kontrol af overflow og division med nul for udvidede heltal (`i8` til `u128`) delegeres til `anydb_int`.

## TiKV-pushdown

- `ExactPushable`: Operatorer, der er semantisk fuldt ækvivalente med TiKV, herunder treværdig logik, `IS NULL`, sammenligninger af heltal og binære værdier med fast længde, `vec_l2_norm` samt `vec_dims`.
- `GuardPushable`: Kan kun pushdownes, efter at det i udførelseslaget er bevist, at de nødvendige betingelser er opfyldt. Flydende operatorer kræver, at både operandene og resultatet er endelige værdier; heltalsdivision kræver, at divisor ikke er nul og at kvotienten ikke overflow; vektorafstandsoperatorer kræver, at akkumulering af `f32` ikke overflow; cosinusafstand kræver desuden, at vektoren ikke er nul; `numeric` kræver, at præcisionen ikke overstiger 38 cifre.
- `LocalOnly`: Operatorer, der ikke kan bevare semantikken i overensstemmelse med TiKV, såsom konvertering fra flydende tal til heltal, ubegrænsede eller over 38-cifrede `numeric`-værdier, regulære udtryk `~`/`~*`, sorteringsregler, der ikke er C, `JSONB` og `INET` samt `Int128`/`Uint128`/`Uuid`-litteraler og ikke-erstattede parametre, som TiPB-kompilatoren ikke kan generere.

## Semantik

- Treværdig logik: `AND` og `OR` understøtter kortslutning; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` og `NULLIF` følger PostgreSQL-semantik.
- Overflow returnerer `22003`; division med nul returnerer `22012`.
- Batchfiltrering bevarer kun de rækker, hvis resultat er `TRUE`; den eksisterende selektionsvektor gennemgår en bitvis AND-operation.
