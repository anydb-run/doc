# myers_dist

Biblioteka bitowo-równoległej odległości edycyjnej Myersa i strefowej ważonej odległości Levenshteina Ukkonena, obsługująca `no_std`, z wbudowanym odcinaniem wspólnego prefiksu i sufiksu opartym na [fearless_simd](https://crates.io/crates/fearless_simd).

Scenariusze jednostkowych kosztów korzystają z bitowo-równoległej ścieżki Myersa, scenariusze z nieujemnymi niestandardowymi wagami i obcinaniem progowym korzystają z asymetrycznego strefowego programowania dynamicznego Ukkonena, semantyka zgodna z PostgreSQL `levenshtein` i `levenshtein_less_equal`.

## Ocena wydajności

Środowisko testowe: Apple M2 Max, pomiar z profilem `bench` (optymalizacja przy pełnej linki), wszystkie ścieżki o zgodnych sumach kontrolnych.

- ASCII, długość 16: Myers 63,12 ns, skalarne programowanie dynamiczne 250,68 ns (×3,97)
- ASCII, długość 64: Myers 277,41 ns, skalarne programowanie dynamiczne 3581,13 ns (×12,91)
- ASCII, długość 128: Myers 857,79 ns, skalarne programowanie dynamiczne 18604,90 ns (×21,69)
- ASCII, długość 255: Myers 2176,60 ns, skalarne programowanie dynamiczne 69448,55 ns (×31,91)
- Unicode, długość 16: wycinek znaków 80,02 ns, łańcuch 122,71 ns, skalarne programowanie dynamiczne 337,07 ns (×4,21)
- Unicode, długość 64: wycinek znaków 369,12 ns, łańcuch 650,58 ns, skalarne programowanie dynamiczne 4393,22 ns (×11,90)
- Unicode, długość 128: wycinek znaków 1620,96 ns, łańcuch 1163,87 ns, skalarne programowanie dynamiczne 18795,30 ns (×11,60)
- Unicode, długość 255: wycinek znaków 3309,11 ns, łańcuch 4949,59 ns, skalarne programowanie dynamiczne 72872,69 ns (×22,02)
- Wspólny prefiks 256 bajtów (rozbieżność w pozycji 240): ścieżka wektorowa 6,69 ns, ścieżka skalarowa 95,93 ns (×14,33)

## Funkcje

- Wspólny prefiks i sufiks są najpierw odcinane przez SIMD, łańcuchy UTF-8 skracane po granicach znaków, co zmniejsza długość obliczeń podstawowych
- Jednostkowe koszty: algorytm Myersa (bitowo-równoległy) – krótkie wejścia idą ścieżką pojedynczego słowa, średnie używają wielosłowych bloków na stosie, bardzo długie (przy włączonym `alloc`) przechodzą na alokację w stercie
- Obsługa dowolnych nieujemnych wag wstawienia/usunięcia/zamiany oraz obcinania progowego, ograniczanie szerokości strefi rzeczywistym przesunięciem przekątnej, prawidłowa obsługa zerowych kosztów i wag asymetrycznych
- Czysto bezpieczna implementacja Rust, zero `unsafe`, przy wyłączonym `alloc` działa bez alokacji w zakresie stosu

## Przykład użycia

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Odległość edycyjna wycinka bajtów przy jednostkowych kosztach (Myers, bitowo-równoległy).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Długość wspólnego prefiksu i sufiksu (SIMD).
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Odległość edycyjna Unicode dla łańcuchów UTF-8.
  let d_uni = try_edit_str("prefiks_test_ABC_sufiks", "prefiks_test_ACDE_sufiks").expect("poprawny");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Ważona odległość Levenshteina zgodna z semantyką PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Odrzucanie ujemnych wag.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Opis interfejsu

- `Cost`: struktura nieujemnych wag operacji, zawiera pola `ins`, `del`, `sub` oraz `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: wyliczenie błędów, obejmuje `NegativeCost`, `InputTooLong`, `Overflow`, implementuje `Display` oraz `core::error::Error`
- `edit_bytes`: odległość edycyjna wycinka bajtów przy jednostkowych kosztach (wymaga włączenia funkcji `alloc`)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: odległość edycyjna przy jednostkowych kosztach z możliwością zwrócenia błędu, obsługuje wywołania `no_std` bez alokacji
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: dokładna ważona odległość edycyjna przy dowolnych nieujemnych wagach
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: ważona odległość edycyjna z obcinaniem progowym, zwraca `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: obliczenie długości najdłuższego wspólnego prefiksu i sufiksu bajtów na bazie instrukcji wektorowych
