# anydb_expr

Rdzeń czysto obliczeniowych wyrażeń skalarowych anydb.

Wyrażenia są kompilowane do płaskiej tablicy `ExprIr`; ten sam IR napędza zarówno jednorzędową ocenę bez alokacji, jak i kolumnową ocenę mikrobatchy opartą o `fearless_simd`. Wbudowane funkcje obejmują popularne skalary PostgreSQL 19, rozszerzone liczby całkowite oraz JSONB.

Nie zależy od parsera, katalogu ani silnika magazynowania i może działać offline bez połączenia z bazą danych.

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

// Redukcja stałych jest realizowana w czasie kompilacji.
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

// Ocena kolumnowa: ten sam IR filtruje mikrobatch i aktualizuje wektor selekcji.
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

Zobacz `examples/expr.rs`, aby sprawdzić kompletny przykład.

## Możliwości

Domyślnie nie są aktywne żadne możliwości dialektu; kompilowany jest jedynie niezależny od dialektu rdzeń skalarów i semantyka PostgreSQL.

- `pg`: semantyka PostgreSQL i determinacja pushdown.
- `mariadb`: arytmetyka MariaDB, `ENUM`/`SET`, `YEAR`, konwersja wektora na tekst, JSON oraz moduł `MATCH AGAINST`.
- `oracle`: funkcje specyficzne dla Oracle, w tym `NVL`, `DECODE`, `TO_CHAR`, gałęzie dat i wyrażeń regularnych.

Każdy crate upstream włącza wyłącznie te dialekty, które faktycznie ewaluuje; warianty kompilacji Valkey i control-plane nie kompilują więc wyrażeń dialekt SQL.

## Interfejsy

- `ExprIr`, `ExprId`, `ExprNode`: płaskie drzewo wyrażeń, w którym węzły i argumenty przechowywane są w dwóch osobnych wycinkach, z obsługą stałych `'static const` i redukcji w czasie kompilacji.
- `EvalCtx`, `eval_row`: ewaluacja pojedynczego wiersza wykonywana iteracyjnie na stałej ramce stosu; operacje arytmetyczne i porównania nie wykonują alokacji.
- `eval_batch`, `eval_batch_project`: kolumnowa ewaluacja mikro-batch; filtrowanie i projekcje arytmetyczne `int4` korzystają z SIMD, aktualizują `SelVec` i wyznaczają wyniki zgodne z ewaluacją pojedynczego wiersza.
- `can_cast`, `type_class`: macierz rzutowań w czasie kompilacji, różnicząca rzutowania implicytne, przypisania i jawne.
- `FuncId`, `FUNC_BY_NAME`: rejestr funkcji wbudowanych z użyciem doskonałego hashowania `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: określanie semantyki pushdown TiKV, memoizowane dla wspólnych podwyrażeń w `ExprIr` o złożoności `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statyczny typ, precyzja `numeric` i porządkowanie tekstu dla kolumn i parametrów.

## Funkcje wbudowane

- Ciągi znaków: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; wyszukiwanie podciągów opiera się na `memchr::memmem`.
- Wyrażenia regularne: wyłącznie zdefiniowane przez użytkownika operatory regex oraz funkcje `regexp_*` korzystają z `regex` i `fancy-regex`.
- Czas i UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, a także `uuidv4` i `uuidv7`.
- JSONB: funkcje odpowiadające `->`, `->>`, `#>`, `#>>`, `@>` oraz `?`, oparte o `sonic-rs`.
- Arytmetyka i hashowanie: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` i inne.
- Wektory: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrojądro jest zgodne z `VectorFloat32` TiKV.
- Kontrola przekroczeń i dzielenia przez zero dla rozszerzonych liczb całkowitych (`i8` – `u128`) jest delegowana do `anydb_int`.

## Pushdown TiKV

- `ExactPushable`: operatory, których semantyka jest w pełni zgodna z TiKV, w tym logika trójwartościowa, `IS NULL`, porównania liczb całkowitych i binarnych o stałej długości, `vec_l2_norm` oraz `vec_dims`.
- `GuardPushable`: można go przesunąć dopiero po tym, jak warstwa wykonawcza udowodni spełnienie wymaganych warunków. Operatory zmiennoprzecinkowe wymagają, aby operandy i wyniki były skończone; dzielenie całkowitoliczbowe wymaga niezerowego dzielnika oraz ilorazu, który nie powoduje przepełnienia; operatory odległości wektorowych wymagają, aby akumulacja `f32` nie powodowała przepełnienia; odległość kosinusowa dodatkowo wymaga niezerowych wektorów; typ `numeric` wymaga precyzji nieprzekraczającej 38 cyfr.
- `LocalOnly`: operatory, których nie da się utrzymać w spójności z TiKV, takie jak konwersja wartości zmiennoprzecinkowej na całkowitą, nieograniczone lub mające ponad 38 cyfr wartości typu `numeric`, wyrażenia regularne `~`/`~*`, sortowanie niezgodne z normą C, `JSONB` i `INET`, a także literały `Int128`/`Uint128`/`Uuid` oraz niezastąpione parametry, których kompilator TiPB nie jest w stanie wygenerować.

## Semantyka

- Logika trójwartościowa: operatory `AND` i `OR` stosują skrócone obliczanie; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` i `NULLIF` działają zgodnie z semantyką PostgreSQL.
- Przepełnienie zwraca `22003`; dzielenie przez zero zwraca `22012`.
- Filtrowanie wsadowe zachowuje tylko te wiersze, których wynik to `TRUE`; istniejący wektor selekcji jest przecinany bitowo.
