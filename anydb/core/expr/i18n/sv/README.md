# anydb_expr

Kärnan för rena beräkningsmässiga skaläruttryck i anydb.

Uttryck kompileras till en platt slice `ExprIr`. Samma IR driver både nollallokerande utvärdering av enstaka rader och kolumnbaserad mikropartitionsutvärdering via `fearless_simd`. Inbyggda funktioner täcker vanliga skalärfunktioner i PostgreSQL 19, utökade heltalstyper samt JSONB.

Inga beroenden av parser, katalog eller lagringsmotor. Kan köras offline utan databasanslutning.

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

// Konstantfällning sker under kompilering.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Utvärdering av enstaka rader: kolumnvärden tillhandahålls av utvärderingskontexten.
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

// Kolumnbaserad utvärdering: samma IR filtrerar mikropartitioner och uppdaterar selektionsvektorn.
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

Som standard aktiveras inga dialektfunktioner. Endast dialektoberoende skalärkärnor och PostgreSQL-semantik kompileras.

- `pg`: PostgreSQL-semantik och bedömning av nedtryckning.
- `mariadb`: MariaDB-aritmetik, `ENUM`/`SET`, `YEAR`, vektorbaserad textkonvertering samt JSON- och `MATCH AGAINST`-moduler.
- `oracle`: Oracle-specifika funktioner, inklusive `NVL`, `DECODE`, `TO_CHAR`, datum samt regularuttrycksgrenar.

Varje överordnat crate aktiverar endast de dialekter det faktiskt utvärderar. Valkey och kontrollplanet kompilerar därför inte SQL-dialektuttryck.

## Gränssnitt

- `ExprIr`, `ExprId`, `ExprNode`: ett platt uttrycksträd där noder och parametrar lagras i separata slices. Stöder `'static const`-konstanter och fällning under kompilering.
- `EvalCtx`, `eval_row`: utvärdering av enstaka rader med iterativ exekvering via en fast stackram. Aritmetik och jämförelser allokerar inget minne.
- `eval_batch`, `eval_batch_project`: kolumnbaserad mikropartitionsutvärdering. Filtrering och `int4`-aritmetikprojektioner använder SIMD och uppdaterar `SelVec`. Resultatet är identiskt med utvärdering av enstaka rader.
- `can_cast`, `type_class`: en konverteringsmatris under kompilering som skiljer på implicita, tilldelnings- och explicita konverteringar.
- `FuncId`, `FUNC_BY_NAME`: ett register över inbyggda funktioner med perfekt hashning via `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: bedömning av TiKV-semantik för nedtryckning. Memoiserar gemensamma deluttryck i `ExprIr` med komplexiteten `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statisk typinformation för kolumner och parametrar, precision för `numeric` samt sorteringsregler för text.

## Inbyggda funktioner

- Strängar: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`. Substrängsökning baseras på `memchr::memmem`.
- Regularuttryck: endast användardefinierade regularuttrycksoperatorer och `regexp_*`-funktioner använder `regex` och `fancy-regex`.
- Tid och UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` samt `uuidv4` och `uuidv7`.
- JSONB: funktioner som motsvarar `->`, `->>`, `#>`, `#>>`, `@>` och `?`, baserade på `sonic-rs`.
- Matematik och hashning: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` med mera.
- Vektorer: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`. Mikrokärnan är kompatibel med TiKVs `VectorFloat32`.
- Kontroll av overflow och division med noll för utökade heltal från `i8` till `u128` delegeras till `anydb_int`.

## Nedtryckning till TiKV

- `ExactPushable`: operatorer med semantik som är helt ekvivalent med TiKV, inklusive trevägslogik, `IS NULL`, jämförelser av heltal och fixlängdsbinära värden samt `vec_l2_norm` och `vec_dims`.
- `GuardPushable`: kan endast tryckas ner om villkoren bevisas av exekveringslagret. Flyttalsoperatorer kräver att operanderna och resultatet är ändliga. Heltalsdivision kräver att divisor inte är noll och att kvoten inte överflödar. Vektordistanser kräver att ackumulering av `f32` inte överflödar. Cosinusavstånd kräver dessutom att vektorerna inte är noll. `numeric` kräver att precisionen inte överstiger 38.
- `LocalOnly`: operatorer som inte kan hållas konsekventa med TiKV, såsom konvertering från flyttal till heltal, obegränsade eller över 38-bitars `numeric`-värden, regularuttrycksoperatorerna `~`/`~*`, sorteringsregler som inte är C samt `JSONB` och `INET`. Även TiPB-kompilatorn kan inte implementera `Int128`/`Uint128`/`Uuid`-litteraler och icke-ersatta parametrar.

## Semantik

- Trevägslogik: `AND` och `OR` kortsluter. `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` är identiska med PostgreSQL.
- Overflow returnerar `22003` och division med noll returnerar `22012`.
- Batchfiltrering behåller endast rader med resultatet `TRUE`. Befintliga selektionsvektorer snittas bitvis.
