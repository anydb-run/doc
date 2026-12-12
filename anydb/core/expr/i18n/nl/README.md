# anydb_expr

De puur rekenkundige scalaire expressiekern van anydb.

Expressies worden gecompileerd naar een platte slice `ExprIr`; dezelfde IR stuurt zowel allocatievrije evaluatie per rij als op `fearless_simd` gebaseerde kolomsgewijze microbatchevaluatie. Ingebouwde functies dekken de gangbare scalaire functies van PostgreSQL 19, uitgebreide gehele getallen en JSONB.

Zonder afhankelijkheid van een parser, catalogus of opslagengine kan het offline worden uitgevoerd, los van een databaseverbinding.

## Gebruik

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Constante expressie: 2 + 3, wordt direct in een read-only segment geplaatst.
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

// Constante vouwing vindt plaats tijdens de compilatie.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Evaluatie per rij: kolomwaarden worden aangeleverd door de evaluatiecontext.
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

// Kolomsgewijze evaluatie: dezelfde IR filtert microbatches en werkt de selectievector bij.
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

Zie `examples/expr.rs` voor een volledig voorbeeld.

## Kenmerken

Standaard worden geen dialectkenmerken ingeschakeld; alleen de dialectonafhankelijke scalaire kern en de PostgreSQL-semantiek worden gecompileerd.

- `pg`: PostgreSQL-semantiek en pushdown-beslissingslogica.
- `mariadb`: MariaDB-rekenkunde, `ENUM`/`SET`, `YEAR`, vector-naar-tekstconversie, JSON en de `MATCH AGAINST`-module.
- `oracle`: Oracle-specifieke functies, waaronder `NVL`, `DECODE`, `TO_CHAR`, datum- en reguliere-uitdrukkingsvertakkingen.

Elke bovenliggende crate activeert alleen de dialecten die daadwerkelijk worden geëvalueerd; de Valkey- en controlplane-builds compileren daarom geen SQL-dialectexpressies.

## Interface

- `ExprIr`, `ExprId`, `ExprNode`: een platte expressietree waarbij knooppunten en parameters in twee aparte slices worden opgeslagen, met ondersteuning voor `'static const`-constanten en compilatietijd-constantfolding.
- `EvalCtx`, `eval_row`: evaluatie van één rij, uitgevoerd iteratief met een vast stackframe; rekenkundige bewerkingen en vergelijkingen alloceren niet.
- `eval_batch`, `eval_batch_project`: kolomgeoriënteerde microbatchevaluatie; filtering en `int4`-rekenkundige projecties worden via SIMD uitgevoerd, `SelVec` wordt bijgewerkt en de resultaten komen overeen met de evaluatie van één rij.
- `can_cast`, `type_class`: een compilatietijd-conversiematrix die onderscheidt tussen impliciete, toewijzings- en expliciete conversies.
- `FuncId`, `FUNC_BY_NAME`: een register voor ingebouwde functies op basis van `phf`-perfecte hashing.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: bepalen de pushdownsemantiek voor TiKV; memoïsatie op basis van gedeelde subexpressies in `ExprIr`, met een complexiteit van `O(V + E)`.
- `SchemaHint`, `ColumnHint`: het statische type van kolommen en parameters, `numeric`-precisie en tekstordelingsregels.

## Ingebouwde functies

- Strings: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; substringzoekopdrachten zijn gebaseerd op `memchr::memmem`.
- Reguliere expressies: alleen gebruikersreguliereexpressieoperatoren en de `regexp_*`-functies gebruiken `regex` en `fancy-regex`.
- Tijd en UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, alsmede `uuidv4` en `uuidv7`.
- JSONB: de functies die overeenkomen met `->`, `->>`, `#>`, `#>>`, `@>` en `?`, gebaseerd op `sonic-rs`.
- Wiskunde en hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` enz.
- Vectors: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; de microkern is consistent met TiKV `VectorFloat32`.
- Overschrijdings- en deling-door-nul-controles voor geëxpande gehele getallen van `i8` tot `u128` worden gedelegeerd aan `anydb_int`.

## TiKV pushdown

- `ExactPushable`: operatoren waarvan de semantiek volledig equivalent is, waaronder drie-waardenlogica, `IS NULL`, vergelijkingen van gehele getallen en vaste-lengte binaire waarden, `vec_l2_norm` en `vec_dims`.
- `GuardPushable`: kan alleen worden gepusht nadat de uitvoeringslaag de voorwaarden heeft aangetoond. Floating-pointoperatoren vereisen dat operanden en resultaat eindig zijn; gehele-getal-delging vereist dat de deler niet nul is en het quotiënt niet overloopt; vectorafstanden vereisen dat `f32`-optelling niet overloopt; cosinusafstand vereist bovendien een niet-nul vector; `numeric` vereist dat de precisie niet boven de 38 uitkomt.
- `LocalOnly`: operatoren die niet consistent kunnen worden gehouden met TiKV, zoals floating-point-naar-geheel-conversie, onbegrensde of meer dan 38-bit `numeric`-waarden, reguliere expressies `~`/`~*`, niet-C-ordelingsregels, `JSONB` en

## Semantiek

- Drie-waardenlogica: `AND` en `OR` kortsluiten; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` en `NULLIF` zijn consistent met PostgreSQL.
- Overloop geeft `22003` terug, deling door nul geeft `22012` terug.
- Batchfiltering behoudt alleen rijen met het resultaat `TRUE`; bestaande selectievectoren worden bitgewijs geïntersecteerd.
