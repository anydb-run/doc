# anydb_expr

anydb grynojo skaičiavimo skalariųjų išraiškų branduolys.

Išraiškos kompiliuojamos į plokščią `ExprIr` elementų juostą; tas pats tarpinis kodas (IR) naudojamas tiek vertinant vieną eilutę be atminties skyrimo, tiek vertinant stulpelinius mikrogrupes pagal `fearless_simd`. Įdiegtos funkcijos apima įprastus PostgreSQL 19 skaliarus, išplėstinius sveikuosius skaičius ir JSONB.

Jis nepriklauso nuo sintaksės analizatoriaus, katalogo ar saugojimo variklio ir gali veikti neprisijungus, be ryšio su duomenų baze.

## Naudojimas

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Pastovioji išraiška: 2 + 3, saugoma tiesiogiai tik skaitymo segmente.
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

// Pastoviųjų reikšmių supaprastinimas atliekamas kompiliavimo metu.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Vertinimas pagal vieną eilutę: stulpelių reikšmes pateikia vertinimo kontekstas.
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

// Stulpelinis vertinimas: tas pats tarpinis kodas filtruoja mikrogrupę ir atnaujina pasirinkimo vektorių.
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

Išsamų pavyzdį žr. `examples/expr.rs`.

## Funkcijos

Numatytuoju būdu įjungtos jokios dialekto funkcijos; kompiliuojamas tik nuo dialekto nepriklausantis skaliarinių išraiškų branduolys ir PostgreSQL semantika.

- `pg`: PostgreSQL semantika ir funkcijų perkėlimo į duomenų šaltinį nustatymas.
- `mariadb`: MariaDB aritmetika, `ENUM`/`SET`, `YEAR`, vektorinių tekstinių duomenų konvertavimas, JSON ir `MATCH AGAINST` modulis.
- `oracle`: Oracle specifinės funkcijos, įskaitant `NVL`, `DECODE`, `TO_CHAR`, datų ir reguliariųjų išraiškų funkcijas.

Kiekvienas pirmyn nukreiptas kraitas įjungia tik tuos dialektus, kuriuos iš tikrųjų vertina; todėl Valkey ir valdymo plano statiniai nekompleliuoja SQL dialektų išraiškų.

## Sąsajos

- `ExprIr`, `ExprId`, `ExprNode`: plokščias išraiškų medis, kuriame mazgai ir argumentai saugomi dviejose atskirose juostose, palaikantys ‘static const’ konstantas ir kompiliavimo metu atliekamą sulenkimą.
- `EvalCtx`, `eval_row`: vienos eilutės vertinimas, atliekamas iteratyviai fiksuotoje krūvos srityje; aritmetika ir palyginimai neatlieka allokacijų.
- `eval_batch`, `eval_batch_project`: stulpelinis mikro-partijų vertinimas; filtravimas ir int4 aritmetinės projekcijos naudoja SIMD, atnaujina `SelVec` ir sukuria rezultatus, atitinkančius vienos eilutės vertinimą.
- `can_cast`, `type_class`: kompiliavimo metu naudojama keitimo matrica, skirianti neapibrėžtus, priskyrimo ir aiškius keitimus.
- `FuncId`, `FUNC_BY_NAME`: įdiegtų funkcijų registras, naudojantis `phf` tobulą maišavimą.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV nuleidimo semantikos nustatymas, memorizuotas pagal bendrąsias dalines išraiškas `ExprIr` su O(V + E) sudėtingumu.
- `SchemaHint`, `ColumnHint`: statiškas tipas, skaitmeninis tikslumas ir teksto sutvarkymas stulpeliams bei parametrams.

## Įdiegtos funkcijos

- Eilutės: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; postringio paieška palaikoma `memchr::memmem`.
- Reguliariosios išraiškos: tik vartotojo apibrėžti reguliariųjų išraiškų operatoriai ir `regexp_*` funkcijos naudoja `regex` ir `fancy-regex`.
- Laikas ir UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, taip pat `uuidv4` ir `uuidv7`.
- JSONB: funkcijos, atitinkančios `->`, `->>`, `#>`, `#>>`, `@>` ir `?`, palaikomos `sonic-rs`.
- Matematika ir maišavimas: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ir daugiau.
- Vektoriai: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrobranduolys atitinka TiKV `VectorFloat32`.
- Per pernelyg didelių skaičių ir dalybos iš nulio patikrinimai išplėstiems sveikiesiems skaičiams (`i8` iki `u128`) patikimi `anydb_int`.

## TiKV nuleidimas

- `ExactPushable`: operatoriai, kurių semantika visiškai atitinka TiKV, įskaitant trijų reikšmių logiką, `IS NULL`, sveikųjų skaičių ir fiksuoto ilgio dvejetainius palyginimus, `vec_l2_norm` ir `vec_dims`.
- `GuardPushable`: įstumiamas tik po to, kai vykdymo sluoksnis patvirtina reikiamas sąlygas. Su skaičiais su kableliu susiję operatoriai reikalauja, kad operandai ir rezultatai būtų baigtiniai; sveikųjų skaičių dalyba reikalauja nenulinio dalytuvo ir perpildymo nesukeliančio dalinio; vektorinių atstumų operatoriai reikalauja, kad `f32` kaupinys neperpildytų; kosinusinis atstumas papildomai reikalauja nenulinių vektorių; `numeric` reikalauja, kad tikslumas neviršytų 38 skaitmenų.
- `LocalOnly`: operatoriai, kurių negalima išlaikyti suderinamu su TiKV, pavyzdžiui, skaičiaus su kableliu konvertavimas į sveikąjį skaičių, neapribotos arba >38 skaitmenų `numeric` reikšmės, reguliariųjų išraiškų `~`/`~*`, ne-C sortavimai, `JSONB` ir `INET`, taip pat `Int128`/`Uint128`/`Uuid` literalai ir nepakeisti parametrai, kurių TiPB kompiliatorius negali sugeneruoti.

## Semantika

- Trejų reikšmių logika: `AND` ir `OR` trumpina skaičiavimą; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ir `NULLIF` vadovaujasi PostgreSQL semantika.
- Perpildymas grąžina `22003`; dalyba iš nulio grąžina `22012`.
- Partinis filtravimas išlaiko tik tas eilutes, kurių rezultatas yra `TRUE`; esamas atrankos vektorius susikerta bitų po bitu.
