# anydb_expr

De scalar-expressiekernel van anydb voor pure berekeningen.

Expressies worden gecompileerd naar een vlakke slice van `ExprIr`; dezelfde IR stuurt zowel de toewijingsvrije enkele-rij-evaluatie als de op `fearless_simd` gebaseerde microbatch-evaluatie per kolom. Ingebouwde functies dekken gangbare PostgreSQL 19-scalars, uitgebreide gehele getallen en JSONB.

Het heeft geen afhankelijkheid van een parser, catalogus of opslagengine en kan offline draaien zonder databaseverbinding.

## Gebruik

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Constante expressie: 2 + 3, staat rechtstreeks in het alleen-lezen-segment.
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

// Constante vouwing wordt voltooid op compile-tijd.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Enkele-rij-evaluatie: kolomwaarden worden aangeleverd door de evaluatiecontext.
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

// Kolom-evaluatie: dezelfde IR filtert een microbatch en werkt de selectievector bij.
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

## Functies

Standaard zijn er geen dialectfuncties ingeschakeld; alleen de dialectonafhankelijke scalarkernel en de PostgreSQL-semantiek worden gecompileerd.

- `pg`: PostgreSQL-semantiek en pushdown-bepaling.
- `mariadb`: MariaDB-rekenkunde, `ENUM`/`SET`, `YEAR`, vector-tekstconversie, JSON en de `MATCH AGAINST`-module.
- `oracle`: Oracle-specifieke functies, waaronder `NVL`, `DECODE`, `TO_CHAR` en takken voor datums en reguliere expressies.

Elk upstream-crate schakelt alleen de dialecten in die het daadwerkelijk evalueert; Valkey- en control-plane-builds compileren daarom geen SQL-dialectexpressies.

## Interfaces

- `ExprIr`, `ExprId`, `ExprNode`: een vlakke expressietree waarin knooppunten en argumenten in twee afzonderlijke slices worden opgeslagen, met ondersteuning voor `'static const`-constanten en compile-time folding.
- `EvalCtx`, `eval_row`: evaluatie van één rij, iteratief uitgevoerd op een vast stackframe; rekenkundige bewerkingen en vergelijkingen voeren geen allocaties uit.
- `eval_batch`, `eval_batch_project`: columnaire microbatchevaluatie; filtering en `int4`-rekenkundige projecties maken gebruik van SIMD, werken de `SelVec` bij en produceren resultaten die consistent zijn met de evaluatie van één rij.
- `can_cast`, `type_class`: een castmatrix op compileertijd die impliciete, toewijzings- en expliciete casts onderscheidt.
- `FuncId`, `FUNC_BY_NAME`: een ingebouwd functieregister dat `phf`-perfect hashing gebruikt.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: bepaling van TiKV-pushdownsemantiek, gememoiseerd over gemeenschappelijke subexpressies in `ExprIr` met een complexiteit van `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statisch type, `numeric`-precisie en tekstcollatie voor kolommen en parameters.

## Ingebouwde functies

- Strings: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; substringzoekopdrachten worden ondersteund door `memchr::memmem`.
- Reguliere expressies: alleen door de gebruiker gedefinieerde regex-operatoren en `regexp_*`-functies maken gebruik van `regex` en `fancy-regex`.
- Tijd en UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, evenals `uuidv4` en `uuidv7`.
- JSONB: functies die overeenkomen met `->`, `->>`, `#>`, `#>>`, `@>` en `?`, ondersteund door `sonic-rs`.
- Wiskunde en hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` en meer.
- Vectors: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; de microkernel is consistent met TiKV's `VectorFloat32`.
- Controles voor overflow en delen door nul voor uitgebreide gehele getallen (`i8` tot en met `u128`) worden gedelegeerd aan `anydb_int`.

## TiKV-pushdown

- `ExactPushable`: operatoren waarvan de semantiek volledig gelijk is aan die van TiKV, inclusief drieswaardige logica, `IS NULL`, vergelijkingen van gehele getallen en binaire waarden met vaste lengte, `vec_l2_norm` en `vec_dims`.
- `GuardPushable`: alleen pushbaar nadat de uitvoeringslaag de vereiste voorwaarden heeft bewezen. Floating-point-operatoren vereisen dat operanden en resultaten eindig zijn; geheeltallige deling vereist een niet-nul deler en een quotiënt dat niet overloopt; vectorafstandsoperatoren vereisen dat `f32`-accumulatie niet overloopt; cosinusafstand vereist bovendien niet-nul vectoren; `numeric` vereist een precisie die niet meer dan 38 cijfers bedraagt.
- `LocalOnly`: operatoren die niet consistent kunnen worden gehouden met TiKV, zoals conversie van float naar geheel getal, onbegrensde of `numeric`-waarden met meer dan 38 cijfers, regex `~`/`~*`, niet-C-collaties, `JSONB` en `INET`, evenals `Int128`/`Uint128`/`Uuid`-literalen en niet-vervangen parameters die de TiPB-compiler niet kan genereren.

## Semantiek

- Driewaardige logica: `AND` en `OR` maken kortsluiting; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` en `NULLIF` volgen de PostgreSQL-semantiek.
- Overloop geeft `22003` terug; deling door nul geeft `22012` terug.
- Batchfiltering behoudt alleen rijen waarvan het resultaat `TRUE` is; een bestaande selectievector wordt bitgewijs geïntersecteerd.
