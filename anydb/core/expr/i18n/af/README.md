# anydb_expr

Die suiwer-berekening skalêre-uitdrukkingskern van anydb.

Uitdrukkings word saamgestel tot ’n plat sny van `ExprIr`; dieselfde IR dryf sowel nul-toewysing-evaluering van enkele rye as `fearless_simd`-gebaseerde kolomaritiese mikro-bat-evaluering. Ingeboude funksies dek algemene PostgreSQL 19-skalaars, uitgebreide heelgetalle en JSONB.

Dit het geen afhanklikheid van ’n ontleder, katalogus of bergingsmotor nie en kan aflyn uitgevoer word sonder ’n databasisverbinding.

## Gebruik

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstante uitdrukking: 2 + 3, geleë direk in die skryfbeskermde segment.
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

// Konstantevouing word tydens kompilasie voltooi.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Eenvoudige-reël-evaluering: kolomwaardes word deur die evalueringskonteks verskaf.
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

// Kolomgebaseerde evaluering: dieselfde IR filtreer 'n mikro-batsj en werk die seleksivektor by.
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

Sien `examples/expr.rs` vir 'n volledige voorbeeld.

## Kenmerke

Standaard word geen dialekkenmerke ingeskakel nie; slegs die dialek-agnostiese skalêre kern en PostgreSQL-semantiek word saamgestel.

- `pg`: PostgreSQL-semantiek en pushdown-bepaling.
- `mariadb`: MariaDB-rekenkunde, `ENUM`/`SET`, `YEAR`, vektor-tekstkonversie, JSON en die `MATCH AGAINST`-module.
- `oracle`: Oracle-spesifieke funksies, insluitend `NVL`, `DECODE`, `TO_CHAR`, datum- en reguliere-uitdrukkingsvertakkings.

Elke opstroom-crate skakel slegs die dialekte in wat dit werklik evalueer; Valkey- en beheervlakboue kompileer dus nie SQL-dialekuitdrukkings nie.

## Koppelvlakke

- `ExprIr`, `ExprId`, `ExprNode`: ’n plat uitdrukkingstree waarin nodusse en argumente in twee afsonderlike skyfies gestoor word, met ondersteuning vir `'static const`-konstantes en kompileringstyd-vouing.
- `EvalCtx`, `eval_row`: enkelry-evaluasie wat iteratief op ’n vaste steekraam uitgevoer word; rekenkunde en vergelykings maak geen toewysings nie.
- `eval_batch`, `eval_batch_project`: kolomgebaseerde mikro-batevaluasie; filtering en `int4`-rekenkundige projeksies gebruik SIMD, werk die `SelVec` by en lewer resultate wat met enkelry-evaluasie ooreenstem.
- `can_cast`, `type_class`: ’n kompileringstyd-kasteermatriks wat implisiete, toewysings- en eksplisiete kaste onderskei.
- `FuncId`, `FUNC_BY_NAME`: ’n ingeboude funksieregister wat `phf`-perfekte hasjering gebruik.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: bepaling van TiKV-pushdownsemantiek, gememoiseer oor algemene subuitdrukkings in `ExprIr` met `O(V + E)`-kompleksiteit.
- `SchemaHint`, `ColumnHint`: statiese tipe, `numeric`-presisie en tekskollasie vir kolomme en parameters.

## Ingeboude funksies

- Streke: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; substreeksoektogte word deur `memchr::memmem` ondersteun.
- Reguliere uitdrukkings: slegs gebruikersgedefinieerde regex-operateurs en `regexp_*`-funksies gebruik `regex` en `fancy-regex`.
- Tyd en UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, asook `uuidv4` en `uuidv7`.
- JSONB: funksies wat ooreenstem met `->`, `->>`, `#>`, `#>>`, `@>`, en `?`, ondersteun deur `sonic-rs`.
- Wiskunde en hasjering: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, en meer.
- Vektore: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; die mikro-kernel stem ooreen met TiKV se `VectorFloat32`.
- Oorvloe- en deelv-nul-ondersoeke vir uitgebreide heelgetalle (`i8` tot en met `u128`) word aan `anydb_int` delegeer.

## TiKV-pushdown

- `ExactPushable`: operateurs waarvan die semantiek volledig met TiKV ooreenstem, insluitend driedimensionele logika, `IS NULL`, heelgetal- en vaste-lengte-binêre vergelykings, `vec_l2_norm`, en `vec_dims`.
- `GuardPushable`: slegs drukbaar nadat die uitvoeringslaag bewys het dat die vereiste voorwaardes vervul is. Vlootpuntoperateurs vereis dat operanden en resultate eindig is; heelgetaldivisie vereis 'n nie-nuldivisor en 'n quotiënt wat nie oorloop nie; vektorafstandoperateurs vereis dat `f32`-akkumulasie nie oorloop nie; kosinusafstand vereis boonop nie-nulvektore; `numeric` vereis presisie wat nie 38 syfers oorskry nie.
- `LocalOnly`: operateurs wat nie met TiKV konsekwent gehou kan word nie, soos vloot-na-heelgetal-omskakeling, onbegrensde of >38-syfer `numeric`-waardes, reguliere uitdrukkings `~`/`~*`, nie-C-kollassies, `JSONB` en `INET`, asook `Int128`/`Uint128`/`Uuid`-literale en onvervangte parameters wat die TiPB-kompilator nie kan genereer nie.

## Semantiek

- Driewaardige logika: `AND` en `OR` kortsluit; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` en `NULLIF` volg PostgreSQL-semantiek.
- Oorloop lewer `22003` terug; deling deur nul lewer `22012` terug.
- Batchfiltrering behou slegs rye waarvan die resultaat `TRUE` is; 'n bestaande seleksie-vektor word bitsgewys gesny.
