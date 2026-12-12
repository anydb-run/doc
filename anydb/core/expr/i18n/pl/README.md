# anydb_expr

Rdzeń czysto obliczeniowych wyrażeń skalarnych w anydb.

Wyrażenia są kompilowane do płaskiego wycinka `ExprIr`; ten sam IR napędza jednocześnie jednowierszowe obliczenia bez alokacji oraz kolumnowe mikrobatchowe obliczenia oparte na `fearless_simd`. Funkcje wbudowane obejmują popularne funkcje skalarne PostgreSQL 19, rozszerzone typy całkowitoliczbowe oraz JSONB.

Nie zależy od parsera, katalogu ani silnika przechowywania, co pozwala na pracę offline bez połączenia z bazą danych.

## Użycie

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Wyrażenie stałe: 2 + 3, bezpośrednio osadzane w segmencie tylko do odczytu.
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

// Redukcja stałych odbywa się w czasie kompilacji.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Obliczenia jednowierszowe: wartości kolumn są dostarczane przez kontekst ewaluacji.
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

// Obliczenia kolumnowe: ten sam IR filtruje mikrobatche i aktualizuje wektor selekcji.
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

## Funkcjonalności

Domyślnie nie włączono żadnych funkcjonalności dialektów; kompilowane są jedynie niezależne od dialektu rdzenie skalarne oraz semantyka PostgreSQL.

- `pg`: Semantyka PostgreSQL oraz sprawdzanie możliwości pushdownu.
- `mariadb`: Arytmetyka MariaDB, `ENUM`/`SET`, `YEAR`, konwersje tekstowe wektorów, JSON oraz moduł `MATCH AGAINST`.
- `oracle`: Funkcje specyficzne dla Oracle, w tym `NVL`, `DECODE`, `TO_CHAR`, obsługa dat oraz wyrażenia regularne.

Każdy crate wyższego poziomu włącza tylko te dialekty, których faktycznie używa do obliczeń, dlatego Valkey i komponenty warstwy kontrolnej nie kompilują wyrażeń dialektów SQL.

## Interfejsy

- `ExprIr`, `ExprId`, `ExprNode`: Płaskie drzewo wyrażeń, w którym węzły i argumenty są przechowywane w dwóch osobnych wycinkach; obsługuje stałe `'static const` oraz redukcję w czasie kompilacji.
- `EvalCtx`, `eval_row`: Obliczenia jednowierszowe, wykonywane iteracyjnie przy użyciu stałej ramki stosu; operacje arytmetyczne i porównawcze nie wymagają alokacji.
- `eval_batch`, `eval_batch_project`: Kolumnowe mikrobatchowe obliczenia; filtrowanie oraz rzutowanie arytmetyczne `int4` wykorzystują SIMD, aktualizując `SelVec`; wyniki są zgodne z obliczeniami jednowierszowymi.
- `can_cast`, `type_class`: Macierz konwersji w czasie kompilacji, rozróżniająca konwersje domyślne, przypisania i jawne.
- `FuncId`, `FUNC_BY_NAME`: Rejestr funkcji wbudowanych z idealnym haszowaniem `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Sprawdzanie semantyki pushdownu w TiKV, z memoizacją wspólnych podwyrażeń `ExprIr`; złożoność wynosi `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Statyczne typy kolumn i parametrów, precyzja `numeric` oraz reguły sortowania tekstów.

## Funkcje wbudowane

- Stringi: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; wyszukiwanie podciągów opiera się na `memchr::memmem`.
- Wyrażenia regularne: tylko niestandardowe operatory regex oraz funkcje `regexp_*` wykorzystują `regex` i `fancy-regex`.
- Czas i UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, a także `uuidv4` i `uuidv7`.
- JSONB: Funkcje odpowiadające operatorom `->`, `->>`, `#>`, `#>>`, `@>`, `?`, oparte na `sonic-rs`.
- Matematyka i haszowanie: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` i inne.
- Wektory: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrojądra są zgodne z `VectorFloat32` w TiKV.
- Sprawdzanie przepełnienia i dzielenia przez zero dla rozszerzonych typów całkowitoliczbowych od `i8` do `u128` jest delegowane do `anydb_int`.

## Pushdown w TiKV

- `ExactPushable`: Operatory o semantyce w pełni równoważnej w TiKV, w tym logika trójwartościowa, `IS NULL`, porównania liczb całkowitych i binarnych o stałej długości, `vec_l2_norm` oraz `vec_dims`.
- `GuardPushable`: Mogą być przesunięte do TiKV dopiero po udowodnieniu warunków na poziomie warstwy wykonawczej. Operatory zmiennoprzecinkowe wymagają, aby operandy i wynik były skończone; dzielenie całkowitoliczbowe wymaga, aby dzielnik nie był zerowy, a iloraz nie przepełniał się; odległości wektorowe wymagają, aby sumowanie `f32` nie przepełniało się; odległość kosinusowa wymaga ponadto, aby wektory były niezerowe; typ `numeric` wymaga, aby precyzja nie przekraczała 38.
- `LocalOnly`: Operatory, których nie da się zsynchronizować z TiKV, takie jak konwersja liczb zmiennoprzecinkowych na całkowite, `numeric` o nieograniczonej precyzji lub powyżej 38 cyfr, `~`/`~*` w wyrażeniach regularnych, reguły sortowania inne niż C, `JSONB` i `INET`, a także literały `Int128`/`Uint128`/`Uuid` i nienastąpione parametry, których kompilator TiPB nie jest w stanie zrealizować.

## Semantyka

- Logika trójwartościowa: `AND` i `OR` działają z krótkim zamknięciem; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` są zgodne z PostgreSQL.
- Przepełnienie zwraca kod `22003`, a dzielenie przez zero — `22012`.
- Filtracja w trybie batch zachowuje tylko wiersze o wyniku `TRUE`; istniejące wektory selekcji są łączone operacją bitowej koniunkcji.
