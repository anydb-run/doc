# anydb_expr

anydb grynojo skaičiavimo skalariųjų išraiškų branduolys.

Išraiškos kompiliuojamos į plokščią `ExprIr` masyvą; ta pati tarpinė reprezentacija valdo ir be atminties skirstymo vienos eilutės vertinimą, ir stulpelinį mikrobatais vertinimą remiantis `fearless_simd`. Įdiegtos funkcijos apima įprastas PostgreSQL 19 skaliarines, išplėstas sveikąsias ir JSONB funkcijas.

Ji nepriklauso nuo analizatoriaus, katalogo ar saugojimo variklio, todėl gali veikti neprisijungus, be duomenų bazės ryšio.

## Naudojimas

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantinė išraiška: 2 + 3, tiesiogiai saugoma tik skaitymo srityje.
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

// Konstantų supaprastinimas atliekamas kompiliavimo metu.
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

// Stulpelinis vertinimas: ta pati tarpinė reprezentacija filtruoja mikrobatus ir atnaujina pasirinkimo vektorių.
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

Visą pavyzdį žr. `examples/expr.rs`.

## Funkcijos

Numatytai neįgalinamos jokios dialektų funkcijos; kompiliuojamos tik nuo dialekto nepriklausomos skaliarinių funkcijų šerdys ir PostgreSQL semantika.

- `pg`: PostgreSQL semantika ir nuleidimo galimybės nustatymas.
- `mariadb`: MariaDB aritmetika, `ENUM`/`SET`, `YEAR`, vektorinis teksto konvertavimas, JSON ir `MATCH AGAINST` modulis.
- `oracle`: Oracle specifinės funkcijos, įskaitant `NVL`, `DECODE`, `TO_CHAR`, datas ir reguliariųjų išraiškų šakas.

Kiekvienas aukštesnio lygio crate įjungia tik tą dialektą, kurio funkcijas iš tikrųjų vertina; todėl Valkey ir valdymo plokštes kompiliuojant SQL dialektų išraiškų nekompiliuoja.

## Sąsajos

- `ExprIr`, `ExprId`, `ExprNode`: plokščias išraiškų medis, kurio mazgai ir argumentai saugomi dviejuose atskiruose masyvuose, palaikantis `'static const` konstantas bei kompiliavimo metu atliekamą konstantų supaprastinimą.
- `EvalCtx`, `eval_row`: vienos eilutės vertinimas, iteratyviai vykdomas naudojant fiksuotą krūvos rėmelį; aritmetinės ir palyginimo operacijos neatlieka atminties skirstymo.
- `eval_batch`, `eval_batch_project`: stulpelinis mikrobatais vertinimas; filtravimas ir `int4` aritmetinis projektavimas naudoja SIMD, atnaujina `SelVec` ir generuoja rezultatus, suderinamus su vienos eilutės vertinimu.
- `can_cast`, `type_class`: kompiliavimo metu apskaičiuojama konvertavimo lentelė, skirianti neapibrėžtuosius, priskyrimo ir aiškius konvertavimus.
- `FuncId`, `FUNC_BY_NAME`: įdiegtų funkcijų registras, naudojantis `phf` tobuląją maišą.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV nuleidimo semantikos nustatytuvai, memoizuojantys bendrus `ExprIr` poišraiškus; sudėtingumas – `O(V + E)`.
- `SchemaHint`, `ColumnHint`: stulpelių ir argumentų statiniai tipai, `numeric` tikslumas bei teksto rūšiavimo taisyklės.

## Įdiegtos funkcijos

- Stringai: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; postringių paiešką užtikrina `memchr::memmem`.
- Reguliariosios išraiškos: tik naudotojo apibrėžti regex operatoriai ir `regexp_*` funkcijos naudoja `regex` ir `fancy-regex`.
- Laikas ir UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, taip pat `uuidv4` ir `uuidv7`.
- JSONB: funkcijos, atitinkančios `->`, `->>`, `#>`, `#>>`, `@>` ir `?`, užtikrinamos naudojant `sonic-rs`.
- Matematika ir maišos: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ir kt.
- Vektoriai: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrošerdys atitinka TiKV `VectorFloat32`.
- Išplėstųjų sveikųjų skaičių (nuo `i8` iki `u128`) perpildymo ir dalybos iš nulio patikrinimai perduodami `anydb_int`.

## TiKV nuleidimas

- `ExactPushable`: operatoriai, kurių semantika visiškai atitinka TiKV, įskaitant trijų reikšmių logiką, `IS NULL`, sveikųjų skaičių ir fiksuoto ilgio binarinius palyginimus, `vec_l2_norm` bei `vec_dims`.
- `GuardPushable`: gali būti nuleidžiami tik įrodžius, kad vykdymo lygmeniu tenkinamos reikiamos sąlygos. Skaičių su kableliu operatoriai reikalauja, kad operandai ir rezultatas būtų baigtinės reikšmės; sveikųjų skaičių dalyba reikalauja, kad dalytojas nebūtų nulis ir kokybė neperpildytų; vektorinių atstumų operatoriai reikalauja, kad `f32` sumavimas neperpildytų; kosinuso atstumas taip pat reikalauja, kad vektorius nebūtų nulinis; `numeric` reikalauja, kad tikslumas neviršytų 38 skaitmenų.
- `LocalOnly`: operatoriai, kurių semantikos negalima suderinti su TiKV, pavyzdžiui, skaičių su kableliu konvertavimas į sveikuosius, neapriboto tikslumo arba daugiau nei 38 skaitmenų `numeric` reikšmės, reguliariųjų išraiškų operatoriai `~`/`~*`, ne C rūšiavimo taisyklės, `JSONB` ir `INET`, taip pat `Int128`/`Uint128`/`Uuid` literalai ir nepakeisti parametrai, kurių TiPB kompiliatorius negali sugeneruoti.

## Semantika

- Trijų reikšmių logika: `AND` ir `OR` palaiko trumpąją vertinimo eigą; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` ir `NULLIF` vadovaujasi PostgreSQL semantika.
- Perpildymas grąžina `22003`; dalyba iš nulio grąžina `22012`.
- Partijų filtravimas išlaiko tik tas eilutes, kurių rezultatas yra `TRUE`; esamas pasirinkimo vektorius atnaujinamas atliekant bitinį „ir".
