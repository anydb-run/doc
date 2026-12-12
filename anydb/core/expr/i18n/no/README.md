# anydb_expr

Kjernen for rene beregningsuttrykk for skalarverdier i anydb.

Uttrykkene kompileres til en flat `ExprIr`-slice. Samme IR driver både nullallokerende enkeltrekkeevaluering og kolonnebasert mikrobatchevaluering med `fearless_simd`. De innebygde funksjonene dekker vanlige skalare i PostgreSQL 19, utvidede heltallstyper og JSONB.

Uavhengig av parser, katalog og lagringsmotor; kan kjøres frakoblet uten databasetilkobling.

## Bruk

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantuttrykk: 2 + 3, plasseres direkte i en bare-les-seksjon.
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

// Konstantfoldning utføres under kompilering.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Enkeltrekkeevaluering: Kolonneverdiene leveres av evalueringskonteksten.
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

// Kolonnebasert evaluering: Samme IR filtrerer mikrobatcher og oppdaterer seleksjonsvektoren.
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

Se `examples/expr.rs` for et fullstendig eksempel.

## Funksjonalitet

Som standard aktiveres ingen dialektfunksjonalitet. Bare skalkjerner som er uavhengige av dialekt, samt PostgreSQL-semantikk, kompileres.

- `pg`: PostgreSQL-semantikk og avgjørelse av nedskyvning.
- `mariadb`: MariaDB-aritmetikk, `ENUM`/`SET`, `YEAR`, vektorbasert tekstkonvertering, JSON og `MATCH AGAINST`-modulen.
- `oracle`: Oracle-spesifikke funksjoner, blant annet `NVL`, `DECODE`, `TO_CHAR`, dato- og regulære-uttrykksgrener.

Hver overordnet crate aktiverer bare den dialekten den faktisk evaluerer. Valkey- og kontrollflates bygninger kompilerer derfor ikke SQL-dialektuttrykk.

## Grensesnitt

- `ExprIr`, `ExprId`, `ExprNode`: Et flatt uttrykkstre der noder og parametere lagres i to separate slices. Støtter `'static const`-konstanter og foldning under kompilering.
- `EvalCtx`, `eval_row`: Enkeltrekkeevaluering. Bruker en fast stabelramme til iterativ utførelse; aritmetikk og sammenligninger allokerer ikke.
- `eval_batch`, `eval_batch_project`: Kolonnebasert mikrobatchevaluering. Filtrering og `int4`-aritmetisk projeksjon benytter SIMD, og `SelVec` oppdateres. Resultatet samsvarer med enkeltrekkeevaluering.
- `can_cast`, `type_class`: Konverteringsmatrise avgjort under kompilering, med skille mellom implisitt, tildeling og eksplisitt.
- `FuncId`, `FUNC_BY_NAME`: innebygd funksjonsregister i `phf`-perfekt hashing.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: semantisk vurdering for TiKV-nedskytting, memoisert etter felles deluttrykk i `ExprIr`, kompleksitet `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statiske typer for kolonner og parametere, `numeric`-presisjon og tekstsorteringsregler.

## Innebygde funksjoner

- Strenger: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; delstrengssøk basert på `memchr::memmem`.
- Regulære uttrykk: kun brukerregulære operatorer og `regexp_*`-funksjoner bruker `regex` og `fancy-regex`.
- Tid og UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, samt `uuidv4`, `uuidv7`.
- JSONB: funksjoner som samsvarer med `->`, `->>`, `#>`, `#>>`, `@>`, `?`, basert på `sonic-rs`.
- Matematikk og hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` m.fl.
- Vektorer: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokjernen samsvarer med TiKV `VectorFloat32`.
- Overløps- og divisjon-med-null-sjekker for utvidede helletalls typer fra `i8` til `u128` delegeres til `anydb_int`.

## TiKV-nedskytting

- `ExactPushable`: operatorer med fullt ekvivalent semantikk: treverdenslogikk, `IS NULL`, sammenligning av heltall og fastlengde binære verdier, `vec_l2_norm`, `vec_dims` osv.
- `GuardPushable`: kan først skytes ned etter at betingelsene er bevist på eksekveringslaget. Flyttallsoperatorer krever at operander og resultat er endelige; heltallsdivisjon krever at divisoren er forskjellig fra null og at kvotienten ikke overløper; vektoravstander krever at `f32`-akkumulering ikke overløper; cosinusavstand krever dessuten at vektoren er forskjellig fra null; `numeric` krever at presisjonen ikke overstiger 38.
- `LocalOnly`: operatorer som ikke kan opprettholde konsistens med TiKV, for eksempel konvertering fra flyttall til heltall, ubegrenset eller over 38 sifres `numeric`, regulære uttrykk `~`/`~*`, sorteringsregler som ikke er C, `JSONB` og `INET`, samt `Int128`/`Uint128`/`Uuid`-litteraler og uplasserte parametere som TiPB-kompilatoren ikke kan implementere.

## Semantikk

- Treverdenslogikk: `AND`, `OR` kortslutter; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` er konsistente med PostgreSQL.
- Overløp returnerer `22003`, divisjon med null returnerer `22012`.
- Batchfiltrering beholder kun rader med resultatet `TRUE`; eksisterende seleksjonsvektorer kombineres bitvis med AND.
