# anydb_expr

anydb se suiwer rekenkundige skalêre-uitdrukkingskern.

Uitdrukkings word gekompileer na plat skyfies `ExprIr`; dieselfde IR dryf gelyktyd nul-toewysing één-ry-evaluering en kolomgebaseerde mikro-batch-evaluering met `fearless_simd` aan. Ingeboude funksies dek algemene skalêre, uitgebreide heelgetal- en JSONB-funksies van PostgreSQL 19.

Geen afhanklikheid van parser, katalogus of bergingsmotor nie; kan sonder databasisverbinding, in aflynmodus, uitvoer word.

## Gebruik

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstante-uitdrukking: 2 + 3, word direk in die slegs-leessegment gereserveer.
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

// Konstante-vouing word tydens kompilering voltooi.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Eén-ry-evaluering: kolomwaardes word deur die evalueringkonteks verskaf.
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

// Kolomgebaseerde evaluering: dieselfde IR filter mikro-batches en werk die seleksivektor by.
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

Geen dialekkarakteristieke word standaard ingeskakel nie; slegs die dialek-onafhanklike skalêre kern en PostgreSQL-semantiek word gekompileer.

- `pg`: PostgreSQL-semantiek en afstootbeoordeling.
- `mariadb`: MariaDB-rekenkunde, `ENUM`/`SET`, `YEAR`, vektor-na-tekstkonversie, JSON en die `MATCH AGAINST`-module.
- `oracle`: Oracle-spesifieke funksies, waaronder `NVL`, `DECODE`, `TO_CHAR`, datums en reguliere-uitdrukkingsvertakkings.

Elke hoërvlak-crate skakel slegs die dialek in wat dit werklik evalueer; Valkey en die beheervlak bou gevolglik nie SQL-dialekutdrukkings nie.

## Kore

- `ExprIr`, `ExprId`, `ExprNode`: plat uitdrukkingsboom waarin nodusse en parameters in twee skyfies geskei word; ondersteun `'static const`-konstantes en kompileringstyd-vouing.
- `EvalCtx`, `eval_row`: één-ry-evaluering met vaste stapelrame vir iteratiewe uitvoering; rekenkunde en vergelykings maak geen toewysings nie.
- `eval_batch`, `eval_batch_project`: kolomgebaseerde mikro-batch-evaluering; filtering en `int4`-rekenkundige projeksie gebruik SIMD, `SelVec` word bygewerk en resultate stem met één-ry-evaluering ooreen.
- `can_cast`, `type_class`: kompileringstyd-omskakelingsmatriks wat tussen implisiete, toewysings- en eksplisiete omskakelings onderskei.
- `FuncId`, `FUNC_BY_NAME`: `phf`-perfekte-hashingregister vir ingeboude funksies.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV-afstootsemantiekbeoordeling wat gemeenskaplike subuitdrukkings in `ExprIr` memiseer; kompleksiteit `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statiese tipe-inligting vir kolomme en parameters, `numeric`-akkuraatheid en tekstordelingsreëls.

## Ingeboude funksies

- Tekst: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; subtekstsoektogte is gebaseer op `memchr::memmem`.
- Reguliere uitdrukkings: slegs gebruikers se reguliere-uitdrukkingsoperateurs en `regexp_*`-funksies gebruik `regex` en `fancy-regex`.
- Tyd en UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, asook `uuidv4` en `uuidv7`.
- JSONB: funksies wat ooreenstem met `->`, `->>`, `#>`, `#>>`, `@>` en `?`, gebaseer op `sonic-rs`.
- Wiskunde en hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ens.
- Vektore: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; die mikrokern stem met TiKV se `VectorFloat32` ooreen.
- Oorloop- en nul-deelkontroles vir die uitgebreide heelgetalle `i8` tot `u128` word aan `anydb_int` gedelegeer.

## TiKV-afstoot

- `ExactPushable`: operateurs met semantiek wat volledig ekwivalent is aan TiKV, waaronder drie-waarde-logika, `IS NULL`, heelgetal- en vaste-lengte-binaêre vergelykings, `vec_l2_norm` en `vec_dims`.
- `GuardPushable`: kan slegs afgestoot word nadat die uitvoeringslaag die voorwaardes bewys het. Vloetpuntoperateurs vereis dat operandes en resultate eindig is; heelgetaldeel vereis dat die deler nie nul is en die quotiënt nie oorloop nie; vektorafstande vereis dat `f32`-akkumulering nie oorloop nie; kosinusafstand vereis ook nie-nulvektore; `numeric` vereis dat die akkuraatheid nie 38 oorskry nie.
- `LocalOnly`: operateurs wat nie met TiKV se semantiek ooreengestem kan word nie, soos vloetpunt-na-heelgetal-omskakeling, onbegrensde of meer as 38-syfer `numeric`, reguliere uitdrukkings `~`/`~*`, nie-C-ordelingsreëls, `JSONB` en `INET`, asook `Int128`/`Uint128`/`Uuid`-literale en onvervangte parameters wat die TiPB-kompilator nie kan hanteer nie.

## Semantiek

- Drie-waarde-logika: `AND` en `OR` gebruik kortsluiting; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` stem met PostgreSQL ooreen.
- Oorloop lewer `22003`; deel deur nul lewer `22012`.
- Batch-filtering behou slegs rye waarvan die resultaat `TRUE` is; bestaande seleksivektore word bitgewys gesny.
