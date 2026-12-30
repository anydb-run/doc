# anydb_expr

Kjernen for skalaruttrykk med ren beregning i anydb.

Uttrykket kompileres til en flat `ExprIr`-slice; samme mellomrepresentasjon driver både nullallokerende enkeltlinjeevaluering og kolonnebasert mikropakkeevaluering basert på `fearless_simd`. Innebygde funksjoner dekker vanlige PostgreSQL 19-skalarer, utvidede heltall og JSONB.

Det er ikke avhengig av parser, katalog eller lagringsmotor, og kan kjøres offline uten databasetilkobling.

## Bruk

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantuttrykk: 2 + 3, ligger direkte i en bare-les-seksjon.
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

// Konstantfolding utføres ved kompilering.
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

// Kolonneevaluering: Samme mellomrepresentasjon filtrerer mikropakkene og oppdaterer seleksjonsvektoren.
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

## Funksjoner

Ingen dialektfunksjoner er aktivert som standard; bare dialektuavhengige skalarkjerner og PostgreSQL-semantikk kompileres.

- `pg`: PostgreSQL-semantikk og vurdert nedskyvning.
- `mariadb`: MariaDB-regning, `ENUM`/`SET`, `YEAR`, vektortekstkonvertering, JSON og `MATCH AGAINST`-modulen.
- `oracle`: Oracle-spesifikke funksjoner, inkludert `NVL`, `DECODE`, `TO_CHAR`, datoer og regulære uttrykk.

Hvert oppstrøms-crate aktiverer bare den dialekten den faktisk evaluerer; derfor kompilerer Verden og kontrollplanet ikke SQL-dialektuttrykk.

## Grensesnitt

- `ExprIr`, `ExprId`, `ExprNode`: Et flatt uttrykkstre der noder og parametere lagres i to separate slices, med støtte for `'static const`-konstanter og kompileringsfoldning.
- `EvalCtx`, `eval_row`: Enkeltlinjeevaluering som itereres over et fast stakkramme; regning og sammenligninger allokerer ikke minne.
- `eval_batch`, `eval_batch_project`: Kolonnebasert mikropakkeevaluering; filtrering og `int4`-regningsprosjektering bruker SIMD, oppdaterer `SelVec` og produserer resultater konsistente med enkeltlinjeevaluering.
- `can_cast`, `type_class`: En konverteringsmatrise ved kompilering, som skelner mellom implisitte konverteringer, tildelingskonverteringer og eksplisitte konverteringer.
- `FuncId`, `FUNC_BY_NAME`: Et register over innebygde funksjoner med perfekt hashing via `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Vurderere for nedskyvningsemantikk i TiKV, med memoisering av felles deluttrykk i `ExprIr` og kompleksitet `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Statiske typer for kolonner og parametere, presisjon for `numeric` og sorteringsregler for tekst.

## Innebygde funksjoner

- Strenger: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; delstreksøk støttes av `memchr::memmem`.
- Regulære uttrykk: Bare brukerdefinerte regex-operatorer og `regexp_*`-funksjoner bruker `regex` og `fancy-regex`.
- Tid og UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, samt `uuidv4` og `uuidv7`.
- JSONB: Funksjoner som tilsvarer `->`, `->>`, `#>`, `#>>`, `@>` og `?`, støttet av `sonic-rs`.
- Matematikk og hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` m.fl.
- Vektorer: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokjernen er kompatibel med TiKVs `VectorFloat32`.
- Overflyt- og divisjon-med-null-tjekking for utvidede heltall (`i8` til `u128`) delegeres til `anydb_int`.

## TiKV-pushdown

- `ExactPushable`: Operatorer som er semantisk helt ekvivalente med TiKV, inkludert treverdig logikk, `IS NULL`, heltalls- og fastlengdet binærsammenligning, `vec_l2_norm` og `vec_dims`.
- `GuardPushable`: Kan kun skyves ned etter at utførelseslaget har bevist at de nødvendige betingelsene er oppfylt. Flyttallsoperatorer krever at både operander og resultat er endelige verdier; heltallsdivisjon krever at divisoren er ulik null og at kvotienten ikke overflyter; vektoravstandsoperatorer krever at `f32`-akkumulering ikke overflyter; cosinusavstand krever dessuten at vektoren ikke er null; `numeric` krever at presisjonen ikke overstiger 38 siffer.
- `LocalOnly`: Operatorer som ikke kan opprettholde semantisk samsvar med TiKV, som flyttall til heltall-konvertering, ubegrensede eller `numeric`-verdier på over 38 siffer, regulære uttrykk `~`/`~*`, sorteringsregler som ikke er C, `JSONB` og `INET`, samt `Int128`/`Uint128`/`Uuid`-litteraler og uplasserte parametere som TiPB-kompilatoren ikke kan generere.

## Semantikk

- Treverdig logikk: `AND` og `OR` støtter kortslutning; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` og `NULLIF` følger PostgreSQL-semantikk.
- Overflyt returnerer `22003`; divisjon med null returnerer `22012`.
- Batchfiltrering beholder kun rader der resultatet er `TRUE`; den eksisterende seleksjonsvektoren utfører en bitvis AND-operasjon.
