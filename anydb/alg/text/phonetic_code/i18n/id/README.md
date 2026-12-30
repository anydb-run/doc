# phonetic_code

Perpustakaan algoritma pengkodean fonetik klasik `no_std` tanpa dependensi eksternal, dengan aturan dan urutan output yang sepenuhnya selaras dengan PostgreSQL `contrib/fuzzystrmatch`, mencakup Soundex, Metaphone tunggal, Double Metaphone, dan kode fonetik enam digit Daitch-Mokotoff.

- [Fitur](#fitur)
- [Contoh Penggunaan](#contoh-penggunaan)
- [Deskripsi Antarmuka](#deskripsi-antarmuka)

## Fitur

- Tanpa dependensi eksternal, tanpa kode `unsafe`, hanya memerlukan `core` dan `alloc`
- `soundex` mengembalikan kode empat byte; jika tidak ada huruf ASCII, mengembalikan empat byte nol, perilakunya konsisten dengan PostgreSQL
- `soundex_difference` menghitung jumlah posisi yang sama secara bit untuk dua kode Soundex (`0..=4`)
- `metaphone` memvalidasi batas maksimal 255 byte untuk panjang input dan output secara ketat, mengembalikan error melalui `PhoneticErr`
- `double_metaphone` mendekode `Ç`/`ç` dan `Ñ`/`ñ` berdasarkan karakter UTF-8 serta menghilangkan tabrakan byte pertama non-Latin, mengembalikan kode utama empat byte dan kode alternatif opsional yang berbeda
- `daitch_mokotoff` memotong berdasarkan aturan bucketing byte pertama dan mengoutputkan semua kode fonetik enam digit sesuai urutan traversal tree PostgreSQL

## Contoh Penggunaan

```rust
use phonetic_code::{
  PhoneticErr, daitch_mokotoff, double_metaphone, metaphone, soundex, soundex_difference,
};

fn main() {
  // Hitung kode Soundex empat byte dan kemiripan per-bit.
  assert_eq!(&soundex("Robert"), b"R163");
  assert_eq!(&soundex("Ashcraft"), b"A226");
  assert_eq!(soundex("123!"), [0, 0, 0, 0]);
  assert_eq!(soundex_difference("Anne", "Ann"), 4);
  assert_eq!(soundex_difference("Anne", "Andrew"), 2);

  // Hitung Metaphone tunggal, dan validasi batasan 255 byte serta output non-nol.
  assert_eq!(metaphone("GUMBO", 4), Ok(String::from("KM")));
  assert_eq!(metaphone("WHALE", 4), Ok(String::from("HL")));
  assert_eq!(metaphone("WHALE", 0), Err(PhoneticErr::ZeroOutputLen));

  // Hitung kode utama Double Metaphone, kode alternatif opsional, serta efek normalisasi UTF-8.
  assert_eq!(double_metaphone("gumbo"), (String::from("KMP"), None));
  assert_eq!(
    double_metaphone("Smith"),
    (String::from("SM0"), Some(String::from("XMT")))
  );
  assert_eq!(double_metaphone("Niño"), (String::from("NN"), None));
  assert_eq!(double_metaphone("привет"), (String::new(), None));

  // Outputkan kode fonetik enam digit Daitch-Mokotoff sesuai urutan PostgreSQL.
  assert_eq!(
    daitch_mokotoff("Halberstadt"),
    vec![*b"587943", *b"587433"]
  );
  assert!(daitch_mokotoff("!!!").is_empty());
}
```

## Deskripsi Antarmuka

- `soundex(input: &str) -> [u8; 4]`: menghasilkan kode Soundex empat byte (mengembalikan `[0; 4]` jika tidak ada huruf ASCII)
- `soundex_difference(left: &str, right: &str) -> u8`: menghitung jumlah posisi yang sama untuk dua kode Soundex (`0..=4`)
- `metaphone(input: &str, max_output_len: usize) -> Result<String, PhoneticErr>`: menghasilkan Metaphone tunggal, membatasi input dan output tidak melebihi 255 byte
- `double_metaphone(input: &str) -> (String, Option<String>)`: menghasilkan kode utama empat byte dan kode alternatif opsional yang berbeda
- `daitch_mokotoff(input: &str) -> Vec<[u8; 6]>`: menghasilkan semua kode fonetik enam digit Daitch-Mokotoff sesuai urutan PostgreSQL
- `PhoneticErr`: enum error, mencakup `InputTooLong`, `OutputTooLong`, dan `ZeroOutputLen`, mengimplementasikan `Display` dan `core::error::Error`
