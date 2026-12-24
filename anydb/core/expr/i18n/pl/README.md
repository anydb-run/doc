# anydb_expr

Rdzeń czysto obliczeniowych wyrażeń skalarowych anydb.

Wyrażenia są kompilowane do płaskiego wycinka typu `ExprIr`; ta sama reprezentacja pośrednia napędza zarówno jednowierszowe obliczenia bez alokacji, jak i kolumnowe obliczenia w mikrogrupach oparte na `fearless_simd`. Funkcje wbudowane obejmują typowe skalary PostgreSQL 19, rozszerzone typy całkowitoliczbowe oraz JSONB.

Nie zależy od parsera, katalogu ani silnika przechowalni, więc może działać w trybie offline bez połączenia z bazą danych.

## Użycie

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Wyrażenie stałe: 2 + 3, przechowywane bezpośrednio w segmencie tylko do odczytu.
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

// Składanie stałych odbywa się w czasie kompilacji.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Jednorzędowa ocena: wartości kolumn dostarczane są przez kontekst oceny.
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

// Obliczenia kolumnowe: ta sama reprezentacja pośrednia filtruje mikrogrupy i aktualizuje wektory selekcji.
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

Pełny przykład znajduje się w `examples/expr.rs`.

## Możliwości

Domyślnie nie włączono żadnych cech dialektów; kompilowane są jedynie niezależne od dialektu jądra skalarne oraz semantyka PostgreSQL.

- `pg`: semantyka PostgreSQL oraz sprawdzanie możliwości propagacji.
- `mariadb`: arytmetyka MariaDB, `ENUM`/`SET`, `YEAR`, konwersje tekstowe wektorów, JSON oraz moduł `MATCH AGAINST`.
- `oracle`: funkcje specyficzne dla Oracle, w tym `NVL`, `DECODE`, `TO_CHAR`, a także gałęzie dat i wyrażeń regularnych.

Każdy crate nadrzędny włącza tylko ten dialekt, którego faktycznie używa do obliczeń; dlatego kompilacje Valkey i płaszczyzny sterującej nie kompilują wyrażeń dialektów SQL.

## Interfejsy

- `ExprIr`, `ExprId`, `ExprNode`: płaskie drzewo wyrażeń, w którym węzły i argumenty są przechowywane w dwóch oddzielnych wycinkach, obsługujące stałe `'static const` oraz składanie w czasie kompilacji.
- `EvalCtx`, `eval_row`: jednowierszowe obliczenia wykonywane iteracyjnie na stałej ramce stosu; operacje arytmetyczne i porównawcze nie alokują pamięci.
- `eval_batch`, `eval_batch_project`: kolumnowe obliczenia w mikrogrupach; filtrowanie i rzutowanie arytmetyki `int4` wykorzystują SIMD, aktualizują `SelVec` i generują wyniki zgodne z jednowierszowymi obliczeniami.
- `can_cast`, `type_class`: macierz konwersji w czasie kompilacji, służąca do rozróżniania konwersji domyślnych, przypisania i jawnych.
- `FuncId`, `FUNC_BY_NAME`: rejestr funkcji wbudowanych wykorzystujący idealne haszowanie `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: sprawdzacze semantyki propagacji do TiKV, memoizujące wspólne podwyrażenia w `ExprIr` ze złożonością `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statyczne typy kolumn i parametrów, precyzja `numeric` oraz reguły sortowania tekstu.

## Funkcje wbudowane

- Stringi: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; wyszukiwanie podciągów jest obsługiwane przez `memchr::memmem`.
- Wyrażenia regularne: tylko zdefiniowane przez użytkownika operatory regex oraz funkcje `regexp_*` wykorzystują `regex` i `fancy-regex`.
- Czas i UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, a także `uuidv4` i `uuidv7`.
- JSONB: funkcje odpowiadające `->`, `->>`, `#>`, `#>>`, `@>` i `?`, obsługiwane przez `sonic-rs`.
- Matematyka i haszowanie: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` i inne.
- Wektory: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrojądro jest zgodne z `VectorFloat32` w TiKV.
- Sprawdzanie przepełnienia i dzielenia przez zero dla rozszerzonych typów całkowitoliczbowych (od `i8` do `u128`) jest delegowane do `anydb_int`.

## Pushdown TiKV

- `ExactPushable`: operatory o semantyce w pełni równoważnej TiKV, w tym logika trójwartościowa, `IS NULL`, porównania liczb całkowitych i binarnych o stałej długości, `vec_l2_norm` oraz `vec_dims`.
- `GuardPushable`: mogą być propagowane dopiero po udowodnieniu na poziomie wykonania, że spełnione są wymagane warunki. Operatory zmiennoprzecinkowe wymagają, aby operandy i wynik były skończone; dzielenie całkowitoliczbowe wymaga, aby dzielnik nie był zerowy, a iloraz nie przepełniał się; operatory odległości wektorowych wymagają, aby akumulacja `f32` nie przepełniała się; odległość kosinusowa wymaga również, aby wektor nie był zerowy; `numeric` wymaga, aby precyzja nie przekraczała 38 cyfr.
- `LocalOnly`: operatory, których semantyki nie da się zachować zgodnej z TiKV, takie jak konwersja liczb zmiennoprzecinkowych na całkowite, wartości `numeric` o nieograniczonej precyzji lub przekraczającej 38 cyfr, operatory wyrażeń regularnych `~`/`~*`, reguły sortowania inne niż C, `JSONB` i `INET`, a także literały `Int128`/`Uint128`/`Uuid` i niezastąpione parametry, których kompilator TiPB nie jest w stanie wygenerować.

## Semantyka

- Logika trójwartościowa: `AND` i `OR` obsługują skracanie obliczeń; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` i `NULLIF` są zgodne z semantyką PostgreSQL.
- Przepełnienie zwraca `22003`; dzielenie przez zero zwraca `22012`.
- Filtracja wsadowa zachowuje tylko wiersze, których wynik to `TRUE`; istniejące wektory selekcji są łączone operacją bitowego AND.
