# vacuum_filter

Dynamic Vacuum Filter, mendukung penulisan, kueri, dan penghapusan dengan beban tinggi, ditujukan untuk skenario `no_std` dan vektorisasi portabel.

Berbasis pengalamatan Alternate Range dan pemetaan simetris pasangan dari Wang & Zhou (VLDB), filter ini mendukung utilisasi slot yang tinggi sambil tetap menjaga lokalitas. Jika rantai pengusiran melebihi batas, semua penggantian digulirkan mundur secara berurutan terbalik dan `Error::Full` dikembalikan, sehingga kunci yang telah ditulis tidak akan hilang.

Menyediakan lebar sidik jari `Vf8` dan `Vf16` yang berbeda, keduanya menyertakan inti pencocokan bucket vektor tanpa `unsafe`; dalam lingkungan `no_std`, secara otomatis menggunakan backend baseline platform target.

${ ./bench.md }

## Penggunaan

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Menghapus satu kunci, sementara kunci lain yang telah ditulis tetap dapat diakses.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Kueri massal menggunakan kembali nilai pra-hashing dan menerapkan pencocokan vektor berselang-seling.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 mengurangi tingkat positif palsu, antarmuka tetap simetris terhadap Vf8.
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

## Antarmuka

`Vf8` dan `Vf16` menyediakan kumpulan metode yang simetris:

- `with_capacity(item_n)`: mengalokasikan array bucket berdasarkan kapasitas target, secara otomatis menangani batas kapasitas kosong dan kapasitas sangat kecil.
- `insert_hash(hash)` / `insert_key(key)`: menulis nilai pra-hashing atau kunci asli; jika pengusiran melebihi batas, seluruh operasi digulirkan mundur dan `Error::Full` dikembalikan.
- `contains_hash(hash)` / `contains_key(key)`: mencocokkan slot sidik jari di bucket utama dan bucket cadangan secara paralel.
- `contains_batch(hash_li, out)`: melakukan kueri massal berdasarkan awalan umum antara irisan input dan output.
- `delete_hash(hash)` / `delete_key(key)`: menghapus satu salinan sidik jari yang cocok, lalu mengembalikan apakah penghapusan berhasil.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: membaca status saat ini serta overhead penyimpanan sidik jari.
- `clear()`: mengosongkan semua slot sambil mempertahankan memori yang telah dialokasikan.

## Tipe Kesalahan

- `Error::Full`: batas pengusiran tercapai sehingga penyisipan tidak dapat dilanjutkan; seluruh operasi telah digulirkan mundur.
- `Error::CapacityOverflow`: perhitungan kapasitas melebihi rentang memori yang dapat dialamatkan.

## Fitur dan Dependen

Fitur `std` diaktifkan secara default untuk memungkinkan penyaluran instruksi vektor pada saat runtime; setelah fitur default dinonaktifkan, hanya `alloc` yang menjadi dependen.

- [ihash](https://crates.io/crates/ihash): perhitungan hashing kunci asli.
- [fearless_simd](https://crates.io/crates/fearless_simd): pencocokan vektor yang aman dan portabel.
