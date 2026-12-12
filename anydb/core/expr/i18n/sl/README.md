# anydb_expr

Jedro za izračun skalarne izraze v anydb.

Izrazi se kompilirajo v ravne rezine `ExprIr`; ena in ista IR poganja tako vrednotanje enega vrstica brez alokacije kot mikropartijsko stolpčno vrednotanje na osnovi `fearless_simd`. Vgrajene funkcije pokrivajo pogosto uporabljene skalarne funkcije PostgreSQL 19, razširjene celoštevilske tipe in JSONB.

Ne odvisi od analizatorja, imenika ali shranjevalnega mehanizma ter lahko deluje brez povezave, brez povezave z zbirko podatkov.

## Uporaba

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantni izraz: 2 + 3, neposredno nastanjen v samo za branje segmentu.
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

// Zlaganje konstant se konča že med kompilacijo.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Vrednotanje enega vrstica: vrednosti stolpcev zagotavlja kontekst vrednotenja.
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

// Stolpčno vrednotanje: ena in ista IR filtrira mikropartije in posodablja vektor izbora.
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

Celoten primer je v `examples/expr.rs`.

## Značilnosti

Privzeto ni omogočena nobena dialektična značilnost; kompilirajo se le skalarne jedro, neodvisne od dialekta, in semantika PostgreSQL.

- `pg`: Semantika PostgreSQL in odločanje o spuščenem izračunu.
- `mariadb`: Aritmetika MariaDB, `ENUM`/`SET`, `YEAR`, pretvorbe vektorskega besedila, JSON in modul `MATCH AGAINST`.
- `oracle`: Oraclejeve posebne funkcije, vključno z `NVL`, `DECODE`, `TO_CHAR`, datumskimi in regularnimi vejami.

Vsak zgornji crate omogoči le dialekt, ki ga dejansko vrednoti, zato Valkey in gradnja nadzorne ploskve ne kompilirata izrazov SQL-dialektov.

## Vmesniki

- `ExprIr`, `ExprId`, `ExprNode`: Ravno drevo izrazov, pri katerem so vozlišča in parametri shranjeni v dveh rezinah; podpira konstante `'static const` in zlaganje med kompilacijo.
- `EvalCtx`, `eval_row`: Vrednotanje enega vrstica, ki iterativno izvaja z uporabo fiksnih okvirjev skladišča; aritmetika in primerjave ne alokirajo.
- `eval_batch`, `eval_batch_project`: Mikropartijsko stolpčno vrednotanje; filtriranje in projekcija aritmetike `int4` potekata prek SIMD, posodablja `SelVec`, rezultati pa so enaki vrednotenju enega vrstica.
- `can_cast`, `type_class`: Matrika pretvorb med kompilacijo, ki razlikuje med implicitnimi, dodelitvenimi in eksplicitnimi pretvorbami.
- `FuncId`, `FUNC_BY_NAME`: Registracijski seznam vgrajenih funkcij s popolnim hashiranjem `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Odločanje o semantiki spuščenega izračuna v TiKV, ki na osnovi `ExprIr` memorira skupne podizraze; kompleksnost je `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Statični tipi stolpcev in parametrov, natančnost `numeric` in pravila leksikografskega razvrščanja besedila.

## Vgrajene funkcije

- Besedilo: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; iskanje podnizov temelji na `memchr::memmem`.
- Regularni izrazi: Samo uporabnikovi regularni operatorji in funkcije `regexp_*` uporabljata `regex` in `fancy-regex`.
- Čas in UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` ter `uuidv4`, `uuidv7`.
- JSONB: Funkcije, ki ustrezajo `->`, `->>`, `#>`, `#>>`, `@>`, `?`, temeljijo na `sonic-rs`.
- Matematika in hashi: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` in druge.
- Vektorji: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrojedro je skladno s `VectorFloat32` v TiKV.
- Preverjanja prelivanja in deljenja z nič za razširjene celoštevilske tipe od `i8` do `u128` se prepustijo `anydb_int`.

## Spuščen izračun v TiKV

- `ExactPushable`: Operatorji, katerih semantika je povsem enakovredna: trivalna logika, `IS NULL`, primerjave celih števil in fiksnih binarnih vrednosti, `vec_l2_norm` in `vec_dims`.
- `GuardPushable`: Lahko se spustijo šele, ko izvedbena plast potrdi pogoje. Za operacije z zveznim vejcem so potrebni končni operandi in rezultati; pri deljenju celih števil mora delitelj biti neničelen in rezultat ne sme preliti; pri vektorskih razdaljah se mora seštevanje `f32` ne preliti; pri kosinusni razdalji morajo biti vektorji neničelni; pri `numeric` natančnost ne sme presegati 38.
- `LocalOnly`: Operatorji, ki jih ni mogoče uskladiti s TiKV, na primer pretvorba zveznega vejca v celo število, neomejeni ali več kot 38-bitni `numeric`, regularni izrazi `~`/`~*`, razvrščanje, ki ni C, `JSONB` in `INET`, pa tudi literalne vrednosti `Int128`/`Uint128`/`Uuid` in nenadomestljeni parametri, ki jih TiPB-jev prevajalnik ne more izvesti.

## Semantika

- Trivalna logika: `AND` in `OR` izvajata kratko ovinkanje; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` so skladni s PostgreSQL.
- Prelivanje povzroči `22003`, deljenje z nič pa `22012`.
- Filtriranje v paketih ohrani le vrstice, katerih rezultat je `TRUE`; že obstoječi vektorji izbora se presekajo po bitih.
