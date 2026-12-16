# anydb_expr

Kjernen for skalaruttrykk med ren beregning i anydb.

Uttrykkene kompileres til en flat brikke av `ExprIr`; samme IR driver både nullallokerende enkeltrekke-evaluering og mikrobatch-evaluering av kolonner basert på `fearless_simd`. De innebygde funksjonene dekker vanlige skalarer i PostgreSQL 19, utvidede heltall og JSONB.

Den har ingen avhengighet av en parser, katalog eller lagringsmotor, og kan kjøres frakoblet uten databasetilkobling.

## Bruk

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstant uttrykk: 2 + 3, ligger direkte i det lesebeskyttede segmentet.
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

// Konstant folding utføres ved kompileringstidspunktet.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Enkelradsevaluering: kolonneverdier leveres av evalueringskonteksten.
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

// Kolonnav evaluering: samme IR filtrerer en mikrobatch og oppdaterer utvelgingsvektoren.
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

Se `examples/expr.rs` for et komplett eksempel.

## Funksjoner

Standardvis er ingen dialektfunksjoner aktivert; bare den dialektuavhengige skalarkjernen og PostgreSQL-semantikkene er kompilert.

- `pg`: PostgreSQL-semantikk og bestemmelse av pushdown.
- `mariadb`: MariaDB-arkitektur, `ENUM`/`SET`, `YEAR`, vektor tekstkonvertering, JSON og `MATCH AGAINST`-modulen.
- `oracle`: Oracle-spesifikke funksjoner, inkludert `NVL`, `DECODE`, `TO_CHAR`, dato- og regulære uttrykksgrener.

Hver upstream-krate aktiverer bare dialektene den faktisk evaluerer; Valkey- og kontrollplanabyggene kompilerer derfor ikke SQL-dialektttrykk.

## Grensesnitt

- `ExprIr`, `ExprId`, `ExprNode`: et flatt uttrykks-tre der noder og argumenter lagres i to separate slicer, med støtte for `'static const`-konstanter og kompilertidsfoldning.
- `EvalCtx`, `eval_row`: evaluering av én rad som utføres iterativt på en fast stabelramme; aritmetikk og sammenligninger foretar ingen allokeringer.
- `eval_batch`, `eval_batch_project`: evaluering av kolonner i mikrobatter; filtrering og `int4`-aritmetiske projeksjoner bruker SIMD, oppdaterer `SelVec` og gir resultater som er konsistente med evaluering av én rad.
- `can_cast`, `type_class`: en kompilertidsmatrise for casting som skiller mellom implisitte, tildelingsbaserte og eksplisitte casts.
- `FuncId`, `FUNC_BY_NAME`: et innebygd funksjonsregister som bruker `phf`-perfekt hashing.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: bestemmelse av TiKV-pushdown-semantikk, memoisert over vanlige deluttrykk i `ExprIr` med kompleksitet `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statisk type, `numeric`-presisjon og tekstcollasjon for kolonner og parametere.

## Innebygde funksjoner

- Strenger: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; søk etter delstrenger støttes av `memchr::memmem`.
- Regulære uttrykk: bare brukerdefinerte regex-operatorer og `regexp_*`-funksjoner bruker `regex` og `fancy-regex`.
- Tid og UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, samt `uuidv4` og `uuidv7`.
- JSONB: funksjoner som svarer til `->`, `->>`, `#>`, `#>>`, `@>` og `?`, støttet av `sonic-rs`.
- Matematikk og hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` og mer.
- Vektorer: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokjernen er konsistent med TiKVs `VectorFloat32`.
- Kontroller for overflow og divisjon med null for utvidede heltall (`i8` til `u128`) overlates til `anydb_int`.

## TiKV-pushdown

- `ExactPushable`: operatorer hvis semantikk er fullt ut identisk med TiKV, inkludert treverdig logikk, `IS NULL`, sammenligninger av heltall og binære verdier med fast lengde, `vec_l2_norm` og `vec_dims`.
- `GuardPushable`: Kan bare skyves etter at eksekveringslaget har bevist at de nødvendige betingelsene er oppfylt. Flyttallsoperatorer krever at operander og resultater er endelige; heltallsdivisjon krever en ikke-null divisor og en kvotient som ikke overflyter; vektoravstandsoperatorer krever at `f32`-akkumulering ikke overflyter; cosinusavstand krever dessuten ikke-null vektorer; `numeric` krever at presisjonen ikke overstiger 38 sifre.
- `LocalOnly`: Operatorer som ikke kan holdes konsistente med TiKV, for eksempel konvertering fra flyttall til heltall, ubegrensede eller `numeric`-verdier med >38 sifre, regulære uttrykk `~`/`~*`, collasjoner som ikke er C, `JSONB` og `INET`, samt `Int128`/`Uint128`/`Uuid`-litteraler og ureemplaserte parametere som TiPB-kompilatoren ikke kan generere.

## Semantikk

- Ternær logikk: `AND` og `OR` kortslutter; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` og `NULLIF` følger PostgreSQL-semantikk.
- Overflyt returnerer `22003`; divisjon med null returnerer `22012`.
- Batchfiltrering beholder bare rader der resultatet er `TRUE`; en eksisterende seleksjonsvektor snittes bitvis.
