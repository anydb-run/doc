# myers_dist

Pustaka jarak edit bit-serentak Myers dan jarak Levenshtein berwajaran jalur Ukkonen yang menyokong `no_std`, dengan penanggalan awalan dan akhiran kongsi terbina berasaskan [fearless_simd](https://crates.io/crates/fearless_simd).

Senario kos unit menggunakan laluan bit-serentak Myers, manakala senario pemberat tersuai bukan negatif dan pemotongan ambang menggunakan pengaturcaraan dinamik jalur asimetri Ukkonen; semantiknya selaras dengan `levenshtein` dan `levenshtein_less_equal` dalam PostgreSQL.

## Penilaian Prestasi

Persekitaran penilaian ialah Apple M2 Max, diuji menggunakan fail konfigurasi `bench` (pengoptimuman diaktifkan apabila pautan penuh dihidupkan), dan cap jari pengesahan semua laluan adalah konsisten.

- Panjang ASCII 16: Myers 63.12 ns, pengaturcaraan dinamik skalar 250.68 ns (pecutan 3.97 kali ganda)
- Panjang ASCII 64: Myers 277.41 ns, pengaturcaraan dinamik skalar 3581.13 ns (pecutan 12.91 kali ganda)
- Panjang ASCII 128: Myers 857.79 ns, pengaturcaraan dinamik skalar 18604.90 ns (pecutan 21.69 kali ganda)
- Panjang ASCII 255: Myers 2176.60 ns, pengaturcaraan dinamik skalar 69448.55 ns (pecutan 31.91 kali ganda)
- Panjang Unicode 16: hirisan aksara 80.02 ns, rentetan 122.71 ns, pengaturcaraan dinamik skalar 337.07 ns (pecutan 4.21 kali ganda)
- Panjang Unicode 64: hirisan aksara 369.12 ns, rentetan 650.58 ns, pengaturcaraan dinamik skalar 4393.22 ns (pecutan 11.90 kali ganda)
- Panjang Unicode 128: hirisan aksara 1620.96 ns, rentetan 1163.87 ns, pengaturcaraan dinamik skalar 18795.30 ns (pecutan 11.60 kali ganda)
- Panjang Unicode 255: hirisan aksara 3309.11 ns, rentetan 4949.59 ns, pengaturcaraan dinamik skalar 72872.69 ns (pecutan 22.02 kali ganda)
- Awalan kongsi 256 bait (ketidakpadanan pada kedudukan 240): laluan vektor 6.69 ns, laluan skalar 95.93 ns (pecutan 14.33 kali ganda)

## Ciri-ciri

- Awalan dan akhiran kongsi ditanggalkan terlebih dahulu menggunakan SIMD; rentetan UTF-8 disatukan mengikut sempadan aksara untuk mengurangkan panjang pengiraan teras
- Kos unit menggunakan algoritma bit-serentak Myers: input pendek menggunakan laluan satu perkataan, input sederhana menggunakan blok berbilang perkataan di atas timbunan, manakala input sangat panjang kembali kepada peruntukan timbunan apabila `alloc` diaktifkan
- Menyokong sebarang pemberat sisipan, pemadaman dan penggantian bukan negatif serta pemotongan ambang; lebar jalur dikekang mengikut ofset pepenjuru sebenar, dan kos sifar serta pemberat asimetri diuruskan dengan betul
- Pelaksanaan Rust yang tulen dan selamat, tanpa `unsafe`; apabila `alloc` dinyahaktifkan, ia masih boleh berjalan tanpa peruntukan dalam had kapasiti timbunan

## Demonstrasi Penggunaan

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Jarak edit bait dengan kos unit (bit-serentak Myers).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Panjang awalan dan akhiran kongsi SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Jarak edit rentetan Unicode UTF-8.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Jarak Levenshtein berwajaran yang selaras dengan semantik PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Menolak pemberat negatif.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Penerangan Antara Muka

- `Cost`: Struktur pemberat operasi bukan negatif yang mengandungi medan `ins`, `del`, `sub`, serta `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: Enum ralat yang merangkumi `NegativeCost`, `InputTooLong`, `Overflow`, dan melaksanakan `Display` serta `core::error::Error`
- `edit_bytes`: Jarak edit hirisan bait dengan kos unit (memerlukan ciri `alloc` diaktifkan)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: Jarak edit kos unit yang boleh mengembalikan ralat, menyokong panggilan `no_std` tanpa peruntukan
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: Jarak edit berwajaran tepat dengan sebarang pemberat bukan negatif
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: Jarak edit berwajaran dengan pemotongan ambang, mengembalikan `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: Mengira panjang awalan dan akhiran bait kongsi terpanjang berdasarkan arahan vektor
