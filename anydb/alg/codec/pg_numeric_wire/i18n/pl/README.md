# Kodowanie i dekodowanie liczb dziesiętnych w formacie binarnym

Konwersja między binarnym formatem numerycznym PostgreSQL a współczynnikami dziesiętnymi. Pola są tylko do odczytu; prefiksy długości obsługuje strona wywołująca. Typowe współczynniki całkowite są grupowane bezpośrednio na stosie; podczas dekodowania wykorzystywane są dane wejściowe, a ciąg dziesiętny jest tworzony tylko w przypadku przekroczenia zakresu liczb całkowitych.

Ten pakiet obsługuje typ `NUMERIC`. Daty, czasy i interwały są obsługiwane przez [pg_temporal_wire](../../../pg_temporal_wire) w tym samym obszarze roboczym. Konwersje typów bazodanowych oraz mapowanie błędów protokołu pozostają w `db/pg/proto`.

## Użycie

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

Aby uzyskać rzeczywistą wartość, współczynnik należy pomnożyć przez dziesięć podniesione do ujemnej potęgi skali. `write_i128` przyjmuje nieujemną skalę, natomiast `write_coefficient` przyjmuje dziesiętny ciąg znaków reprezentujący liczbę całkowitą z opcjonalnym znakiem plus lub minus i obsługuje również ujemne skale. `Special::write` zapisuje wartości niebędące liczbami lub dodatnią i ujemną nieskończoność. Zapisy są dołączane do istniejącego bufora; w przypadku nieprawidłowych parametrów jego zawartość pozostaje bez zmian.

`Numeric::decode` weryfikuje cały fragment danych i zwraca współczynik całkowity oraz skalę, precyzyjny tekst dziesiętny lub wartość specjalną. Wyświetlana skala może wynosić maksymalnie 16383; waga jest reprezentowana jako znakowana liczba całkowita krótkiego typu, a liczba grup — jako bezznakowa liczba całkowita krótkiego typu. Nadmiarowe bajty, nieprawidłowe grupy oraz niezerowe cyfry przekraczające precyzję wyświetlania powodują błąd.
