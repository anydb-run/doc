# anydb_expr

Az anydb tisztán számítási skalárkifejezés-magja.

A kifejezéseket lapos `ExprIr` szeletként fordítjuk; ugyanaz az IR egyszerre hajtja végre a nullakiosztású egysoros kiértékelést és a `fearless_simd` alapú soros mikroparti kiértékelést. A beépített függvények lefedik a PostgreSQL 19 gyakori skalár- és bővített egészfüggvényeit, valamint a JSONB-t.

Nem támaszkodik szóelemzőre, kataluszra vagy tárolómotorra, így adatbáziskapcsolat nélkül, offline is futtatható.

## Használat

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstans kifejezés: 2 + 3, közvetlenül a csak olvasható szakaszban helyezkedik el.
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

// A konstansok behelyettesítése fordítási időben történik.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Egysoros kiértékelés: az oszlopértékeket a kiértékelési kontextus biztosítja.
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

// Soros kiértékelés: ugyanaz az IR szűri a mikropartíciókat, és frissíti a kiválasztási vektort.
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

A teljes példa az `examples/expr.rs` fájlban található.

## Jellemzők

Alapértelmezés szerint egyetlen dialektusjellemző sincs engedélyezve; csak a dialektustól független skalármag és a PostgreSQL-szemantika kerül fordításra.

- `pg`: PostgreSQL-szemantika és levezetési döntések.
- `mariadb`: MariaDB-számlálás, `ENUM`/`SET`, `YEAR`, vektoros szövegátalakítás, JSON és a `MATCH AGAINST` modul.
- `oracle`: Oracle-specifikus függvények, többek között `NVL`, `DECODE`, `TO_CHAR`, valamint dátum- és reguláris kifejezés-ágak.

A felső szintű crate-ok csak azt a dialektust kapcsolják be, amelyet ténylegesen kiértékelnek; emiatt a Valkey és a vezérlőfelület buildjei nem fordítanak SQL-dialektusú kifejezéseket.

## Interfészek

- `ExprIr`, `ExprId`, `ExprNode`: lapos kifejezésfa, amelyben a csomópontokat és a paramétereket két külön szelet tárolja; támogatja a `'static const` konstansokat és a fordítási idejű behelyettesítést.
- `EvalCtx`, `eval_row`: egysoros kiértékelés, rögzített veremkerettel iteratív végrehajtással; a számlálás és az összehasonlítás nem oszt ki memóriát.
- `eval_batch`, `eval_batch_project`: soros mikroparti kiértékelés; a szűrés és az `int4`-es számlálási projekció SIMD-vel fut, frissíti a `SelVec`-et, az eredmény pedig megegyezik az egysoros kiértékeléssel.
- `can_cast`, `type_class`: fordítási idejű konverziós mátrix, amely megkülönbözteti az implicit, a hozzárendeléses és az explicit konverziókat.
- `FuncId`, `FUNC_BY_NAME`: a beépített függvények `phf`-alapú, tökéletesen hashelt regisztrációs táblázata.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV-levezetési szemantikai döntés; az `ExprIr` közös részkifejezéseit memoizálja, a bonyolultság `O(V + E)`.
- `SchemaHint`, `ColumnHint`: az oszlopok és paraméterek statikus típusai, a `numeric` pontossága, valamint a szövegrendezési szabályok.

## Beépített függvények

- Sztringek: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; a részsztring-keresés a `memchr::memmem` alapján történik.
- Reguláris kifejezések: csak a felhasználói reguláris operátorok és a `regexp_*` függvények használják a `regex` és a `fancy-regex` könyvtárat.
- Idő és UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, valamint `uuidv4` és `uuidv7`.
- JSONB: a `->`, `->>`, `#>`, `#>>`, `@>`, `?` operátoroknak megfelelő függvények, a `sonic-rs` alapján.
- Matematika és hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` stb.
- Vektorok: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; a mikromag megegyezik a TiKV `VectorFloat32` típusával.
- A `i8`-tól `u128`-ig terjedő bővített egész típusok túlcsordulási és nullával osztási ellenőrzését az `anydb_int` végzi.

## TiKV-levezetés

- `ExactPushable`: olyan operátorok, amelyek szemantikája teljesen egyenértékű a TiKV-ével, többek között a háromértékű logika, az `IS NULL`, az egész- és rögzített hosszúságú bináris összehasonlítások, valamint a `vec_l2_norm` és a `vec_dims`.
- `GuardPushable`: csak akkor vezethető le, ha a végrehajtási réteg igazolja a feltételeket. A lebegőpontos operátoroknál az operandusok és az eredmény végesnek kell lennie; az egész osztásnál az osztó nem lehet nulla, a hányados pedig nem csoroghat túl; a vektortávolságoknál az `f32`-es összesítés nem csoroghat túl; a koszinusz-távolságnál a vektorok nem lehetnek zérusak; a `numeric`-nél a pontosság nem haladhatja meg a 38-at.
- `LocalOnly`: olyan operátorok és esetek, amelyekkel a TiKV-vel nem fenntartható konzisztencia, például lebegőpont egészre konvertálása, korlátlan vagy 38 bitet meghaladó `numeric`, reguláris `~`/`~*`, nem C-s rendezési szabályok, `JSONB` és `INET`, valamint olyan `Int128`/`Uint128`/`Uuid` literálok és ki nem cserélt paraméterek, amelyeket a TiPB fordító nem tud realizálni.

## Szemantika

- Háromértékű logika: az `AND` és az `OR` rövidzárlatos; a `NOT`, az `IS [NOT] DISTINCT FROM`, a `CASE`, a `COALESCE`, a `NULLIF` a PostgreSQL-szel megegyezik.
- Túlcsordulás esetén `22003`, nullával való osztás esetén `22012` hiba kerül visszaadásra.
- A parti szűrés csak azokat a sorokat tartja meg, amelyek eredménye `TRUE`; a meglévő kiválasztási vektorokkal bitenkénti metszetet képez.
