# anydb_expr

Jádro čistě výpočetních skalárních výrazů pro anydb.

Výrazy se kompilují do plochého řezu `ExprIr`; tentýž IR zároveň pohání bezalokační vyhodnocování jednotlivých řádků i sloupcové mikrodávkové vyhodnocování založené na `fearless_simd`. Vestavěné funkce pokrývají běžné skalární funkce PostgreSQL 19, rozšířené celočíselné typy a JSONB.

Nezávisí na parseru, katalogu ani úložném enginu a lze jej spouštět offline bez připojení k databázi.

## Použití

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantní výraz: 2 + 3, přímo umístěný do čtecí sekce.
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

// Vyhodnocení jednotlivého řádku: hodnoty sloupců poskytuje kontext vyhodnocování.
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

// Sloupcové vyhodnocování: tentýž IR filtruje mikrodávku a aktualizuje vektor výběru.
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

## Funkcionality

Ve výchozím nastavení není povolena žádná dialektová funkcionality; kompilují se pouze dialektově nezávislá skalární jádra a sémantika PostgreSQL.

- `pg`: Sémantika PostgreSQL a rozhodování o propouštění.
- `mariadb`: Aritmetika MariaDB, `ENUM`/`SET`, `YEAR`, převody vektorového textu, JSON a modul `MATCH AGAINST`.
- `oracle`: Funkce specifické pro Oracle, včetně `NVL`, `DECODE`, `TO_CHAR`, dat a regulárních výrazů.

Každý nadřazený crate povoluje pouze dialekt, který skutečně vyhodnocuje; Valkey a sestavení řídicí roviny proto kompilují výrazy SQL dialektů pouze tehdy, když je to nutné.

## Rozhraní

- `ExprIr`, `ExprId`, `ExprNode`: Plochý strom výrazů, přičemž uzly a parametry jsou uloženy ve dvou řezích; podporuje konstanty `'static const` a skládání během kompilace.
- `EvalCtx`, `eval_row`: Vyhodnocení jednotlivého řádku pomocí iterativního provádění s pevnou zásobníkovou frame; aritmetika a porovnání nealokují paměť.
- `eval_batch`, `eval_batch_project`: Sloupcové mikrodávkové vyhodnocení; filtrování a projekce aritmetiky `int4` využívají SIMD a aktualizují `SelVec`; výsledek je shodný s vyhodnocením jednotlivého řádku.
- `can_cast`, `type_class`: Matice převodů během kompilace, rozlišující implicitní, přiřazovací a explicitní převody.
- `FuncId`, `FUNC_BY_NAME`: Registr vestavěných funkcí s dokonalým hashováním `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Rozhodování o sémantice propouštění do TiKV, memoizované podle společných podvýrazů `ExprIr`; složitost `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Statické typy sloupců a parametrů, přesnost `numeric` a pravidla sortování textu.

## Vestavěné funkce

- Řetězce: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; vyhledávání podřetězců je založeno na `memchr::memmem`.
- Regulární výrazy: Pouze uživatelské operátory regulárních výrazů a funkce `regexp_*` používají `regex` a `fancy-regex`.
- Čas a UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` a také `uuidv4`, `uuidv7`.
- JSONB: Funkce odpovídající `->`, `->>`, `#>`, `#>>`, `@>`, `?`, založené na `sonic-rs`.
- Matematika a hashování: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` a další.
- Vektory: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrojádra jsou kompatibilní s `VectorFloat32` v TiKV.
- Kontrola přetečení a dělení nulou pro rozšířené celočíselné typy od `i8` do `u128` je svěřena modulu `anydb_int`.

## Propouštění do TiKV

- `ExactPushable`: Operátory s logikou tří hodnot, `IS NULL`, celočíselnými a pevně délka binárními porovnáními, `vec_l2_norm` a `vec_dims` a další operátory, jejichž sémantika je zcela ekvivalentní.
- `GuardPushable`: Lze propustit až poté, co vrstva provádění ověří podmínky. Pro operátory s pohyblivou řádovou čárkou platí, že operandy i výsledek musí být konečné; pro celočíselné dělení musí být dělitel nenulový a podíl nesmí přetéct; pro vektorové vzdálenosti musí být součet `f32` bez přetečení; pro kosinovou vzdálenost navíc platí, že vektory nesmějí být nulové; pro `numeric` nesmí přesnost překročit 38.
- `LocalOnly`: Operátory, které nelze v TiKV konzistentně implementovat, například převod pohyblivé řádové čárky na celé číslo, neomezené nebo více než 38místné `numeric`, regulární výrazy `~`/`~*`, sortovací pravidla jiná než C, `JSONB` a `INET`, stejně jako literály `Int128`/`Uint128`/`Uuid` a nenahrazené parametry, které kompilátor TiPB nedokáže zpracovat.

## Sémantika

- Logika tří hodnot: `AND` a `OR` zkracují vyhodnocování; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` jsou konzistentní s PostgreSQL.
- Přetečení vrací `22003`, dělení nulou vrací `22012`.
- Filtrování v dávkovém režimu zachovává pouze řádky, jejichž výsledek je `TRUE`; existující vektor výběru se protnutí po bitech.
