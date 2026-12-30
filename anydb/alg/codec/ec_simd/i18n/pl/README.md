# ec_simd

Systemowe kody erazji Reed–Solomon dla pamięci obiektowej. Podczas zapisu zachowywane są oryginalne fragmenty danych, a generowane są fragmenty kontrolne. Gdy żądanie odczytu natrafia na niedostępny dysk, można odzyskać wyłącznie wymagany zakres bajtów. Naprawa w tle może uzupełnić wszystkie brakujące fragmenty za jednym razem.

## Użycie

Fragmenty należy przekazywać w kolejności: najpierw fragmenty danych, następnie fragmenty kontrolne. W przykładzie fragment danych `b` oraz fragment kontrolny `q` są niedostępne.

```rust
use ec_simd::{Codec, Result};

fn main() -> Result<()> {
  let codec = Codec::new(3, 2)?;
  let mut a = [0x11; 4096];
  let b = [0x22; 4096];
  let mut c = [0x44; 4096];
  let mut p = [0; 4096];
  let mut q = [0; 4096];
  codec.encode(&[&a, &b, &c], &mut [&mut p, &mut q])?;

  // Odczyt w trybie awaryjnym odzyskuje wyłącznie żądany zakres, pomijając brakujące fragmenty kontrolne.
  let mut out = [0; 512];
  let present = [true, false, true, true, false];
  codec.reconstruct_data(
    &mut [
      &mut a[512..1024],
      &mut out,
      &mut c[512..1024],
      &mut p[512..1024],
      &mut [],
    ],
    &present,
  )?;
  assert_eq!(out, b[512..1024]);

  // Naprawa w tle uzupełnia dwa fragmenty.
  let mut data = [0; 4096];
  let mut parity = [0; 4096];
  codec.reconstruct(
    &mut [&mut a, &mut data, &mut c, &mut p, &mut parity],
    &present,
  )?;
  assert_eq!(data, b);
  assert_eq!(parity, q);
  Ok(())
}
```

## Zapis i odczyt

- `Codec::new(k, p)` określa liczbę fragmentów danych i fragmentów kontrolnych; obie wartości muszą być dodatnie, a ich suma nie może przekraczać 255. Instancje można współdzielić między pasami.
- `encode` wymaga, aby wszystkie fragmenty miały tę samą długość. Jeśli na końcu brakuje danych do wypełnienia całego pasa, strona wywołująca powinna je uzupełnić i zapisać oryginalną długość.
- `reconstruct_data` służy do odczytu w trybie awaryjnym. Wszystkie dostępne fragmenty oraz docelowy bufor muszą obejmować ten sam zakres w obrębie fragmentu. Fragmenty, których nie odczytano lub których weryfikacja się nie powiodła, należy oznaczyć jako `false`. Brakujące fragmenty, których nie trzeba odzyskać, przekazuje się jako pusty wycinek; fragmenty kontrolne pozostają bez zmian.
- `reconstruct` służy do naprawy; dla wszystkich brakujących fragmentów należy dostarczyć bufor do zapisu o tej samej długości. Jeśli łączna liczba brakujących fragmentów przekracza `p`, oba interfejsy odzyskiwania zwracają `TooManyMissing`.

Kody erazji nie potrafią rozpoznać uszkodzonych fragmentów błędnie oznaczonych jako dostępne. Podczas odczytu najpierw weryfikuje się sumy kontrolne fragmentów; odczyt zakresu musi obejmować odpowiednie jednostki kontrolne.

## Format przechowywania

Stosuje się GF(2⁸) z wielomianem pierwotnym `0x11d`. Współrzędna kolumny danych `j` wynosi `z = p + j`, a współczynnik wiersza kontrolnego `i` to `z / (i XOR z)`; dzielenie odbywa się w ciele skończonym. Wiersze i kolumny numeruje się od zera.

Pierwszy fragment kontrolny jest wynikiem operacji XOR na wszystkich fragmentach danych. Ten format nie jest kompatybilny ze starymi, nienormalizowanymi fragmentami kontrolnymi. Metadane obiektu powinny zawierać informację o formacie kodowania, układzie fragmentów oraz rozmiarze pasa. Podczas migracji należy ponownie wygenerować fragmenty kontrolne na podstawie pełnych danych.

## Obciążenie obliczeniowe

Konstrukcja, kodowanie i odzyskiwanie nie wymagają alokacji na stercie. Ogólna ścieżka odzyskiwania wykorzystuje tablicę o stałym rozmiarze na stosie do przechowywania współrzędnych i wag, a współczynniki odzyskiwania oblicza bezpośrednio na podstawie pozycji brakujących fragmentów.

Każdy fragment jest przetwarzany w rozmiarze `L` bajtów; brakuje `d` fragmentów danych, a na wyjściu generowanych jest `r` fragmentów.

- Czas kodowania wynosi O(k + p + kpL).
- Czas odzyskiwania wynosi O(k + p + kd + krL). Gdy brakuje tylko jednego fragmentu danych, a pierwszy fragment kontrolny jest dostępny, jego odzyskanie wymaga jedynie operacji XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) zapewnia operacje wektorowe. Interfejsy niskiego poziomu `mul_slice`, `mul_add_slice` i `xor_slice` przetwarzają wyłącznie prefiksy o długości wspólnej części danych wejściowych i wyjściowych.
