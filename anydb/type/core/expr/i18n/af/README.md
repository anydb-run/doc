# anydb_expr

Die suiwer-berekening skalêre-uitdrukkingskern van anydb.

Expressies word gekompileer na 'n plattensnit van `ExprIr`; dieselfde tussenvoorstelling dryf beide nul-toewysing-enryg-evaluasie en op `fearless_simd` gebaseerde kolom-mikrobatches-evaluasie aan. Ingeboude funksies dek algemene PostgreSQL 19-skalare, uitgebreide heelgetalle en JSONB.

Dit is nie afhanklik van 'n ontleeder, katalogus of stoor-enjin nie, en kan sonder 'n databasisverbinding aflynloop.

## Gebruik

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstante uitdrukking: 2 + 3, woon direk in die net-lees-segment.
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

// Konstantevou word tydens kompilering voltooi.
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

// Kolom-evaluasie: dieselfde tussenvoorstelling filter mikrobatches en werk die seleksiector op.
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

Verwys na `examples/expr.rs` vir 'n volledige voorbeeld.

## Kenmerke

Geen dialekkarakteristieke word standaard geaktiveer nie; slegs dialek-onafhanklike skalare kern en PostgreSQL-semantiek word gekompileer.

- `pg`: PostgreSQL-semantiek en afstootbepaling.
- `mariadb`: MariaDB-aritmetiek, `ENUM`/`SET`, `YEAR`, vektor-teks-transformasies, JSON en `MATCH AGAINST`-module.
- `oracle`: Oracle-egefunksies, insluitend `NVL`, `DECODE`, `TO_CHAR`, datum- en reguliere-uitdrukkingtakke.

Elke stroomopkrate aktiveer slegs die dialek wat dit werklik evalueer; gevolglik word SQL-dialek-uitdrukkings nie in Valkey- en beheervlak-opbou gekompileer nie.

## Koppelvlakke

- `ExprIr`, `ExprId`, `ExprNode`: 'n plattensnit-uitdrukkingsboom, waar knoestels en argumente in twee onafhanklike snitte gestoor word, wat `'static const`-konstantes en kompilertydvou ondersteun.
- `EvalCtx`, `eval_row`: enryg-evaluasie op 'n vaste stakraam; aritmetiese en vergelykingsoperasies wy nie geheue toe nie.
- `eval_batch`, `eval_batch_project`: kolom-mikrobatches-evaluasie; filtrering en `int4`-aritmetiese projeksie gebruik SIMD, werk `SelVec` op en genereer resultate wat ooreenkom met enryg-evaluasie.
- `can_cast`, `type_class`: 'n kompilertyd-transformasiematriks om implisiete, toewysing- en eksplisiete transformasies te onderskei.
- `FuncId`, `FUNC_BY_NAME`: ingeboude funksieregister wat `phf`-volmaakte hasing gebruik.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV-afstootsemantiek-bepaler, met gedenk vir algemene subuitdrukkings in `ExprIr`, met `O(V + E)`-kompleksiteit.
- `SchemaHint`, `ColumnHint`: statiese tipe van kolomme en parameters, `numeric`-presisie en teks-orderys.

## Ingeboude funksies

- Strings: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; subtekensoek word deur `memchr::memmem` ondersteun.
- Reguliere uitdrukkings: slegs gebruikersgedefinieerde regex-operatore en `regexp_*`-funksies gebruik `regex` en `fancy-regex`.
- Tyd en UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, asook `uuidv4` en `uuidv7`.
- JSONB: funksies wat ooreenkomen met `->`, `->>`, `#>`, `#>>`, `@>` en `?`, ondersteun deur `sonic-rs`.
- Wiskunde en hasing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ens.
- Vektore: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokern stem ooreen met TiKV se `VectorFloat32`.
- Oorloop- en deling-door-nul-kontroles vir uitgebreide heelgetalle (`i8` tot `u128`) word aan `anydb_int` gedelegeer.

## TiKV-pushdown

- `ExactPushable`: operatore wat semanties volkome ooreenstem met TiKV, insluitend driewaarde-logika, `IS NULL`, heelgetal- en vaslengte-binêre vergelykings, `vec_l2_norm` en `vec_dims`.
- `GuardPushable`: slegs afstootbaar nadat die uitvoeringslaag bewys het dat vereistes nagekom is. Drukoperatore vereis dat operande en resultate eindig is; heelgetaldeling vereis 'n nie-nul-divisor en geen kwosiënt-oorloop nie; vektorafstandsoperatore vereis dat `f32`-akkumulasie nie oorloop nie; kosinusafstand vereis verder 'n nie-nul-vektor; `numeric` vereis presisie nie hoër as 38 syfers nie.
- `LocalOnly`: operatore wat nie met TiKV semanties ooreenkom nie, soos druk-na-heelgetal, onbegrensd of `numeric`-waardes bo 38 syfers, reguliere-uitdrukkings `~`/`~*`, nie-C-orderys, `JSONB` en `INET`, asook `Int128`/`Uint128`/`Uuid`-literals en ongewissigde parameters wat die TiPB-kompilier nie kan genereer nie.

## Semantiek

- Driewaarde-logika: `AND` en `OR` ondersteun kortsluiting; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` en `NULLIF` volg PostgreSQL-semantiek.
- Oorloop gee `22003` terug; deling-door-nul gee `22012` terug.
- Batch-filtrering behou slegs reëls waarvan die resultaat `TRUE` is; die bestaande seleksiector ondergaan 'n bit-en-bewerking.
