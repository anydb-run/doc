# anydb_expr

Kärnan för skalära uttryck med ren beräkningslogik i anydb.

Uttryck kompileras till en platt slice av `ExprIr`; samma IR styr både nollallokering vid utvärdering av enskilda rader och kolumnbaserad microbatch-utvärdering baserad på `fearless_simd`. Inbyggda funktioner täcker vanliga skalära PostgreSQL 19-funktioner, utökade heltal och JSONB.

Den har inga beroenden av parser, katalog eller lagringmotor och kan köras offline utan databasanslutning.

## Användning

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantuttryck: 2 + 3, ligger direkt i det skrivskyddade segmentet.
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

// Konstantvikning är slutförd vid kompileringskedjan.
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

// Kolumnbaserad utvärdering: samma IR filtrerar en microbatch och uppdaterar selectionsvektorn.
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

Som standard är inga dialektfunktioner aktiverade; endast den dialektfråntagna skalära kärnan och PostgreSQL-semantiken kompileras.

- `pg`: PostgreSQL-semantik och pushdown-bestämning.
- `mariadb`: MariaDBs aritmetik, `ENUM`/`SET`, `YEAR`, vektortextkonvertering, JSON och `MATCH AGAINST`-modulen.
- `oracle`: Oracle-specifika funktioner, inklusive `NVL`, `DECODE`, `TO_CHAR`, datum- och reguljära uttrycksförgreningar.

Varje upströmskassa aktiverar endast de dialekter den faktiskt utvärderar; Valkey- och control-plane-kompilering sammanställer därför inte SQL-dialektuttryck.

## Gränssnitt

- `ExprIr`, `ExprId`, `ExprNode`: ett plant uttrycksträd där noder och argument lagras i två separata segment, med stöd för `'static const`-konstanter och veckning vid kompileringstid.
- `EvalCtx`, `eval_row`: enskild radutvärdering som utförs iterativt på en fast stackram; aritmetik och jämförelser utför inga minnesallokeringar.
- `eval_batch`, `eval_batch_project`: kolumnbaserad mikrobatchutvärdering; filtrering och `int4`-aritmetiska projektioner använder SIMD, uppdaterar `SelVec` och ger resultat som stämmer överens med enskild radutvärdering.
- `can_cast`, `type_class`: en kompileringsstid-kastmatris som skiljer mellan implicita, tilldelnings- och explicita kast.
- `FuncId`, `FUNC_BY_NAME`: ett inbyggt funktionsregister som använder `phf`-perfekt hashning.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: bestämning av TiKV:s pushdown-semantik, memoiserad över gemensamma deluttryck i `ExprIr` med `O(V + E)`-komplexitet.
- `SchemaHint`, `ColumnHint`: statisk typ, `numeric`-precision och textkollation för kolumner och parametrar.

## Inbyggda funktioner

- Strängar: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; delsträngsökning backas av `memchr::memmem`.
- Reguljära uttryck: endast användardefinierade regex-operatörer och `regexp_*`-funktioner använder `regex` och `fancy-regex`.
- Tid och UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, samt `uuidv4` och `uuidv7`.
- JSONB: funktioner som motsvarar `->`, `->>`, `#>`, `#>>`, `@>` och `?`, backade av `sonic-rs`.
- Matematik och hashning: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, m.fl.
- Vektorer: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokerneln stämmer överens med TiKV:s `VectorFloat32`.
- Kontroller för överskridning och division med noll för utökade heltal (`i8` till `u128`) delegeras till `anydb_int`.

## TiKV pushdown

- `ExactPushable`: operatörer vars semantik är helt ekvivalent med TiKV:s, inklusive trevärdig logik, `IS NULL`, heltals- och fastlängdsbinära jämförelser, `vec_l2_norm` och `vec_dims`.
- `GuardPushable`: kan endast pushas efter att exekveringslagret har bevisat att de nödvändiga villkoren är uppfyllda. Flyttalsoperatorer kräver att operander och resultat är ändliga; heltalsdivision kräver en nollskild divisor och en kvot som inte överflödar; vektoravståndsoperatorer kräver att ackumulering av `f32` inte överflödar; cosinusavstånd kräver dessutom nollskilda vektorer; `numeric` kräver en precision som inte överstiger 38 siffror.
- `LocalOnly`: operatorer som inte kan hållas konsekventa med TiKV, såsom omvandling från flyttal till heltal, obegränsade eller >38-siffriga `numeric`-värden, regex `~`/`~*`, icke-C-sammanställningar, `JSONB` och `INET`, samt `Int128`/`Uint128`/`Uuid`-litteraler och icke-ersatta parametrar som TiPB-kompilatorn inte kan generera.

## Semantik

- Trevärdeslogik: `AND` och `OR` kortsluter; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` och `NULLIF` följer PostgreSQL-semantik.
- Överflöde returnerar `22003`; division med noll returnerar `22012`.
- Batchfiltrering behåller endast de rader vars resultat är `TRUE`; en befintlig urvalsvektor snittas bitvis.
