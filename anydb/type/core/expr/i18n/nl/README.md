# anydb_expr

De scalar-expressiekernel van anydb voor pure berekeningen.

Expressies worden gecompileerd naar een platte slice van `ExprIr`; dezelfde tussenrepresentatie stuurt zowel de zero-allocation single-row-evaluatie als de op `fearless_simd` gebaseerde kolomgewijze microbatch-evaluatie. Ingebouwde functies omvatten gangbare PostgreSQL 19-scalars, uitgebreide gehele getallen en JSONB.

Het is niet afhankelijk van een parser, catalogus of opslagengine en kan offline draaien zonder databaseverbinding.

## Gebruik

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Constante expressie: 2 + 3, direct opgenomen in het alleen-lezen-segment.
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

// Constant folding wordt bij het compileren uitgevoerd.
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

// Kolomgewijze evaluatie: dezelfde tussenrepresentatie filtert microbatches en werkt de selectievector bij.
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

Standaard worden geen dialectfuncties ingeschakeld; alleen de dialectonafhankelijke scalaire kernels en PostgreSQL-semantiek worden gecompileerd.

- `pg`: PostgreSQL-semantiek en pushdown-beslissingen.
- `mariadb`: MariaDB-rekenkunde, `ENUM`/`SET`, `YEAR`, vector-tekstconversies, JSON en de `MATCH AGAINST`-module.
- `oracle`: Oracle-specifieke functies, waaronder `NVL`, `DECODE`, `TO_CHAR`, datum- en reguliere-expressieverwijtingen.

Elke upstream-crate schakelt alleen het dialect in dat daadwerkelijk wordt geëvalueerd; daarom worden in Valkey- en control-plane-builds geen SQL-dialectexpressies gecompileerd.

## Interfaces

- `ExprIr`, `ExprId`, `ExprNode`: een platte expressieboom waarin knooppunten en parameters in twee afzonderlijke slices worden opgeslagen, met ondersteuning voor `'static const`-constanten en compile-time folding.
- `EvalCtx`, `eval_row`: single-row-evaluatie die iteratief wordt uitgevoerd op een vaste stackframe; rekenkundige en vergelijkingsoperaties alloceren geen geheugen.
- `eval_batch`, `eval_batch_project`: kolomgewijze microbatch-evaluatie; filtering en `int4`-rekenkundige projecties gebruiken SIMD, werken `SelVec` bij en genereren resultaten die consistent zijn met single-row-evaluatie.
- `can_cast`, `type_class`: een compile-time-conversiemaatrijs waarmee implicite, toewijzings- en expliciete conversies worden onderscheiden.
- `FuncId`, `FUNC_BY_NAME`: een ingebouwd functieregister met `phf` perfect hashing.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: bepalers voor TiKV-pushdownsemantiek; hergebruikte deeluitdrukkingen in `ExprIr` worden gecache (memoïsatie), met complexiteit `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statische types van kolommen en parameters, `numeric`-precisie en tekstcollaties.

## Ingebouwde functies

- Strings: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; substringszoekwerk wordt ondersteund door `memchr::memmem`.
- Reguliere expressies: alleen door de gebruiker gedefinieerde regex-operatoren en `regexp_*`-functies gebruiken `regex` en `fancy-regex`.
- Tijd en UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, alsook `uuidv4` en `uuidv7`.
- JSONB: functies die corresponderen met `->`, `->>`, `#>`, `#>>`, `@>` en `?`, ondersteund door `sonic-rs`.
- Wiskunde en hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` e.d.
- Vectoren: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; de microkernel is consistent met `VectorFloat32` in TiKV.
- Overflow- en deling-door-nulcontroles voor uitgewerkte gehele getallen (`i8` tot `u128`) worden gedelegeerd aan `anydb_int`.

## TiKV-pushdown

- `ExactPushable`: operatoren die semantisch exact equivalent zijn met TiKV, waaronder driewaardige logica, `IS NULL`, gehele- en vastelengte-binaire vergelijkingen, `vec_l2_norm` en `vec_dims`.
- `GuardPushable`: pas pushbaar nadat in de uitvoeringslaag is aangetoond dat de vereiste voorwaarden zijn vervuld. Float-operatoren vereisen dat operanden en resultaat beide eindig zijn; gehelegetaldivisie vereist een niet-nul deler en een quotiënt zonder overflow; vectorafstandsoperatoren vereisen dat `f32`-accumulatie niet overloopt; cosine-afstand vereist bovendien dat vectoren niet nul zijn; voor `numeric` mag de precisie niet meer dan 38 cijfers bedragen.
- `LocalOnly`: operatoren waarvan de semantiek niet consistent kan worden gehouden met TiKV, zoals conversie van float naar heel getal, `numeric`-waarden zonder bovengrens of met meer dan 38 cijfers, reguliere expressie `~`/`~*`, niet-C-collaties, `JSONB` en `INET`, alsook `Int128`/`Uint128`/`Uuid`-literalen en onvervangen parameters die de TiPB-compiler niet kan genereren.

## Semantiek

- Driewaardige logica: `AND` en `OR` ondersteunen kortsluitingsevaluatie; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` en `NULLIF` volgen de PostgreSQL-semantiek.
- Overflow geeft `22003` terug; deling door nul geeft `22012` terug.
- Batchfiltering behoudt alleen rijen met het resultaat `TRUE`; bestaande selectievectoren worden met een bitwise AND gecombineerd.
