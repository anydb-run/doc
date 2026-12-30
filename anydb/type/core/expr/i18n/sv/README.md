# anydb_expr

Kärnan för skalära uttryck med ren beräkningslogik i anydb.

Uttryck kompileras till en platt slice av `ExprIr`; samma mellanrepresentation driver både nollallokerande utvärdering av enskilda rader och kolumnbaserad mikropartsvärdering med `fearless_simd`. De inbyggda funktionerna täcker vanliga skalära funktioner i PostgreSQL 19, utökade heltalstyper samt JSONB.

Den är oberoende av parser, katalog eller lagringsmotor och kan köras offline utan databasanslutning.

## Användning

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantuttryck: 2 + 3, lagras direkt i en skrivskyddad sektion.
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

// Konstantfolding utförs vid kompilering.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Utvärdering av enskild rad: kolumnvärden tillhandahålls av utvärderingskontexten.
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

// Kolumnbaserad värdering: samma mellanrepresentation filtrerar mikropartier och uppdaterar selektionsvektorn.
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

Se `examples/expr.rs` för ett komplett exempel.

## Funktioner

Inga dialektfunktioner är aktiverade som standard; endast dialektoberoende skalära kärnor samt PostgreSQL-semantik kompileras.

- `pg`: PostgreSQL-semantik samt pushdownbedömning.
- `mariadb`: MariaDB-aritmetik, `ENUM`/`SET`, `YEAR`, vektorbaserad textkonvertering, JSON samt `MATCH AGAINST`-modulen.
- `oracle`: Oracle-specifika funktioner, inklusive `NVL`, `DECODE`, `TO_CHAR`, datumgrenar samt reguljära uttryck.

Varje upstream-crate aktiverar endast de dialekt som den faktiskt utvärderar; därför kompileras inte SQL-dialektuttryck i Valkey och kontrollplanets byggen.

## Gränssnitt

- `ExprIr`, `ExprId`, `ExprNode`: ett platt uttrycksträd där noder och parametrar lagras i två separata slices, med stöd för `'static const`-konstanter och kompileringstidsfolding.
- `EvalCtx`, `eval_row`: iterativ utvärdering av enskilda rader inom en fast stackram; aritmetik och jämförelser allokerar inget minne.
- `eval_batch`, `eval_batch_project`: kolumnbaserad mikropartsvärdering; filtrering och `int4`-aritmetisk projektion använder SIMD, uppdaterar `SelVec` och genererar resultat som är konsistenta med utvärdering av enskilda rader.
- `can_cast`, `type_class`: en kompileringstidsmatris för omvandlingar som skiljer på implicita, tilldelningsbaserade och explicita omvandlingar.
- `FuncId`, `FUNC_BY_NAME`: register över inbyggda funktioner som använder perfekt hashing med `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: bedömare för TiKVs pushdown-semantik som memoiserar gemensamma deluttryck i `ExprIr` med komplexitet `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statisk typinformation för kolumner och parametrar, `numeric`-precision samt textsorteringsregler.

## Inbyggda funktioner

- Strängar: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; substrängsökning drivs av `memchr::memmem`.
- Reguljära uttryck: endast användardefinierade regex-operatorer och `regexp_*`-funktioner använder `regex` och `fancy-regex`.
- Tid och UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, samt `uuidv4` och `uuidv7`.
- JSONB: funktioner som motsvarar `->`, `->>`, `#>`, `#>>`, `@>` och `?`, drivna av `sonic-rs`.
- Matematik och hashning: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` med mera.
- Vektorer: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokärnan är konsistent med TiKVs `VectorFloat32`.
- Överflödes- och division-med-noll-kontroller för utökade heltalstyper (`i8` till `u128`) delegeras till `anydb_int`.

## TiKV pushdown

- `ExactPushable`: operatorer som är semantiskt helt ekvivalenta med TiKV, inklusive trevägslogik, `IS NULL`, jämförelser av heltal och binärdata med fast längd, `vec_l2_norm` samt `vec_dims`.
- `GuardPushable`: kan endast pushas ned om det i exekveringslagret bevisas att nödvändiga villkor är uppfyllda. Flyttalsoperatorer kräver att operander och resultat är ändliga värden; heltalsdivision kräver att divisor inte är noll och att kvoten inte överflödar; vektordistansoperatorer kräver att ackumulering av `f32` inte överflödar; cosinusavstånd kräver dessutom att vektorerna inte är nollvektorer; `numeric` kräver att precisionen inte överstiger 38 siffror.
- `LocalOnly`: operatorer som inte kan bibehålla semantisk konsistens med TiKV, såsom konvertering från flyttal till heltal, obegränsade eller över 38 siffror långa `numeric`-värden, reguljära uttryck med `~`/`~*`, sorteringregler som inte är C, `JSONB` och `INET`, samt `Int128`/`Uint128`/`Uuid`-litteral och icke-ersatta parametrar som TiPB-kompilatorn inte kan generera.

## Semantik

- Trevägslogik: `AND` och `OR` stöder kortslutningsvärdering; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` och `NULLIF` följer PostgreSQL-semantik.
- Överflöde returnerar `22003`; division med noll returnerar `22012`.
- Batchfiltrering behåller endast de rader vars resultat är `TRUE`; befintliga selektionsvektorer genomgår en bitvis OCH-operation.
