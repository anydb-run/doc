# anydb_expr

anydb's rene beregningskern til skalære udtryk.

Udtryk kompileres til en flad `ExprIr`-slice, og den samme IR driver både nulallokering af enkelte rækker og mikropartiel kolonneevaluering baseret på `fearless_simd`. De indbyggede funktioner dækker PostgreSQL 19's almindelige skalærfunktioner samt udvidede heltalstyper og JSONB.

Ingen afhængighed af parser, katalog eller lagringsmotor; kan køre offline uden en databaseforbindelse.

## Brug

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantudtryk: 2 + 3, ligger direkte i en read-only-sektion.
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

// Konstantfoldning foregår under kompilering.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Evaluering af en enkelt række: kolonneværdier leveres af evalueringskonteksten.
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

// Kolonneevaluering: den samme IR filtrerer mikropartier og opdaterer selektionsvektoren.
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

Per default aktiveres ingen dialektfunktioner; der kompileres kun dialektuafhængig skalærkern og PostgreSQL-semantik.

- `pg`: PostgreSQL-semantik og nedstødningsbestemmelse.
- `mariadb`: MariaDB-aritmetik, `ENUM`/`SET`, `YEAR`, vektorbaseret tekstkonvertering, JSON og `MATCH AGAINST`-moduler.
- `oracle`: Oracle-specifikke funktioner, herunder `NVL`, `DECODE`, `TO_CHAR`, datohåndtering og regulære udtryk.

Hver overordnet crate aktiverer kun den dialekt, den faktisk evaluerer. Valkey- og kontrolfladebyggerier kompilerer derfor ikke SQL-dialektudtryk.

## Grænseflader

- `ExprIr`, `ExprId`, `ExprNode`: Fladt udtrykstræ, hvor noder og parametre lagres i to separate slices. Støtter `'static const`-konstanter og foldning under kompilering.
- `EvalCtx`, `eval_row`: Evaluering af en enkelt række; iterativ udførelse med faste stakrammer, ingen allokering til aritmetik eller sammenligninger.
- `eval_batch`, `eval_batch_project`: Mikropartiel kolonneevaluering; filtrering og `int4`-aritmetiske projektioner kører via SIMD, `SelVec` opdateres, og resultatet er identisk med evaluering af enkelte rækker.
- `can_cast`, `type_class`: Kompilertidens konverteringsmatrix, der skelner mellem implicit, tildeling og eksplicit konvertering.
- `FuncId`, `FUNC_BY_NAME`: Registreringsregister for indbyggede funktioner med perfekt hashing via `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV-nedstødningssemantik; fælles deludtryk i `ExprIr` memoiseres, kompleksitet `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Statisk type, `numeric`-præcision og tekstsortering for kolonner og parametre.

## Indbyggede funktioner

- Strenge: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; understrøgesøgning baseret på `memchr::memmem`.
- Regulære udtryk: Kun brugerregulære operatorer og `regexp_*`-funktioner bruger `regex` og `fancy-regex`.
- Tid og UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` samt `uuidv4` og `uuidv7`.
- JSONB: Funktionerne svarende til `->`, `->>`, `#>`, `#>>`, `@>` og `?`, baseret på `sonic-rs`.
- Matematik og hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` m.fl.
- Vektorer: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokerner er konsistente med TiKV's `VectorFloat32`.
- Overløbs- og division-med-nul-kontrol for udvidede heltal fra `i8` til `u128` overlades til `anydb_int`.

## TiKV-nedstødning

- `ExactPushable`: Operatorer med fuldt ækvivalent semantik, herunder treværdig logik, `IS NULL`, sammenligninger af heltal og fastlængdebinærdata, `vec_l2_norm` og `vec_dims`.
- `GuardPushable`: Kan kun nedstødes, når kørselslaget har bekræftet betingelserne. Flydende operatorer kræver, at operand og resultat er endelige; heltalsdivision kræver, at divisor er forskellig fra nul og at kvotienten ikke overløber; vektorafstande kræver, at `f32`-akkumulering ikke overløber; cosinusafstand kræver desuden en ikke-nul-vektor; `numeric` kræver, at præcisionen ikke overstiger 38.
- `LocalOnly`: Operatorer, der ikke kan holdes konsistente med TiKV, herunder konvertering af flydende tal til heltal, ubegrænset eller over 38 cifres `numeric`, regulære udtryk med `~`/`~*`, ikke-C-sortering, `JSONB` og `INET`. Desuden `Int128`/`Uint128`/`Uuid`-litteraler og erstatte parametre, som TiPB-kompilatoren ikke kan implementere.

## Semantik

- Treværdig logik: `AND` og `OR` kortslutter; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` og `NULLIF` er konsistente med PostgreSQL.
- Overløb returnerer `22003`, division med nul returnerer `22012`.
- Batchfiltrering bevarer kun rækker med resultat `TRUE`; en eksisterende selektionsvektor kombineres bitvis med AND.
