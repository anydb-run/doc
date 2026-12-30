# Skanowanie granic rekordów między blokami

Znajduje kompletne rekordy w dowolnie podzielonym strumieniu bajtów. Skaner zachowuje stan początku pól, cytowania i ucieczek, nie przechowuje danych wejściowych i nie alokuje pamięci. Nadaje się do odczytywania tekstu rozdzielonego po blokach lub przesyłania zakodowanych rekordów wiersz po wierszu.

## Użycie

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` kolejno przyjmuje separator, cudzysłów i znak ucieczki. Cytowanie włączane jest wyłącznie przez cudzysłów na początku pola. Gdy cudzysłów i znak ucieczki są identyczne, dwa kolejne cudzysłowy oznaczają dosłowny cudzysłów. Poprawna interpretacja jest możliwa nawet wtedy, gdy te dwa bajty należą do różnych bloków danych. `Scanner::text` pomija jeden bajt po znaku ucieczki.

`feed` przyjmuje wyłącznie nieprzetworzoną część danych. Zwracana długość jest liczona od początku bieżącego wycinka i obejmuje końcowy znak nowej linii. Po osiągnięciu granicy stan jest automatycznie resetowany, a pozostały wycinek może być przekazany dalej. Zwrócenie `None` oznacza, że bieżący blok został wyczerpany; stan jest zachowywany przed przekazaniem następnego bloku. Aby porzucić bieżący rekord, należy wywołać `reset`.

`split` bezpośrednio odnosi się do rekordów w pełnym buforze, zachowując końcówki wierszy oraz ostatni fragment bez znaku nowej linii. Rozdziela jedynie granice. To parser wyższego poziomu decyduje, czy na końcu danych akceptować niedomknięte cudzysłowy i jak zgłaszać błędy w polach.
