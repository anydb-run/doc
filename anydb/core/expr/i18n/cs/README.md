# anydb_expr

Jádro skalárních výrazů pro čistě výpočetní zpracování v anydb.

Výrazy se kompilují do plochého řezu typu `ExprIr`; stejná IR řídí jak vyhodnocování jednotlivých řádků bez alokace paměti, tak sloupcové vyhodnocování mikrodávek založené na `fearless_simd`. Vestavěné funkce zahrnují běžné skalární funkce PostgreSQL 19, rozšířené celočíselné typy a JSONB.

Nemá žádnou závislost na parseru, katalogu ani úložném enginu a může běžet offline bez připojení k databázi.

## Použití

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantní výraz: 2 + 3, uložený přímo v segmentu určeném pouze ke čtení.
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

// Konstantní skládání je dokončeno již během kompilace.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Vyhodnocení jednotlivého řádku: hodnoty sloupců jsou poskytnuty kontextem vyhodnocování.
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

// Sloupcové vyhodnocení: stejná IR odfiltruje mikrodávkový soubor a aktualizuje vektor výběru.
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

Úplný příklad najdete v `examples/expr.rs`.

## Funkce

Ve výchozím nastavení nejsou povoleny žádné funkce specifické pro konkrétní jazyk; kompiluje se pouze jádro pro skalární výrazy nezávislé na jazyce a sémantika PostgreSQL.

- `pg`: Sémantika PostgreSQL a určování možnosti posunutí výrazů dolů.
- `mariadb`: Aritmetika MariaDB, typy `ENUM`/`SET`, `YEAR`, převod vektorového textu, JSON a modul `MATCH AGAINST`.
- `oracle`: Funkce specifické pro Oracle, včetně `NVL`, `DECODE`, `TO_CHAR`, větví pro data a regulární výrazy.

Každý nadřazený crate povoluje pouze ty dialekty, které skutečně vyhodnocuje; sestavení Valkey a řídicí roviny proto nekomponují výrazy SQL dialektů.

## Rozhraní

- `ExprIr`, `ExprId`, `ExprNode`: plochý strom výrazů, kde jsou uzly a argumenty uloženy ve dvou samostatných řezech, podporující konstanty typu `'static const` a skládání v době kompilace.
- `EvalCtx`, `eval_row`: vyhodnocování jednoho řádku prováděné iterativně na pevném zásobníkovém rámci; aritmetické operace a porovnání nevykonávají žádné alokace.
- `eval_batch`, `eval_batch_project`: sloupcové mikrodávkové vyhodnocování; filtrování a aritmetické projekce typu `int4` využívají SIMD, aktualizují `SelVec` a produkují výsledky konzistentní s vyhodnocováním jednoho řádku.
- `can_cast`, `type_class`: matice převodů v době kompilace rozlišující implicitní, přiřazovací a explicitní převody.
- `FuncId`, `FUNC_BY_NAME`: vestavěný registr funkcí využívající dokonalé hashování `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: určování sémantiky posouvání do TiKV, memoizované nad společnými podvýrazy v `ExprIr` s komplexitou `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statický typ, přesnost `numeric` a textová kolace pro sloupce a parametry.

## Vestavěné funkce

- Řetězce: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; vyhledávání podřetězců využívá `memchr::memmem`.
- Regulární výrazy: pouze uživatelsky definované operátory regulárních výrazů a funkce `regexp_*` využívají `regex` a `fancy-regex`.
- Čas a UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, stejně jako `uuidv4` a `uuidv7`.
- JSONB: funkce odpovídající `->`, `->>`, `#>`, `#>>`, `@>` a `?`, založené na `sonic-rs`.
- Matematika a hashování: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` a další.
- Vektory: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokernel je konzistentní s `VectorFloat32` v TiKV.
- Kontrola přetečení a dělení nulou pro rozšířené celé číslice (`i8` až `u128`) je přenechána modulu `anydb_int`.

## Posouvání do TiKV

- `ExactPushable`: operátory, jejichž sémantika je zcela ekvivalentní TiKV, včetně tříhodnotové logiky, `IS NULL`, porovnání celých čísel a binárních dat pevné délky, `vec_l2_norm` a `vec_dims`.
- `GuardPushable`: lze posunout pouze poté, co vrstva provádění ověří požadované podmínky. Operátory s pohyblivou řádovou čárkou vyžadují, aby operandy i výsledky byly konečné; celočíselné dělení vyžaduje nenulový dělitel a podíl, který nepřeteče; operátory vektorové vzdálenosti vyžadují, aby akumulace `f32` nepřetekla; kosinová vzdálenost navíc vyžaduje nenulové vektory; `numeric` vyžaduje přesnost nepřesahující 38 číslic.
- `LocalOnly`: operátory, které nelze udržet v konzistenci s TiKV, například převod čísla s pohyblivou řádovou čárkou na celé číslo, neomezené nebo >38místné hodnoty `numeric`, regulární výrazy `~`/`~*`, kolekce jiné než C, `JSONB` a `INET`, stejně jako literály `Int128`/`Uint128`/`Uuid` a nenahrazené parametry, které kompilátor TiPB nedokáže vygenerovat.

## Sémantika

- Třihodnotová logika: `AND` a `OR` používají zkrácené vyhodnocování; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` a `NULLIF` se řídí sémantikou PostgreSQL.
- Přetečení vrací `22003`; dělení nulou vrací `22012`.
- Dávkové filtrování zachovává pouze řádky, jejichž výsledek je `TRUE`; s existujícím vektorem výběru se provede bitová konjunkce.
