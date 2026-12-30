# Estymacja częstotliwości w strumieniu

`freq_sketch` szacuje liczbę wystąpień kluczy bajtowych przy stałym zużyciu pamięci. Nie wymaga przechowywania oryginalnych kluczy, obsługuje jednorazowe zapisywanie liczby powtórzeń oraz łączenie różnych fragmentów o tej samej konfiguracji.

## Sposób użycia

Przykład pokazuje, jak zliczyć wystąpienia tego samego produktu w dwóch fragmentach.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Dobór parametrów

- `Sketch<W, D>` składa się z D wierszy, z których każdy zawiera W liczników bez znaku, co zajmuje 4 × W × D bajtów pamięci na liczniki. Szerokość wiersza musi być potęgą dwójki większą od jedności, a liczba wierszy musi być dodatnia. Suma indeksów wszystkich wierszy może zajmować maksymalnie 64 bity, a wymiary są sprawdzane w czasie kompilacji.
- `add` i `estimate` obliczają hasz klucza tylko raz. Każdy wiersz wykorzystuje niezachodzące na siebie segmenty bitów do wyboru pozycji, a zapytanie zwraca najmniejszą wartość spośród wszystkich wierszy. Kolizje haszujące mogą zawyżać wynik. Przy stałej liczbie wierszy zwiększenie ich szerokości zazwyczaj zmniejsza liczbę kolizji.
- `add_hash` i `estimate_hash` wykorzystują już obliczony, równomierny hasz. Kolejne numery nie mogą być bezpośrednio używane jako hasze. Wszystkie fragmenty, zapytania i aktualizacje muszą używać tego samego kodowania, algorytmu haszującego oraz ziarna.
- `merge` sumuje wartości według pozycji, a wagi tego samego klucza w poszczególnych fragmentach są ze sobą dodawane. Wielokrotne łączenie powoduje podwójne liczenie. Gdy wartość w pojedynczej pozycji osiągnie `u32::MAX`, przestaje rosnąć, a częstotliwości przekraczające tę wartość mogą być zaniżone. `total` niezależnie sumuje całkowitą wagę i przestaje rosnąć po osiągnięciu `u64::MAX`.

Aktualizacja i zapytanie odwiedzają po D pozycji, a łączenie przechodzi przez całą tabelę liczników.

## Zapisywanie i przywracanie

`write` dołącza do bufora bajtowego całkowitą wagę, szerokość licznika oraz liczbę grup. Każde osiem pozycji jest oznaczanych jednym bajtem, w którym wskazano niezerowe miejsca; zapisywane są tylko niezerowe wartości, a cała tabela jest kodowana w formacie little-endian przy użyciu od jednego do czterech bajtów, w zależności od wartości maksymalnej.

`read` odczytuje kompletny migawkowy obraz i weryfikuje jego długość oraz wagę każdego wiersza. Po nasyceniu liczników suma wierszy może być niższa od całkowitej wagi. Wywołujący jest odpowiedzialny za rejestrowanie granic migawek oraz zachowanie spójności liczby wierszy, ich szerokości, kodowania kluczy i algorytmu haszującego. Po przywróceniu można kontynuować aktualizacje i łączenie.
