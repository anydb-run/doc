# phonetic_code

Pustaka algoritma pengekodan fonetik klasik `no_std` tanpa kebergantungan luaran, dengan peraturan dan urutan output yang selaras sepenuhnya dengan `contrib/fuzzystrmatch` PostgreSQL, termasuk Soundex, Metaphone kod tunggal, Double Metaphone, dan kod fonetik enam bait Daitch-Mokotoff.

- [Ciri-ciri](#Ciri-ciri)
- [Contoh penggunaan](#Contoh-penggunaan)
- [Penerangan antara muka](#Penerangan-antara-muka)

## Ciri-ciri

- Tiada kebergantungan luaran, tiada kod `unsafe`, hanya memerlukan `core` dan `alloc`
- `soundex` mengembalikan pengekodan empat bait; apabila tiada huruf ASCII, ia mengembalikan empat bait sifar, dengan kelakuan yang selaras dengan PostgreSQL
- `soundex_difference` mengira bilangan bit yang sama antara dua pengekodan Soundex (`0..=4`)
- `metaphone` mengesahkan dengan ketat had 255 bait untuk input dan output, lalu mengembalikan ralat melalui `PhoneticErr`
- `double_metaphone` menyahkod `Ç`/`ç` dan `Ñ`/`ñ` mengikut aksara UTF-8 serta menghapuskan perlanggaran bait utama bukan Latin, lalu mengembalikan kod utama empat bait dan kod alternatif pilihan yang berbeza
- `daitch_mokotoff` memotong data berdasarkan peraturan pengasingan mengikut bait utama dan mengeluarkan semua kod fonetik enam bait mengikut urutan traversan pokok PostgreSQL

## Contoh penggunaan

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Kira pengekodan Soundex empat bait dan tahap keserupaan bit.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Kira Metaphone kod tunggal, serta sahkan had 255 bait dan output bukan sifar.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Kira kod utama Double Metaphone, kod alternatif pilihan, serta kesan penormalan UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Keluarkan enam kod fonetik Daitch-Mokotoff mengikut urutan PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Penerangan antara muka

- `soundex(input: &str) -> [u8; 4]`: menjana pengekodan Soundex empat bait (apabila tiada huruf ASCII, ia mengembalikan `[0; 4]`)
- `soundex_difference(left: &str, right: &str) -> u8`: mengira bilangan kedudukan yang sama antara dua pengekodan Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: menjana Metaphone kod tunggal, dengan had input dan output tidak melebihi 255 bait
- `double_metaphone(input: &str) -> (String, Option<String>)`: menjana kod utama empat bait dan kod alternatif pilihan yang berbeza
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: menjana semua kod fonetik enam bait Daitch-Mokotoff mengikut urutan PostgreSQL
- `PhoneticErr`: enumerasi ralat yang mengandungi `InputTooLong`, `OutputTooLong`, dan `ZeroOutputLen`, serta melaksanakan `Display` dan `core::error::Error`
