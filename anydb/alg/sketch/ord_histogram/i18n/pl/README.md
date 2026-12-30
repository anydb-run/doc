# Histogram uporządkowanych kluczy

`ord_histogram` obsługuje klucze, które można posortować. Jedno posortowanie pozwala uzyskać częstość występowania każdego klucza, jego oryginalną pozycję oraz współczynnik korelacji między pozycją a kolejnością kluczy; obsługuje również tworzenie histogramu o różnej liczbie przedziałów. Nadaje się do łańcuchów bajtów, liczb całkowitych oraz kluczy złożonych.

## Użycie

Te same klucze zawsze trafiają do tego samego przedziału. Nawet gdy hotspot przekracza docelową granicę podziału na przedziały, jego częstość jest w pełni zachowywana.

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## Metody estymacji

- `Ranked::new` sortuje według klucza; dla powtarzających się kluczy przyjmuje średnią rangę. W tym samym buforze kompresuje częstości i sumuje kowariancję w grupach. Dla próby pustej oraz wartości stałej współczynnik korelacji przyjmuje się konwencjonalnie jako jeden.
- `histogram` dostosowuje docelowy podział na podstawie liczby pozostałych wierszy i liczby przedziałów; każdy przedział zachowuje co najmniej jeden unikalny klucz. Każdy przedział zapisuje klucze na obu końcach wraz z ich częstościami, skumulowaną liczbę wierszy oraz liczbę unikalnych wartości w przedziale.
- `selectivity_eq` lokalizuje przedział za pomocą wyszukiwania binarnego. Częstości na granicach przedziału są dokładne; dla luk między przedziałami zwracane jest zero. Pozostałe klucze w przedziale korzystają ze średniej częstości po usunięciu dwóch wartości krańcowych, co może zawyżać estymację dla nieistniejących kluczy.
- `selectivity_range` rozróżnia przedziały otwarte i domknięte za pomocą `Bound`; problem rozwiązuje się dwoma wywołaniami wyszukiwania binarnego. Dla pełnych przedziałów oraz znanych punktów końcowych obliczenia opierają się na rzeczywistej liczbie wierszy. Gdy klucze mają jedynie porządek liniowy, nie można wywnioskować odległości wewnątrz przedziału; pojedyncza nieznana granica przyjmuje rangę środkową, a gdy dwie różne granice znajdują się w tym samym przedziale, estymację opiera się na oczekiwanej szerokości przy równomiernym rozkładzie. W przypadku rozkładu skośnego lub wąskich przedziałów należy zwiększyć liczbę przedziałów lub zachować dokładne zliczenia.

## Zużycie pamięci i złożoność

Sortowanie próby zajmuje czas O(n log n); po posortowaniu podział na przedziały przebiega liniowo względem liczby unikalnych kluczy. Histogram kopiuje jedynie klucze graniczne, a zapytania wykonuje się w czasie O(log b), gdzie b to liczba przedziałów. `into_counts` przekazuje bufor sortujący. `retain_frequent` najpierw dokonuje selekcji, a następnie sortowanie, zachowując prefiks według malejącej częstości, a dla kluczy o tej samej częstości — według rosnącej kolejności. Obie metody zachowują oryginalną pojemność; w przypadku długotrwałego przechowywania małych wyników można ją w razie potrzeby zmniejszyć.

## Zgromadzone częstości

Jeśli dysponuje się dodatnimi częstotliwościami całkowitymi dla kluczy uporządkowanych ściśle rosnąco, histogram można utworzyć bezpośrednio za pomocą `Histogram::from_counts`. Czas wykonania rośnie liniowo wraz z liczbą unikalnych kluczy; nie następuje rozszerzanie danych według wag. W przypadku nieuporządkowanego ciągu, powtarzających się kluczy, zerowych wag lub przepełnienia sumy całkowitej zwracane jest `None`.

`compact_counts` łączy w miejscu wagi sąsiadujących kluczy, przypisując je do największego klucza w danej grupie; nadaje się do ograniczania zużycia pamięci przy statystykach z określonym zakresem. Gdy pojemność jest większa niż jeden, zachowywane są najmniejszy i największy klucz, a łączna waga pozostaje niezmieniona. Wartością zwracaną jest maksymalny błąd skumulowanej liczby wierszy wprowadzony przez daną rundę łączenia. W przypadku wielokrotnych kompresji należy sumować górne granice błędów. Skompresowanych wag nie można używać jako dokładnych częstości pojedynczego klucza.
