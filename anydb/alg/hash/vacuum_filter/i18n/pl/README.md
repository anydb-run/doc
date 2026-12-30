# vacuum_filter

Dynamiczny filtr Vacuum Filter, obsługujący intensywne operacje zapisu, zapytań i usuwania, przeznaczony do środowisk `no_std` oraz przenośnego przetwarzania wektorowego.

Opiera się na adresowaniu Alternate Range oraz symetrycznym mapowaniu inwolucyjnym autorstwa Wanga i Zhou (VLDB), co przy zachowaniu lokalności umożliwia wysokie wykorzystanie slotów. Po przekroczeniu limitu łańcucha wypierania wszystkie zastąpienia są cofane w kolejności odwrotnej i zwracany jest błąd `Error::Full`, co gwarantuje, że zapisane klucze nie zostaną utracone.

Oferuje różne szerokości sygnatur: `Vf8` i `Vf16`, z których każda zawiera wbudowane jądro dopasowania wektorowych kubełków całkowicie wolne od `unsafe`; w środowisku `no_std` automatycznie stosowany jest bazowy backend docelowej platformy.

${ ./bench.md }

## Użycie

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Usuwa jeden klucz, pozostawiając pozostałe zapisane klucze nadal osiągalne.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Zapytania wsadowe ponownie wykorzystują wstępnie obliczone wartości haszujące i stosują przeplatane dopasowanie wektorowe.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 zmniejsza wskaźnik fałszywych trafień, a interfejs pozostaje symetryczny względem Vf8.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## Interfejs

`Vf8` i `Vf16` udostępniają symetryczny zestaw metod:

- `with_capacity(item_n)`: alokuje tablicę kubełków zgodnie z docelową pojemnością, automatycznie obsługując przypadki zerowej i minimalnej pojemności.
- `insert_hash(hash)` / `insert_key(key)`: zapisuje wstępnie obliczoną wartość haszującą lub oryginalny klucz; po przekroczeniu limitu wypierania następuje pełne cofnięcie i zwracany jest błąd `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: równolegle dopasowuje sloty sygnatur w kubełku głównym i zapasowym.
- `contains_batch(hash_li, out)`: wykonuje zapytania wsadowe na podstawie wspólnego prefiksu fragmentów wejściowego i wyjściowego.
- `delete_hash(hash)` / `delete_key(key)`: usuwa jedną pasującą kopię sygnatury i zwraca, czy usunięcie zakończyło się sukcesem.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: odczytują bieżący stan oraz koszt pamięci na przechowywanie sygnatur.
- `clear()`: czyści wszystkie sloty, zachowując alokowaną pamięć.

## Typy błędów

- `Error::Full`: osiągnięto limit wypierania, co uniemożliwia dalsze wstawianie; wszystkie operacje zostały cofnięte.
- `Error::CapacityOverflow`: obliczona pojemność przekracza zakres adresowalnej pamięci.

## Funkcjonalności i zależności

Domyślnie włączona jest funkcjonalność `std`, umożliwiając dynamiczne wybieranie instrukcji wektorowych w czasie wykonania; po wyłączeniu domyślnych funkcjonalności biblioteka zależy wyłącznie od `alloc`.

- [ihash](https://crates.io/crates/ihash): obliczanie haszy oryginalnych kluczy.
- [fearless_simd](https://crates.io/crates/fearless_simd): bezpieczne i przenośne dopasowanie wektorowe.
