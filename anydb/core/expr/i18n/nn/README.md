# anydb_expr

Den skalære uttrykkskjernen i anydb for rein berekning.

Uttrykk blir kompilerte til ei flat sektor av `ExprIr`; same IR-en driv både nullallokerande enkelradsevaluering og kolonnebasert mikrobatchevaluering byggt på `fearless_simd`. Innebygde funksjonar dekkjer vanlege skalærfunksjonar i PostgreSQL 19, utvida heiltal og JSONB.

Den har ingen avhengnader av ein parser, katalog eller lagringsmotor, og kan køyre offline utan databasetilkopling.

## Bruk

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantuttrykk: 2 + 3, ligg direkte i det berrelesande segmentet.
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

// Konstantfoldinga er fullført ved kompilering.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Enkelradsevaluering: kolonneverdiane blir leverte av evalueringskonteksten.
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

// Kolonnebasert evaluering: same IR-en filtrerer ein mikrobatch og oppdaterer seleksjonsvektoren.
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

Sjå `examples/expr.rs` for eit fullstendig døme.

## Funksjonar

Som standard er ingen dialektfunksjonar aktiverte; berre den dialektuavhengige skalakjernen og PostgreSQL-semantikken blir kompilert.

- `pg`: PostgreSQL-semantikk og avgjerd om nedtrykking.
- `mariadb`: MariaDB-aritmetikk, `ENUM`/`SET`, `YEAR`, vektor-tekstkonvertering, JSON og `MATCH AGAINST`-modulen.
- `oracle`: Oracle-spesifikke funksjonar, mellom anna `NVL`, `DECODE`, `TO_CHAR`, datogreiner og regulæruttrykksgreiner.

Kvar oppstrømskrate aktiverer berre dei dialektane han faktisk evaluerer; Valkey- og styringsplanbyggingar kompilerer difor ikkje SQL-dialektuttrykk.

## Grensesnitt

- `ExprIr`, `ExprId`, `ExprNode`: eit flatt uttrykks-tre der nodar og argument er lagra i to separate snitt, med støtte for `'static const`-konstantar og folding ved kompileringstid.
- `EvalCtx`, `eval_row`: éinradsevaluering som blir utført iterativt på ein fast stabelramme; aritmetikk og samanlikningar utfører ingen allokeringar.
- `eval_batch`, `eval_batch_project`: kolonnebasert mikro-batch-evaluering; filtrering og `int4`-aritmetikkprojeksjonar nyttar SIMD, oppdaterer `SelVec` og produserer resultat som er konsistente med éinradsevaluering.
- `can_cast`, `type_class`: ei kompileringstids-kastematrise som skil mellom implisitte, tildelings- og eksplisitte kast.
- `FuncId`, `FUNC_BY_NAME`: eit innebygd funksjonsregister som nyttar `phf`-perfekt hashing.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: fastsetjing av TiKV-pushdownsemantikk, memoisert over felles deluttrykk i `ExprIr` med kompleksitet `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statisk type, `numeric`-presisjon og tekstkollasjon for kolonnar og parametrar.

## Innebygde funksjonar

- Strengar: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; delstrengssøk er basert på `memchr::memmem`.
- Regulære uttrykk: berre brukardefinerte regex-operatorar og `regexp_*`-funksjonar nyttar `regex` og `fancy-regex`.
- Tid og UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, samt `uuidv4` og `uuidv7`.
- JSONB: funksjonar som svarar til `->`, `->>`, `#>`, `#>>`, `@>` og `?`, baserte på `sonic-rs`.
- Matematikk og hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` og meir.
- Vektorar: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokernelen samsvarar med TiKV sin `VectorFloat32`.
- Kontrollar for overflyt og divisjon med null for utvidade heiltal (`i8` til `u128`) blir delegerte til `anydb_int`.

## TiKV-pushdown

- `ExactPushable`: operatorar sem semantikk er fullt ut ekvivalent med TiKV, inkludert trefaldig logikk, `IS NULL`, heiltals- og fastlengdebinære samanlikningar, `vec_l2_norm` og `vec_dims`.
- `GuardPushable`: kan berre pushast etter at køyrelaget har stadfesta dei kravde vilkåra. Flyttalsoperatorar krev at operanda og resultat er endelege; heiltalsdivisjon krev ein divisar som ikkje er null og ein kvotient som ikkje overflyt; vektoravstandssoperatorar krev at `f32`-akkumuleringa ikkje overflyt; cosinusavstand krev dessutan vektorar som ikkje er null; `numeric` krev presisjon som ikkje overstig 38 siffer.
- `LocalOnly`: operatorar som ikkje kan haldast konsistente med TiKV, til dømes konvertering frå flyttal til heiltal, ubegrensa eller `numeric`-verdiar med >38 siffer, regulære uttrykk `~`/`~*`, ikkje-C-samanlikning, `JSONB` og `INET`, i tillegg til `Int128`/`Uint128`/`Uuid`-litteral og uplasserte parametrar som TiPB-kompilatoren ikkje kan generere.

## Semantikk

- Treverdig logikk: `AND` og `OR` kortsluttar; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` og `NULLIF` følgjer PostgreSQL-semantikken.
- Overflyt gir `22003`; divisjon med null gir `22012`.
- Partifiltrering held berre att rekkjer der resultatet er `TRUE`; ein eksisterande seleksjonsvektor blir snittbitvis.
