# anydb_expr

Kjernen for reine reknemessige skalaruttrykk i anydb.

Uttrykk blir kompilerte til ei flat skive `ExprIr`, og same IR driv både null-allocerande utrekning av éin rad og kolonnebasert mikrobatchutrekning med `fearless_simd`. Dei innebygde funksjonane dekkjer vanlege skalarfunksjonar i PostgreSQL 19, utvida heiltal og JSONB.

Er ikkje avhengig av parser, katalog eller lagringsmotor, og kan køyrast offline utan databasertilkopling.

## Bruk

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantuttrykk: 2 + 3, blir lagra direkte i den berre-lesande delen.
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

// Konstantfolding skjer under kompilering.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Utrekning av éin rad: Kolonneverdiane blir leverte av utrekningskonteksten.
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

// Kolonnebasert utrekning: Same IR filtrerer mikrobatchar og oppdaterer seleksjonsvektoren.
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

Fullstendig døme finst i `examples/expr.rs`.

## Funksjonalitet

Standard er at ingen dialektfunksjonalitet er aktivert. Berre skalkjerner som er uavhengige av dialekt og PostgreSQL-semantikk blir kompilerte.

- `pg`: PostgreSQL-semantikk og avgjerder om nedstøyt.
- `mariadb`: Aritmetikk i MariaDB, `ENUM`/`SET`, `YEAR`, vektorbasert tekstkonvertering, JSON og modulen `MATCH AGAINST`.
- `oracle`: Oracle-spesifikke funksjonar, mellom anna `NVL`, `DECODE`, `TO_CHAR`, datoar og regulære uttrykk.

Kvar overordna crate aktiverer berre den dialekta han faktisk nyttar til utrekning. Valkey og kontrollflata kompilerer difor ikkje SQL-dialektuttrykk.

## Grensesnitt

- `ExprIr`, `ExprId`, `ExprNode`: Flat uttrykkestre der nodar og parametrar blir lagde i to separate skiver. Støttar `'static const`-konstantar og foldering under kompilering.
- `EvalCtx`, `eval_row`: Utrekning av éin rad. Brukar faste stabelrammer til iterativ utføring; aritmetikk og samanlikningar allokerer ikkje.
- `eval_batch`, `eval_batch_project`: Kolonnebasert mikrobatchutrekning. Filtrering og `int4`-aritmetisk
- `can_cast`, `type_class`: konverteringsmatrise ved kompileringstid, skil mellom implisitt, tildeling og eksplisitt.
- `FuncId`, `FUNC_BY_NAME`: innebygd funksjonsregister med `phf`-perfekt hashing.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: avgjer TiKV-nedstytingssemantikk, memoisert etter felles deluttrykk i `ExprIr`, kompleksitet `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statiske typar for kolonnar og parametrar, `numeric`-presisjon og tekstsorteringsreglar.

## Innebygde funksjonar

- Strengar: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`, delstrengssøk basert på `memchr::memmem`.
- Regulære uttrykk: berre brukardefinerte regulære operatorar og `regexp_*`-funksjonar nyttar `regex` og `fancy-regex`.
- Tid og UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, samt `uuidv4`, `uuidv7`.
- JSONB: funksjonar som svarar til `->`, `->>`, `#>`, `#>>`, `@>`, `?`, basert på `sonic-rs`.
- Matematikk og hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` m.m.
- Vektorar: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokjernen samsvarar med TiKV `VectorFloat32`.
- Overløps- og divisjon-med-null-kontrollar for utvida heiltal frå `i8` til `u128` delegerast til `anydb_int`.

## TiKV-nedstyting

- `ExactPushable`: operatorar med fullt ekvivalent semantikk, som trefalsk logikk, `IS NULL`, samanlikning av heiltal og fastlengdebinærdata, `vec_l2_norm` og `vec_dims`.
- `GuardPushable`: kan berre stytest ned etter at utøvingslaget har bevist vilkåra. Flyttalsoperatorar krev at operanda og resultat er endelege; heiltalsdivisjon krev at divisoren er ulik null og at kvotienten ikkje overflyt; vektoravstand krev at `f32`-summing ikkje overflyt; kosinusavstand krev dessutan at vektoren ikkje er null; `numeric` krev at presisjonen ikkje overstig 38.
- `LocalOnly`: operatorar som ikkje kan haldast konsistente med TiKV, som konvertering frå flyttal til heiltal, ubegrensa eller over 38-sifra `numeric`, regulære uttrykk `~`/`~*`, ikkje-C-sorteringsreglar, `JSONB` og `INET`, samt `Int128`/`Uint128`/`Uuid`-littaral og uutfylte parametrar som TiPB-kompilatoren ikkje kan setje ned.

## Semantikk

- Trefalsk logikk: `AND` og `OR` kortsluttar; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` samsvarar med PostgreSQL.
- Overløp returnerer `22003`, divisjon med null returnerer `22012`.
- Batchfiltrering held berre rekkjer der resultatet er `TRUE`; eksisterande seleksjonsvektorar blir samla bitvis med filteret.
