# anydb_expr

Az anydb kizárólag számító skaláris kifejezési magja.

A kifejezések egy lapos `ExprIr` szeletbe fordítók; ugyanaz az IR hajtja mind a nulla-allokációs egysoros, mind a `fearless_simd`-alapú oszlopos mikro-csomag értékelést. A beépített függvények a PostgreSQL 19 gyakori skalárjait, a bővített egész számokat és a JSONB-t fedik le.

Nincs függősége parserhez, katalógushoz vagy tárolómotorhoz, és adatbázis-kapcsolat nélkül is offline futtatható.

## Használat

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstans kifejezés: 2 + 3, közvetlenül az csak olvasható szegmensben található.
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

// A konstans-összevonás fordítási időben megtörténik.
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

// Oszlopos értékelés: ugyanaz az IR kiszűri egy mikro-csomagot, és frissíti a kiválasztási vektort.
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

Lásd a teljes példát az `examples/expr.rs` fájlban.

## Jellemzők

Alapértelmezés szerint nincs bekapcsolva egyetlen dialektusjellemző sem; csak a dialektusfüggetlen skaláris mag és a PostgreSQL-szemantika kerül fordításra.

- `pg`: PostgreSQL-szemantika és pushdown-határozás.
- `mariadb`: MariaDB-számtan, `ENUM`/`SET`, `YEAR`, vektoros szövegátalakítás, JSON, valamint a `MATCH AGAINST` modul.
- `oracle`: Oracle-specifikus függvények, köztük `NVL`, `DECODE`, `TO_CHAR`, valamint dátum- és reguláris kifejezési ágak.

Minden upstream crate csak azokat az SQL-dialektusokat engedélyezi, amelyeket ténylegesen értékel; ezért a Valkey- és a vezérlési síkhoz tartozó összeállítások nem fordítják le az SQL-dialektus-kifejezéseket.

## Felületek

- `ExprIr`, `ExprId`, `ExprNode`: lapos kifejezésfa, amelyben a csomópontokat és az argumentumokat két külön szegmensben tárolják, a `'static const` konstansok és a fordítási idejű behajthatás támogatásával.
- `EvalCtx`, `eval_row`: egysoros értékelés, amelyet iteratívan hajtanak végre rögzített veremkereten; a számtani műveletek és az összehasonlítások nem végeznek allokációt.
- `eval_batch`, `eval_batch_project`: oszlopos mikroparti értékelés; a szűrés és az `int4` számtani projektek SIMD-et használnak, frissítik a `SelVec`-et, és olyan eredményeket produkálnak, amelyek konzisztensek az egysoros értékeléssel.
- `can_cast`, `type_class`: fordítási idejű konverziós mátrix, amely megkülönbözteti az implicit, a hozzárendelési és az explicit konverziókat.
- `FuncId`, `FUNC_BY_NAME`: beépített függvénynyilvántartás `phf` tökéletes hasítással.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: a TiKV-lehajtás szemantikájának meghatározása, memoizálva az `ExprIr` közös rész-kifejezései felett, `O(V + E)` bonyolultsággal.
- `SchemaHint`, `ColumnHint`: oszlopok és paraméterek statikus típusa, `numeric` pontossága és szöveges rendezése.

## Beépített függvények

- Karakterláncok: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; a részkarakterlánc-keresést a `memchr::memmem` támasztja alá.
- Reguláris kifejezések: csak a felhasználó által definiált regex-operátorok és a `regexp_*` függvények használják a `regex` és a `fancy-regex` könyvtárakat.
- Idő és UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, valamint `uuidv4` és `uuidv7`.
- JSONB: a `->`, `->>`, `#>`, `#>>`, `@>` és a `?` operátoroknak megfelelő függvények, amelyeket a `sonic-rs` támaszt.
- Számtan és hasítás: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` és továbbiak.
- Vektorok: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; a mikromag konzisztens a TiKV `VectorFloat32`-jével.
- A kibővített egészekre (`i8`-tól `u128`-ig) vonatkozó túlcsordulás- és nullával való osztásellenőrzéseket az `anydb_int` könyvtárra bízzák.

## TiKV-lehajtás

- `ExactPushable`: olyan operátorok, amelyek szemantikája teljesen megegyezik a TiKV-ével, beleértve a háromértékű logikát, az `IS NULL`-t, az egész- és rögzített hosszúságú bináris összehasonlításokat, a `vec_l2_norm`-ot és a `vec_dims`-et.
- `GuardPushable`: csak akkor tolható ki, ha a futtatóréteg igazolja a szükséges feltételeket. A lebegőpontos operátorokhoz véges operandumok és eredmények szükségesek; az egész számmal végzett osztáshoz nem nulla osztó és túlcsordulást nem okozó hányados kell; a vektor-távolság-operátorokhoz az `f32`-felhalmozásnak nem szabad túlcsordulnia; a koszinusz-távolság emellett nem nulla vektorokat igényel; a `numeric` típus esetén a pontosság nem haladhatja meg a 38 jegyet.
- `LocalOnly`: olyan operátorok, amelyek nem tarthatók összhangban a TiKV-val, például a lebegőpontos egész számmá alakítás, a korlátlan vagy 38 jegynél hosszabb `numeric` értékek, a regex `~`/`~*`, a nem-C kollációk, a `JSONB` és az `INET`, valamint az `Int128`/`Uint128`/`Uuid` literálok és a TiPB-kompilátor által ki nem adható, fel nem váltott paraméterek.

## Szemantika

- Háromértékű logika: az `AND` és az `OR` rövidzárlatos; a `NOT`, az `IS [NOT] DISTINCT FROM`, a `CASE`, a `COALESCE` és a `NULLIF` a PostgreSQL szemantikáját követi.
- A túlcsordulás `22003`-at, a nullával történő osztás pedig `22012`-t eredményez.
- A kötegelt szűrés csak azokat a sorokat tartja meg, amelyek eredménye `TRUE`; a meglévő kiválasztási vektort bitenként metszi.
