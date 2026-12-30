# myers_dist

Pustaka jarak edit paralel-bit Myers dan jarak Levenshtein berbobot pita Ukkonen yang mendukung `no_std`, dengan penghilangan awalan dan akhiran bersama bawaan berbasis [fearless_simd](https://crates.io/crates/fearless_simd).

Skenario biaya satuan menggunakan jalur paralel-bit Myers; skenario bobot kustom nonnegatif dan pemotongan ambang batas menggunakan pemrograman dinamis pita asimetris Ukkonen; semantiknya konsisten dengan `levenshtein` dan `levenshtein_less_equal` di PostgreSQL.

## Evaluasi Kinerja

Lingkungan evaluasi menggunakan Apple M2 Max; pengujian langsung dengan profil `bench` (optimasi aktif saat penautan penuh), seluruh jalur diverifikasi memiliki sidik jari yang konsisten.

- Panjang ASCII 16: Myers 63,12 ns, pemrograman dinamis skalar 250,68 ns (percepatan 3,97 kali)
- Panjang ASCII 64: Myers 277,41 ns, pemrograman dinamis skalar 3581,13 ns (percepatan 12,91 kali)
- Panjang ASCII 128: Myers 857,79 ns, pemrograman dinamis skalar 18604,90 ns (percepatan 21,69 kali)
- Panjang ASCII 255: Myers 2176,60 ns, pemrograman dinamis skalar 69448,55 ns (percepatan 31,91 kali)
- Panjang Unicode 16: irisan karakter 80,02 ns, string 122,71 ns, pemrograman dinamis skalar 337,07 ns (percepatan 4,21 kali)
- Panjang Unicode 64: irisan karakter 369,12 ns, string 650,58 ns, pemrograman dinamis skalar 4393,22 ns (percepatan 11,90 kali)
- Panjang Unicode 128: irisan karakter 1620,96 ns, string 1163,87 ns, pemrograman dinamis skalar 18795,30 ns (percepatan 11,60 kali)
- Panjang Unicode 255: irisan karakter 3309,11 ns, string 4949,59 ns, pemrograman dinamis skalar 72872,69 ns (percepatan 22,02 kali)
- Awalan bersama 256 byte (ketidakcocokan pada posisi 240): jalur vektor 6,69 ns, jalur skalar 95,93 ns (percepatan 14,33 kali)

## Fitur

- Awalan dan akhiran bersama terlebih dahulu dihilangkan lewat SIMD; string UTF-8 dikonvergensi berdasarkan batas karakter untuk mengurangi panjang komputasi inti.
- Biaya satuan menggunakan algoritma paralel-bit Myers: input pendek lewat jalur satu kata, input sedang lewat blok multi-kata di tumpukan, input sangat panjang beralih ke alokasi heap saat `alloc` diaktifkan.
- Mendukung bobot sisipan, penghapusan, dan penggantian nonnegatif apa pun serta pemotongan ambang batas; membatasi lebar pita berdasarkan offset diagonal aktual, menangani biaya nol dan bobot asimetris dengan benar.
- Implementasi Rust sepenuhnya aman, tanpa `unsafe`; saat `alloc` dinonaktifkan, tetap dapat berjalan tanpa alokasi selama muat dalam kapasitas tumpukan.

## Contoh Penggunaan

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Jarak edit byte biaya satuan (paralel-bit Myers).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Panjang awalan dan akhiran bersama SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Jarak edit string Unicode UTF-8.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Jarak Levenshtein berbobot yang menyamakan semantik PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Menolak bobot negatif.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Deskripsi Antarmuka

- `Cost`: struktur bobot operasi nonnegatif, berisi field `ins`, `del`, `sub` serta `UNIT`, `new`, `try_new`, `is_unit`.
- `Error`: enumerasi kesalahan yang mencakup `NegativeCost`, `InputTooLong`, `Overflow`; mengimplementasikan `Display` dan `core::error::Error`.
- `edit_bytes`: jarak edit irisan byte biaya satuan (memerlukan fitur `alloc` diaktifkan).
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: jarak edit biaya satuan yang dapat mengembalikan kesalahan, mendukung pemanggilan `no_std` tanpa alokasi.
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: jarak edit berbobot presisi untuk bobot nonnegatif apa pun.
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: jarak edit berbobot dengan pemotongan ambang batas, mengembalikan `min(distance, max_d + 1)`.
- `common_prefix_len`, `common_suffix_len`: menghitung panjang awalan dan akhiran byte bersama terpanjang berdasarkan instruksi vektor.
