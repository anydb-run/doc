# anydb_expr

„anydb“ grynojo skaičiavimo skaliarinių išraiškų branduolys.

Išraiškos kompiliuojamos į plokščią `ExprIr` pjūvį; tas pats IR vienu metu valdo tiek vertinimą vienoje eilutėje be paskirstymo, tiek stulpelinį mikro-partijų vertinimą, grindžiamą `fearless_simd`. Įdiegtos funkcijos apima dažniausiai naudojamas „PostgreSQL 19" skaliarines funkcijas, papildomus sveikųjų skaičių tipus ir JSONB.

Nėra priklausomybės nuo analizatoriaus, katalogo ar saugojimo variklio, todėl galima veikti neprisijungus prie duomenų bazės.

## Naudojimas

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantinė išraiška: 2 + 3, tiesiogiai įkeliama į tik skaitymo skiltį.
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

// Vertinimas vienoje eilutėje: stulpelio reikšmes pateikia vertinimo kontekstas.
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

// Stulpelinis vertinimas: tas pats IR filtruoja mikro-partijas ir atnaujina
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

Pilnas pavyzdys – `examples/expr.rs`.

## Savybės

Nėra įgalinama nė viena dialektų savybė, kompiliuojamas tik su dialektais nesusijęs skaliarinis branduolys ir PostgreSQL semantika.

- `pg`: PostgreSQL semantika ir pushdown nustatymas.
- `mariadb`: MariaDB aritmetika, `ENUM`/`SET`, `YEAR`, vektorinių teksto konversijos, JSON ir `MATCH AGAINST` moduliai.
- `oracle`: Oracle specifiškos funkcijos, įskaitant `NVL`, `DECODE`, `TO_CHAR`, datos ir reguliųjų reiškinių šakos.

Kiekvienas viršutinis crate įgalina tik tai dialektą, kurią jis iš tikrųjų vertina, todėl Valkey ir valdymo plokštės kompiavimas nekompiuliuoja SQL dialektų išraiškų.

## Sąsajos

- `ExprIr`, `ExprId`, `ExprNode`: plokščia išraiškų medis, mazgai ir parametrai saugomi atskiruose slenyse, palaikomos `'static const` konstantos ir kompiliavimo laikotarpio sulenkimas.
- `EvalCtx`, `eval_row`: vienos eilutės vertinimas, naudojant fiksuotą stalo rėmelį iteratyviam vykdymui, aritmetika ir palyginimai neatlieka atminties skyrimo.
- `eval_batch`, `eval_batch_project`: stulpelinis mikrobatch vertinimas, filtravimas ir `int4` aritmetinė projekcija vykdoma per SIMD, atnaujinama `SelVec`, rezultatai atitinka vienos eilutės vertinimą.
- `can_cast`, `type_class`: kompiliavimo laikotarpio konversijų matrica, skiria implicitines, priskyrimo ir eksplicitas konversijas.
- `FuncId`, `FUNC_BY_NAME`: įgimtų funkcijų registras su `phf` tobulu hasliavimu.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV pushdown semantikos nustatymas, atmintijama pagal `ExprIr` bendrąsias po išraiškas, sudėtingumas `O(V + E)`.
- `SchemaHint`, `ColumnHint`: stulpelių ir parametrų statiniai tipai, `numeric` tikslumas ir teksto rūšiavimo taisyklės.

## Įgimtos funkcijos

- Eilutės: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`. Subeilučių paieška grindžiama `memchr::memmem`.
- Reguliariosios išraiškos: tik naudotojo reguliariųjų išraiškų operatoriai ir `regexp_*` funkcijos naudoja `regex` ir `fancy-regex`.
- Laikas ir UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, taip pat `uuidv4` ir `uuidv7`.
- JSONB: su `->`, `->>`, `#>`, `#>>`, `@>`, `?` susijusios funkcijos grindžiamos `sonic-rs`.
- Matematika ir maišos funkcijos: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ir kt.
- Vektoriai: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`. Mikrobranduolys suderinamas su TiKV `VectorFloat32`.
- Išplėstinių sveikųjų skaičių nuo `i8` iki `u128` perplaužimo ir dalybos iš nulio patikros deleguojamos `anydb_int`.

## TiKV nuleidimas

- `ExactPushable`: operatoriai, kurių semantika visiškai atitinka trivertę logiką, `IS NULL`, sveikųjų skaičių ir fiksuoto ilgio binarinių duomenų palyginimus, `vec_l2_norm` bei `vec_dims`.
- `GuardPushable`: nuleisti galima tik įvykdžius vykdymo lygmens įrodymo sąlygas. Skaičių su kableliu operatoriams reikalaujama, kad operandai ir rezultatas būtų baigtiniai; sveikųjų skaičių dalyboje reikalaujama, kad dalytojas nebūtų nulis ir daliklis neperplaužtų; vektorių atstumams reikalaujama, kad `f32` sumavimas neperplaužtų; kosinuso atstumui taip pat reikalaujama, kad vektorius nebūtų nulinis; `numeric` reikalaujama, kad tikslumas neviršytų 38.
- `LocalOnly`: operatoriai, kurių negalima suderinti su TiKV, pavyzdžiui, skaičių su kableliu konvertavimas į sveikuosius, neriboto ilgio arba viršijančių 38 bitų `numeric`, reguliariosiosios išraiškos `~`/`~*`, ne C palyginimo taisyklės, `JSONB` ir `INET`, taip pat TiPB kompiliatoriaus negalintys įgyvendinti `Int128`/`Uint128`/`Uuid` literalai ir nepakeisti parametrai.

## Semantika

- Trivertė logika: `AND` ir `OR` trumpina skaičiavimą; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` veikia taip pat kaip PostgreSQL.
- Perplaužimas grąžina `22003`, o dalyba iš nulio – `22012`.
- Būrio filtravimas palieka tik eilutes, kurių rezultatas yra `TRUE`; esamiems pasirinkimo vektoriams atliekamas bitinis sandauga.
