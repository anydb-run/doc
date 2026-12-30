# anydb_expr

Den skalære uttrykkskjernen i anydb for rein berekning.

Uttrykket blir kompilert til eit flatt snitt av `ExprIr`; same mellomrepresentasjon driv både nullallokerande utrekning på radnivå og kolonnebasert mikrobatchutrekning med `fearless_simd`. Dei innebygde funksjonane omfattar vanlege PostgreSQL 19-skalarar, utvida heiltal og JSONB.

Det er ikkje avhengig av ein parser, katalog eller lagringsmotor, og kan køyre utan databasetilkopling.

## Bruk

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantuttrykk: 2 + 3, lagra direkte i berre-lesse segment.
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

// Konstantfoldinga skjer ved kompilering.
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

// Kolonnebasert utrekning: Same mellomrepresentasjon filtrerer mikrobatchar og oppdaterer seleksjonsvektorar.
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

Som standard er ingen dialektfunksjonar aktiverte; berre dialekt-uavhengige skalar-kjernar og PostgreSQL-semantikk blir kompilerte.

- `pg`: PostgreSQL-semantikk og nedtrykksvurdering.
- `mariadb`: MariaDB-rekning, `ENUM`/`SET`, `YEAR`, vektorbasert tekstkonvertering, JSON og `MATCH AGAINST`-modulen.
- `oracle`: Oracle-spesifikke funksjonar, mellom anna `NVL`, `DECODE`, `TO_CHAR`, datoar og regulære uttrykk.

Kvar oppstrøms crate aktiverer berre den dialekten han faktisk nyttar til utrekning; difor kompilerer ikkje Valkey- og kontrollplanebygginga SQL-dialektuttrykk.

## Grensesnitt

- `ExprIr`, `ExprId`, `ExprNode`: Eit flatt uttrykks-tre der nodar og parametrar er lagra i to separate snitt, med støtte for `'static const`-konstantar og konstantfolding ved kompilering.
- `EvalCtx`, `eval_row`: Iterativ utrekning på radnivå med faste stabelrammar; rekning og samanlikning allokerer ikkje minne.
- `eval_batch`, `eval_batch_project`: Kolonnebasert mikrobatchutrekning; filtrering og `int4`-rekning nyttar SIMD, oppdaterer `SelVec` og produserer resultat som er konsistente med utrekning på radnivå.
- `can_cast`, `type_class`: Ei omformingsmatrise ved kompilering som skil mellom implisitt omforming, omforming ved tildeling og eksplisitt omforming.
- `FuncId`, `FUNC_BY_NAME`: Register over innebygde funksjonar med perfekt hashing via `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Vurderer TiKV-nedtrykkingsemantikk og memoiserer felles deluttrykk i `ExprIr`, med kompleksitet `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Statische typar for kolonnar og parametrar, `numeric`-presisjon og tekstsorteringsreglar.

## Innebygde funksjonar

- Streng: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; delstreksøk blir støtta av `memchr::memmem`.
- Regulære uttrykk: Berre brukardefinerte regex-operatorar og `regexp_*`-funksjonar nyttar `regex` og `fancy-regex`.
- Tid og UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, samt `uuidv4` og `uuidv7`.
- JSONB: Funksjonar som svarar til `->`, `->>`, `#>`, `#>>`, `@>` og `?`, støtta av `sonic-rs`.
- Matematikk og hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` m.m.
- Vektorar: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokjernen er kompatibel med `VectorFloat32` i TiKV.
- Kontrollar for overflyt og divisjon med null for utvida heiltal (`i8` til `u128`) blir delegerte til `anydb_int`.

## TiKV-pushdown

- `ExactPushable`: Operatorar som er semantisk heilt ekvivalente med TiKV, mellom anna treverdig logikk, `IS NULL`, heiltals- og fastlengdebinær samanlikning, `vec_l2_norm` og `vec_dims`.
- `GuardPushable`: Kan berre trykkjast ned etter at utferdingslaget har bevist at dei krevde vilkåra er oppfylte. Flyttalsoperatorar krev at både operandar og resultat er endelege tal; heiltalsdivisjon krev at divisoren ikkje er null og at kvotienten ikkje overflyt; vektoravstandsoperatorar krev at `f32`-akkumulering ikkje overflyt; kosinusavstand krev dessutan at vektoren ikkje er null; `numeric` krev at presisjonen ikkje overstig 38 siffer.
- `LocalOnly`: Operatorar som ikkje kan halde semantikken samsvarende med TiKV, mellom anna konvertering frå flyttal til heiltal, `numeric`-verdiar utan øvre grense eller med meir enn 38 siffer, regulære uttrykk med `~`/`~*`, sorteringsreglar som ikkje er C, `JSONB` og `INET`, samt `Int128`/`Uint128`/`Uuid`-litteral og uplasserte parametrar som TiPB-kompilatoren ikkje kan generere.

## Semantikk

- Treverdig logikk: `AND` og `OR` støttar kortslutningsutrekning; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` og `NULLIF` følgjer PostgreSQL-semantikk.
- Overflyt gir `22003`; divisjon med null gir `22012`.
- Batchfiltrering tek berre vare på rekker der resultatet er `TRUE`; den eksisterande seleksjonsvektoren blir operert med bitvis OG.
