# anydb_expr

Jedro skalarnih izrazov za čisto izračunavanje v anydb.

Izrazi se prevedejo v raven rezin tipa `ExprIr`; enaka vmesna predstavitev poganja tako vrednotenje posameznih vrstic brez alokacije kot tudi stolpčno mikrobatchno vrednotenje na podlagi `fearless_simd`. Vgrajene funkcije pokrivajo pogoste skalarne funkcije PostgreSQL 19, razširjene celoštevilske tipe in JSONB.

Ne je odvisen od analizatorja, imenika ali shranjevalnega motorja in lahko deluje nepovezano ter brez povezave s podatkovno bazo.

## Uporaba

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantni izraz: 2 + 3, ki neposredno prebiva v predelu samo za branje.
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

// Konstantno zlaganje se izvede že med prevajanjem.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Vrednotenje posamezne vrstice: vrednosti stolpcev zagotavlja evalvacijski kontekst.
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

// Stolpčno vrednotenje: enaka vmesna predstavitev filtrira mikrobatche in posodablja vektor izbora.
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

Celoten primer si oglejte v `examples/expr.rs`.

## Značilnosti

Privzeto ni omogočena nobena posebnost dialekta; prevedejo se le skalarne jedrne funkcije, neodvisne od dialekta, in semantika PostgreSQL.

- `pg`: semantika PostgreSQL in odločanje o spuščenju.
- `mariadb`: aritmetika MariaDB, `ENUM`/`SET`, `YEAR`, vektorske pretvorbe besedila, JSON ter modul `MATCH AGAINST`.
- `oracle`: funkcije, specifične za Oracle, vključno z `NVL`, `DECODE`, `TO_CHAR`, datumskimi funkcijami in vejami regularnih izrazov.

Vsak nadrejeni crate omogoči le dialekt, ki ga dejansko vrednoti; zato gradnja Valkeyja in nadzorne ravni ne prevedeta izrazov SQL-ovskih dialektov.

## Vmesniki

- `ExprIr`, `ExprId`, `ExprNode`: ravno drevo izrazov, v katerem so vozlišča in parametri shranjena v dveh ločenih rezinah, podpira konstante `'static const` in zlaganje med prevajanjem.
- `EvalCtx`, `eval_row`: vrednotenje posamezne vrstice z iterativnim izvajanjem na fiksnem skladnem okvirju; aritmetične in primerjalne operacije ne alokirajo pomnilnika.
- `eval_batch`, `eval_batch_project`: stolpna ocena v mikrobatih; filtriranje in aritmetična projekcija `int4` uporabljata SIMD, posodobita `SelVec` in ustvarita rezultate, ki so skladni z ocenjo posamezne vrstice.
- `can_cast`, `type_class`: prehodna matrika v času prevoda za razlikovanje implicitnih pretvorb, pretvorb pri dodelitvi in eksplicitnih pretvorb.
- `FuncId`, `FUNC_BY_NAME`: registr vgrajenih funkcij s popolnim hashingom s knjižnico `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: odločitelj semantike potiskanja v TiKV z memorizacijo skupnih podizrazov v `ExprIr`, kompleksnostjo `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statični tipi stolpcev in parametrov, natančnost `numeric` ter pravila razvrščanja besedila.

## Vgrajene funkcije

- Nizovi: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; iskanje podnizov je podprto s knjižnico `memchr::memmem`.
- Redizni izrazi: le uporabniško definirani redizni operatorji in funkcije `regexp_*` uporabljata `regex` in `fancy-regex`.
- Čas in UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` ter `uuidv4` in `uuidv7`.
- JSONB: funkcije, ki ustrezajo operatorjem `->`, `->>`, `#>`, `#>>`, `@>` in `?`, podprte s knjižnico `sonic-rs`.
- Matematika in hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` ipd.
- Vektorji: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrojedra so skladna z `VectorFloat32` v TiKV.
- Preverjanje preliva in deljenja z ničlo za razširjena cela števila (`i8` do `u128`) je prepuščeno knjižnici `anydb_int`.

## Potiskanje v TiKV

- `ExactPushable`: operatorji, katerih semantika je popolnoma enakovredna TiKV, vključno s trovalno logiko, `IS NULL`, primerjavo celih števil in binarnih nizov fiksne dolžine, `vec_l2_norm` ter `vec_dims`.
- `GuardPushable`: potiskanje je možno šele, ko izvedbna plast dokaže izpolnitev zahtevanih pogojev. Plavajoči operatorji zahtevajo, da so operandi in rezultat končne vrednosti; deljenje celih števil zahteva neničlenega delitelja in da količnik ne preseže meje; operatorji razdalje vektorjev zahtevajo, da seštevanje v `f32` ne preseže meje; kosinusna razdalja poleg tega zahteva, da vektorja nista enaka nič; `numeric` zahteva natančnost, ki ne presega 38 mest.
- `LocalOnly`: operatorji, pri katerih ni mogoče ohraniti semantične skladnosti s TiKV, npr. pretvorba plavajočih števil v cela, `numeric` vrednosti brez mej ali z natančnostjo nad 38 mesti, redizni operatorja `~`/`~*`, razvrščanje drugačno od C, `JSONB` in `INET` ter literali `Int128`/`Uint128`/`Uuid` in nezamenjani parametri, ki jih TiPB prevajalnik ne more generirati.

## Semantika

- Trovalna logika: `AND` in `OR` podpirata skrajšano evalvacijo; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` in `NULLIF` sledijo semantiki PostgreSQL.
- Preliv vrne `22003`; deljenje z ničlo vrne `22012`.
- Stično filtriranje ohrani le vrstice, katerih rezultat je `TRUE`; na obstoječi izbiralni vektor se izvede bitna operacija `AND`.
