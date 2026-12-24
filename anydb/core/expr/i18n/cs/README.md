# anydb_expr

Jádro skalárních výrazů pro čistě výpočetní zpracování v anydb.

Výraz je zkompilován do plochého řezu typu `ExprIr`; stejná mezipředstava řídí jak vyhodnocování jednotlivých řádků bez alokace, tak sloupcové vyhodnocování mikrodávek založené na `fearless_simd`. Vestavěné funkce zahrnují běžné skalární funkce PostgreSQL 19, rozšířené celočíselné typy a JSONB.

Není závislý na parseru, katalogu ani úložném enginu a může běžet offline bez připojení k databázi.

## Použití

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantní výraz: 2 + 3, přímo uložený ve čtecí oblasti.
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

// Konstantní skládání probíhá během kompilace.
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

// Sloupcové vyhodnocování: stejná mezipředstava filtruje mikrodávky a aktualizuje vektor výběru.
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

Ve výchozím nastavení není povolena žádná specifika pro konkrétní jazyk; kompilují se pouze skalární jádra nezávislá na jazyku a sémantika PostgreSQL.

- `pg`: Sémantika PostgreSQL a rozhodování o posouvání dolů.
- `mariadb`: Aritmetika MariaDB, `ENUM`/`SET`, `YEAR`, převody vektorového textu, JSON a modul `MATCH AGAINST`.
- `oracle`: Funkce specifické pro Oracle, včetně `NVL`, `DECODE`, `TO_CHAR`, dat a větví regulárních výrazů.

Každý nadřazený crate povoluje pouze jazyk, který skutečně vyhodnocuje; proto se při sestavování Valkey a řídicí roviny výrazy SQL specifické pro jazyk nekompilují.

## Rozhraní

- `ExprIr`, `ExprId`, `ExprNode`: Plochý strom výrazů, v němž jsou uzly a parametry uloženy ve dvou samostatných řezech; podporuje konstanty `'static const` a skládání během kompilace.
- `EvalCtx`, `eval_row`: Jednořádkové vyhodnocování prováděné iterativně na pevném zásobníkovém rámci; aritmetické a porovnávací operace nealokují paměť.
- `eval_batch`, `eval_batch_project`: Sloupcové vyhodnocování mikrodávek; filtrování a projekce aritmetiky `int4` využívají SIMD, aktualizují `SelVec` a vytvářejí výsledky konzistentní s jednořádkovým vyhodnocováním.
- `can_cast`, `type_class`: Kompilační matice převodů, která rozlišuje implicitní převody, převody přiřazení a explicitní převody.
- `FuncId`, `FUNC_BY_NAME`: Registr vestavěných funkcí využívající dokonalé hashování `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Rozhodovače sémantiky posouvání dolů pro TiKV, které memoizují společné podvýrazy v `ExprIr` s časovou složitostí `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Statické typy sloupců a parametrů, přesnost `numeric` a pravidla sortování textu.

## Vestavěné funkce

- Řetězce: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; vyhledávání podřetězců využívá `memchr::memmem`.
- Regulární výrazy: Pouze uživatelsky definované operátory regex a funkce `regexp_*` využívají `regex` a `fancy-regex`.
- Čas a UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` a také `uuidv4` a `uuidv7`.
- JSONB: Funkce odpovídající `->`, `->>`, `#>`, `#>>`, `@>` a `?`, podporované knihovnou `sonic-rs`.
- Matematika a hashování: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` a další.
- Vektory: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrojádro je konzistentní s `VectorFloat32` v TiKV.
- Kontrola přetečení a dělení nulou pro rozšířené celočíselné typy (`i8` až `u128`) je svěřena knihovně `anydb_int`.

## Posouvání do TiKV

- `ExactPushable`: Operátory, jejichž sémantika je zcela ekvivalentní TiKV, včetně tříhodnotové logiky, `IS NULL`, porovnávání celočísel a binárních dat pevné délky, `vec_l2_norm` a `vec_dims`.
- `GuardPushable`: Lze posunout dolů pouze poté, co se na úrovni provádění prokáže splnění požadovaných podmínek. Operátory s pohyblivou řádovou čárkou vyžadují, aby byly operandy i výsledek konečné; celočíselné dělení vyžaduje, aby dělitel nebyl nulový a podíl nepřetekl; operátory vektorových vzdáleností vyžadují, aby sčítání `f32` nepřetékalo; kosinová vzdálenost navíc vyžaduje, aby vektor nebyl nulový; `numeric` vyžaduje, aby přesnost nepřesáhla 38 míst.
- `LocalOnly`: Operátory, jejichž sémantiku nelze konzistentně zachovat s TiKV, například převod čísel s pohyblivou řádovou čárkou na celočísla, hodnoty `numeric` s neomezenou přesností nebo přesahující 38 míst, regulární výrazy `~`/`~*`, sortovací pravidla jiná než C, `JSONB` a `INET` a také literály `Int128`/`Uint128`/`Uuid` a nenahrazené parametry, které kompilátor TiPB nedokáže vytvořit.

## Sémantika

- Tříchodová logika: `AND` a `OR` podporují zkrácené vyhodnocování; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` a `NULLIF` se řídí sémantikou PostgreSQL.
- Přetečení vrací `22003`; dělení nulou vrací `22012`.
- Hromadné filtrování ponechává pouze řádky, jejichž výsledek je `TRUE`; na stávající vektor výběru se aplikuje bitová operace AND.
