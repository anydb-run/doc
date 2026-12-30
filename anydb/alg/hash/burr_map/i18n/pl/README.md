# burr_map

Implementacja Bumped Ribbon Retrieval (BuRR) dla statycznych mapowań klucz-wartość typu tylko-do-odczytu, obsługująca przechowywanie wartości o dowolnej szerokości bitowej (od 1 do 64 bitów), zużycie pamięci bliskie dolnej granicy teorii informacji, widoki zero-copy bez wymogów wyrównania oraz zapytania wektorowe iloczynu skalarnego w GF(2) w pasmach, oparte na `fearless_simd`.

${ ./bench.md }

## Funkcje

- Implementacja w czystym `no_std` + `alloc`, bez kodu `unsafe`
- Wykorzystanie wielopoziomowych systemów liniowych w pasmach oraz progów przepełnienia dla koszyków (bump threshold); ostatnie elementy trafiają do uporządkowanej strefy precyzyjnego wycofania, co zapewnia pomyślne utworzenie zbioru unikalnych kluczy
- Wartości zapisywane są automatycznie przycinane maską odpowiadającą ich szerokości bitowej; w przypadku zapytania o nieistniejący klucz zwracana jest dowolna wartość o tej samej szerokości bitowej
- Ścisły format serializacji z numerem wersji; podczas deserializacji weryfikowane są sygnatura, wersja, szerokość bitowa, układ, bity wypełniające oraz nadmiar końcowy, co umożliwia zero-copy pożyczanie danych z dowolnie wyrównanych fragmentów bajtów
- Dla popularnych szerokości bitowych zgodnych z wyrównaniem bajtów (8, 16, 32 i 64 bity) oferowane są bezrozgałęzione iloczyny skalarne SIMD oraz czterokrotnie zinterpolowane zapytania wsadowe; w środowisku `no_std` przełączanie na poziom wektorów bazowych sprawdzanych w czasie kompilacji

## Przykład użycia

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Utwórz statyczne mapowanie tylko-do-odczytu o szerokości wartości 8 bitów
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Po serializacji bezpośrednio pożycz widok zero-copy do wykonywania zapytań
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Opis interfejsu

### BurrMap

- `from_pairs`: Tworzy mapowanie na podstawie pary `(hash, val)` z preobliczonymi haszami; odrzuca duplikaty haszy oraz szerokości bitowe spoza zakresu
- `from_key_vals`: Tworzy mapowanie po zahaszowaniu kluczy bajtowych za pomocą `ihash::hash64`
- `get_hash` / `get_key`: Zapytanie o pojedynczy klucz
- `get_batch`: Wsadowe zapytanie haszujące, zapisujące wspólny prefiks fragmentów wejściowego i wyjściowego
- `len` / `is_empty` / `bits`: Zwraca liczbę kluczy, informację o pustej mapie oraz szerokość bitową wartości
- `bytes` / `overhead_ratio`: Zwraca całkowitą liczbę bajtów w serializacji oraz stosunek dodatkowego zużycia pamięci do idealnej dolnej granicy
- `to_bytes` / `from_bytes`: Kodowanie i deserializacja w formacie binarnym ze ścisłą weryfikacją
- `as_ref`: Pożycza dane jako widok zero-copy `BurrMapRef`

### BurrMapRef

- `from_bytes`: Weryfikuje dane bez alokacji na stercie i pożycza fragment bajtów, bez wymogów wyrównania
- `get_hash` / `get_key` / `get_batch`: Interfejsy zapytań zgodne z `BurrMap`
- `len` / `is_empty` / `bits`: Zwraca liczbę kluczy, informację o pustej mapie oraz szerokość bitową wartości

### Error

- `DuplicateKey`: Wejściowe dane zawierają duplikat haszu klucza
- `InvalidBits`: Szerokość bitowa wartości nie mieści się w zakresie `1..=64`
- `InvalidFormat`: Sygnatura, wersja, flagi rezerwowe, bity wypełniające lub bajty końcowe są nieprawidłowe
- `Truncated`: Bufor wejściowy kończy się przedwcześnie
- `InvalidLayout`: Naruszone zostały ograniczenia nagłówka, parametrów warstw lub strefy wycofania

## Zależności

- [ihash](https://crates.io/crates/ihash): Deterministyczny, szybki, nieszyfrujący hasz 64-bitowy
- [fearless_simd](https://crates.io/crates/fearless_simd): Platformowa abstrakcja SIMD bez użycia `unsafe`
