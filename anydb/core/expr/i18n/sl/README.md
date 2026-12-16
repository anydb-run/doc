# anydb_expr

Jedro skalarnih izrazov za čisto izračunavanje v anydb.

Izrazi se prevedejo v ravno rezino `ExprIr`; isti IR poganja tako vrednotenje posamezne vrstice brez dodeljevanja pomnilnika kot stolpčno vrednotenje mikropaketov na osnovi `fearless_simd`. Vgrajene funkcije zajemajo pogoste skalarne tipe PostgreSQL 19, razširjena cela števila in JSONB.

Nima odvisnosti od razčlenjevalnika, kataloga ali shranjevalnega mehanizma in lahko deluje tudi brez povezave s podatkovno zbirko.

## Uporaba

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantni izraz: 2 + 3, ki leži neposredno v segmentu samo za branje.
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

// Zlaganje konstant se izvede že v času prevajanja.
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

// Stolpčno vrednotenje: isti IR filtrira mikropaket in posodobi vektor izbire.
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

Za celoten primer glejte `examples/expr.rs`.

## Značilnosti

Privzeto ni omogočena nobena funkcija dialekta; prevedena sta samo dialektno neodvisno jedro skalarnih izrazov in semantika PostgreSQL.

- `pg`: Semantika PostgreSQL in določanje potiskanja navzdol.
- `mariadb`: Aritmetika MariaDB, `ENUM`/`SET`, `YEAR`, pretvorba vektorskega besedila, JSON in modul `MATCH AGAINST`.
- `oracle`: Oraclejeve posebne funkcije, vključno z `NVL`, `DECODE`, `TO_CHAR`, ter veje za datume in regularne izraze.

Vsak nadrejeni paket omogoča samo tiste dialekte, ki jih dejansko ovrednoti; zato gradnje Valkeyja in nadzorne ploskve ne kompilirajo izrazov SQL-dialektov.

## Vmesniki

- `ExprIr`, `ExprId`, `ExprNode`: raven drevesni izraz, pri katerem so vozlišča in argumenti shranjeni v dveh ločenih rezih, podpira pa konstante `'static const` in kompilacijsko zlaganje.
- `EvalCtx`, `eval_row`: ovrednotenje ene vrstice, izvedeno iterativno na fiksnem skladnem okviru; aritmetične operacije in primerjave ne izvajajo nobenih alokacij.
- `eval_batch`, `eval_batch_project`: stolpčno ovrednotenje v mikroskupinah; filtriranje in aritmetične projekcije `int4` uporabljajo SIMD, posodabljajo `SelVec` ter ustvarjajo rezultate, skladne z ovrednotenjem ene vrstice.
- `can_cast`, `type_class`: kompilacijska matrika pretvorb, ki razlikuje med implicitnimi, dodelitvenimi in eksplicitnimi pretvorbami.
- `FuncId`, `FUNC_BY_NAME`: vgrajen registar funkcij, ki uporablja popolno hasiranje `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: določanje semantike potiskanja v TiKV, memoizirano po skupnih podizrazih v `ExprIr` s kompleksnostjo `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statični tipi, natančnost `numeric` in leksikografska razvrstitev besedil za stolpce in parametre.

## Vgrajene funkcije

- Nizki: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; iskanje podnizov temelji na `memchr::memmem`.
- Redni izrazi: samo uporabniško definirani operatorji regularnih izrazov in funkcije `regexp_*` uporabljajo `regex` in `fancy-regex`.
- Čas in UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, pa tudi `uuidv4` in `uuidv7`.
- JSONB: funkcije, ki ustrezajo `->`, `->>`, `#>`, `#>>`, `@>` in `?`, temeljijo na `sonic-rs`.
- Matematika in hasiranje: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` in še več.
- Vektorji: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrojedro je skladno s `VectorFloat32` v TiKV.
- Preverjanja prenosa in deljenja z nič za razširjene celoštevilske tipe (`i8` do `u128`) so prepuščena modulu `anydb_int`.

## Potiskanje v TiKV

- `ExactPushable`: operatorji, katerih semantika je povsem enakovredna TiKV, vključno s trivalentno logiko, `IS NULL`, primerjavami celih števil in binarnih podatkov fiksne dolžine, `vec_l2_norm` ter `vec_dims`.
- `GuardPushable`: mogoče potisniti šele, ko izvedbeni sloj potrdi zahtevane pogoje. Operaterji s plavajočo vejico zahtevajo, da so operandi in rezultati končni; celoštevilsko deljenje zahteva delitelj, ki ni enak nič, in količnik, ki ne presega mej vrednosti; operaterji za vektorsko razdaljo zahtevajo, da akumulacija `f32` ne presega mej vrednosti; kosinusna razdalja dodatno zahteva vektorje, ki niso ničelni; `numeric` zahteva natančnost, ki ne presega 38 mest.
- `LocalOnly`: operaterji, ki jih ni mogoče vzdrževati v skladu s TiKV, kot so pretvorba iz števila s plavajočo vejico v celo število, neomejene ali `numeric` vrednosti z več kot 38 mesti, regularni izrazi `~`/`~*`, kolacije, ki niso C, `JSONB` in `INET`, ter literalne vrednosti `Int128`/`Uint128`/`Uuid` in nezamenjani parametri, ki jih prevajalnik TiPB ne more izpisati.

## Semantika

- Trosklopna logika: `AND` in `OR` izvajata kratko sklenitev; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` in `NULLIF` sledijo semantiki PostgreSQL.
- Prekoračitev meje vrednosti vrne `22003`; deljenje z nič pa vrne `22012`.
- Masovno filtriranje obdrži le vrstice, katerih rezultat je `TRUE`; obstoječi vektor izborov se preseče bit za bitom.
