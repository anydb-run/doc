# Strumieniowe liczenie unikalnych wartości

`sampled_ndv` przyjmuje jednostajnie rozłożone 64-bitowe hashy i przechowuje próbki do górnego limitu pojemności. Nadaje się do statystyk shardingowych: liczba odwiedzających, klucze indeksu lub rodzaje zdarzeń.

## Użycie

Dwa podziały mają część wspólnych kluczy. Po scaleniu każdy hash jest liczony tylko raz.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Dokładność i scalanie

Przed pierwszym przekroczeniem pojemności wynik jest równy liczbie odrębnych hashy. Kolizje hash łączą różne klucze. Po przekroczeniu limitu stopniowo podnosi się wymóg kolejnych zer w bitach niższych, a kardynalność estymuje się mnożąc zachowaną liczbę przez odwrotność stopy próbkowania. Przy bardzo małej pojemności próbka może być pusta, a wynik zerowy. Nie należy wprowadzać bezpośrednio rosnących numerów.

Podziały współdzielą tę samą pojemność, kodowanie kluczy, algorytm hash i ziarno. `merge` przyjmuje ściślejszy warunek próbkowania, a następnie eliminuje duplikaty. Powtarzalne scalanie tej samej próbki nie powoduje podwójnego liczenia.

Stan zapisuje się za pomocą `mask()` i `sample()`, kolejność iteracji nie jest ustalona. `Sketch::restore` odrzuca nieneciągłe maski bitów niższych, zduplikowane hashy, hashy niespełniające warunku próbkowania oraz snapshoty przekraczające pojemność. Strona wzywająca ponosi odpowiedzialność za udokumentowanie algorytmu, ziarna i pojemności.
