# Histogram równych głębokości

`equi_depth` kompresuje próbki numeryczne do uporządkowanych przedziałów, służąc do szacowania gęstości pojedynczego punktu, udziału przedziału oraz statystyk łączenia fragmentów. Każdy przedział rejestruje górną granicę i liczebność; histogram osobno przechowuje wartość minimalną.

## Łączenie fragmentów

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## Wybór interfejsu

- `build` przyjmuje nieposortowane próbki, usuwa wartości nieskończone i sortuje je w miejscu. `from_sorted` wykorzystuje już posortowane rosnąco próbki składające się wyłącznie z wartości skończonych. Przedziały o tej samej górnej granicy są łączone, więc rzeczywista liczba przedziałów może być mniejsza od górnego limitu.
- `merge` porusza dwoma wskaźnikami zgodnie z kolejnością górnych granic. W obrębie przedziału szacuje skumulowaną liczebność na podstawie równomiernego rozkładu, a następnie oblicza różnice między sąsiednimi przedziałami. Czas łączenia rośnie liniowo wraz z liczbą przedziałów wejściowych; alokowana jest jedynie pamięć na wynik. Łączna liczba pozostaje bez zmian; ponowny podział na przedziały powoduje utratę precyzji, a kolejność łączenia może wpływać na rozkład.
- `selectivity_eq` lokalizuje za pomocą wyszukiwania binarnego przedział, w którym znajduje się dana wartość. Przedział odpowiadający pojedynczej wartości pasuje tylko do tego punktu; w przypadku wartości spoza zakresu wykorzystywana jest gęstość przedziału brzegowego. `selectivity_range` szacuje proporcję pokrycia przedziału domkniętego; brakująca strona oznacza, że przedział jest nieograniczony.
- Do odczytywania wartości minimalnej i przedziałów służą `lower()` oraz `bucket_li()`. Pusty histogram tworzy się za pomocą `Histogram::default()`. Podczas przywracania niepustego histogramu `restore` weryfikuje, czy górne granice są rosnące, czy liczebności są dodatnie oraz czy łączna ilość nie spowoduje przepełnienia.
