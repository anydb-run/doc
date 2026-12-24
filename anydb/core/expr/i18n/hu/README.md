# anydb_expr

Az anydb kizárólag számító skaláris kifejezési magja.

A kifejezések `ExprIr` lapos szeleteként fordulnak le; ugyanaz a köztes reprezentáció hajtja meg a nulla allokációjú, soronkénti kiértékelést és a `fearless_simd`-alapú, oszlopos mikrobatch-kiértékelést is. A beépített függvények lefedik a PostgreSQL 19 gyakori skalár-, kiterjesztett egészértékű és JSONB-típusait.

Nem függ parsertől, katalógustól vagy tárolómotortól, adatbázis-kapcsolat nélkül, offline futtatható.

## Használat

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstans kifejezés: 2 + 3, közvetlenül a csak olvasható szegmensben helyezkedik el.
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

// A konstans-behelyettesítés fordításkor történik.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Egysoros értékelés: az oszlopértékeket az értékelési kontextus biztosítja.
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

// Oszlopos kiértékelés: ugyanaz a köztes reprezentáció szűri a mikrobatcheket, és frissíti a kiválasztási vektort.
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

A teljes példát lásd: `examples/expr.rs`.

## Jellemzők

Alapértelmezés szerint egyetlen dialektusjellemző sem engedélyezett; csak a dialektustól független skalárkernelek és a PostgreSQL szemantika fordul le.

- `pg`: PostgreSQL szemantika és a lefelé terjesztés eldöntése.
- `mariadb`: MariaDB-aritmetika, `ENUM`/`SET`, `YEAR`, vektorszöveg-átalakítás, JSON, valamint a `MATCH AGAINST` modul.
- `oracle`: Oracle-specifikus függvények, beleértve az `NVL`, `DECODE`, `TO_CHAR`, valamint a dátum- és reguláriskifejezés-ágakat.

Minden upstream crate csak azt a dialektust engedélyezi, amelyet ténylegesen kiértékel; ezért a Valkey- és vezérlősík-összeállítások nem fordítanak le SQL-dialektuskifejezéseket.

## Felületek

- `ExprIr`, `ExprId`, `ExprNode`: lapos kifejezésfa, amelyben a csomópontok és paraméterek két külön szeletben tárolódnak, támogatja a `'static const` konstansokat és a fordításkori behelyettesítést.
- `EvalCtx`, `eval_row`: rögzített stack-frame-en iteratívan végzett, soronkénti kiértékelés; az aritmetikai és összehasonlítási műveletek nem allokálnak memóriát.
- `eval_batch`, `eval_batch_project`: oszlopos mikrobatch-kiértékelés; a szűrés és az `int4` aritmetikai vetítés SIMD-et használ, frissíti a `SelVec`-et, és a soronkénti kiértékeléssel konzisztens eredményeket állít elő.
- `can_cast`, `type_class`: fordításkori konverziós mátrix, amely megkülönbözteti az implicit, a hozzárendelési és az explicit konverziót.
- `FuncId`, `FUNC_BY_NAME`: beépített függvények nyilvántartása `phf` tökéletes hasheléssel.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: a TiKV lefelé terjesztési szemantikájának eldöntői, amelyek az `ExprIr` közös részkifejezéseit memoizálják, `O(V + E)` bonyolultsággal.
- `SchemaHint`, `ColumnHint`: oszlopok és paraméterek statikus típusa, `numeric` pontosság, valamint szövegkollációs szabályok.

## Beépített függvények

- Karakterláncok: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; a részkarakterlánc-keresést a `memchr::memmem` támogatja.
- Reguláris kifejezések: csak a felhasználó által definiált regexoperátorok és a `regexp_*` függvények használnak `regex` és `fancy-regex` könyvtárat.
- Idő és UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, valamint `uuidv4` és `uuidv7`.
- JSONB: a `->`, `->>`, `#>`, `#>>`, `@>` és `?` operátoroknak megfelelő függvények, a `sonic-rs` támogatásával.
- Matematika és hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` stb.
- Vektorok: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; a mikrokernel összhangban van a TiKV `VectorFloat32` típusával.
- A kiterjesztett egészek (`i8`–`u128`) túlcsordulás- és nullával osztás-ellenőrzése az `anydb_int`-re van bízva.

## TiKV-lehajtás

- `ExactPushable`: a TiKV-val szemantikailag teljesen egyenértékű operátorok, beleértve a háromértékű logikát, az `IS NULL`, az egész- és rögzített hosszúságú bináris összehasonlításokat, a `vec_l2_norm`-ot és a `vec_dims`-t.
- `GuardPushable`: csak akkor terjeszthető lefelé, miután a végrehajtási réteg igazolja a szükséges feltételek teljesülését. A lebegőpontos operátorok megkövetelik, hogy mind az operandusok, mind az eredmény véges értékű legyen; az egészosztás megköveteli, hogy az osztó ne legyen nulla, és a hányados ne csorduljon túl; a vektortávolság-operátorok megkövetelik, hogy az `f32`-összegzés ne csorduljon túl; a koszinusztávolság emellett megköveteli, hogy a vektorok ne legyenek nullák; a `numeric` esetében a pontosság nem haladhatja meg a 38 jegyet.
- `LocalOnly`: olyan operátorok, amelyek nem tarthatók szemantikailag konzisztensen a TiKV-val, például a lebegőpontosból egészbe konvertálás, a korlátlan vagy 38 jegyet meghaladó `numeric` értékek, a `~`/`~*` reguláris kifejezések, a nem C kolláció, a `JSONB` és az `INET`, valamint azok az `Int128`/`Uint128`/`Uuid` literálok és nem helyettesített paraméterek, amelyeket a TiPB-fordító nem tud előállítani.

## Szemantika

- Háromértékű logika: az `AND` és az `OR` rövidzárlatos kiértékelést támogat; a `NOT`, az `IS [NOT] DISTINCT FROM`, a `CASE`, a `COALESCE` és a `NULLIF` a PostgreSQL szemantikáját követi.
- A túlcsordulás `22003`-at ad vissza; a nullával való osztás `22012`-t.
- A kötegelt szűrés csak azokat a sorokat tartja meg, amelyek eredménye `TRUE`; a meglévő kiválasztási vektorokra bitenkénti ÉS műveletet alkalmaz.
