# ultra_loglog

Pustaka estimasi kardinalitas UltraLogLog yang mendukung `no_std` dan `alloc`, mengimplementasikan pengodean register 8 bit dan estimator FGRA bentuk tertutup yang diusulkan Otmar Ertl di VLDB 2024.

Menggunakan [fearless_simd](https://crates.io/crates/fearless_simd) untuk mempercepat penggabungan register secara vektor, menggunakan [libm](https://crates.io/crates/libm) untuk menyediakan komputasi matematis tanpa pustaka standar, dan menggunakan [ihash](https://crates.io/crates/ihash) untuk menyediakan hash byte default.

## Evaluasi Kinerja

Berikut hasil pengukuran aktual dari uji benchmark yang dijalankan pada build rilis untuk Apple Silicon.

Throughput penggabungan (perbandingan implementasi vektor dan skalar referensi):

- `p=10` (register 1024 byte): vektor `91.5 ns` (`11.19 GB/s`), skalar `941.9 ns`, percepatan `10.30x`
- `p=12` (register 4096 byte): vektor `370.9 ns` (`11.04 GB/s`), skalar `4150.9 ns`, percepatan `11.19x`
- `p=14` (register 16384 byte): vektor `1488.4 ns` (`11.01 GB/s`), skalar `26190.1 ns`, percepatan `17.60x`

Throughput penyisipan satu kali dan batch unroll empat jalur (1 juta hash 64 bit acak):

- `p=10`: satu kali `1.75 ns/op` (`570.5 M/s`), batch `1.59 ns/op` (`630.5 M/s`)
- `p=12`: satu kali `2.32 ns/op` (`431.2 M/s`), batch `2.16 ns/op` (`463.4 M/s`)
- `p=14`: satu kali `3.79 ns/op` (`263.6 M/s`), batch `3.44 ns/op` (`290.7 M/s`)

Evaluasi akurasi (kardinalitas `100000`, 256 percobaan independen):

- `p=10` (memori 1024 byte): deviasi rata-rata `-0.034%`, galat standar relatif terukur `2.304%`, nilai teoretis `2.444%`, nilai teoretis HyperLogLog dengan memori yang sama `3.250%`
- `p=12` (memori 4096 byte): deviasi rata-rata `-0.162%`, galat standar relatif terukur `1.200%`, nilai teoretis `1.222%`, nilai teoretis HyperLogLog dengan memori yang sama `1.625%`

## Fitur

- Rentang parameter akurasi dibatasi pada `4..=20`; jika di luar rentang atau akurasi tidak cocok, error dikembalikan secara eksplisit
- Register satu byte dikodekan sebagai `(k << 2) | h`, `0` menandakan slot kosong, 6 bit atas mencatat peringkat utama, 2 bit bawah mencatat bit riwayat sekunder
- Penyisipan dan penggabungan menggunakan aturan transfer register yang sama, serta memenuhi hukum komutatif, asosiatif, dan idempoten
- Kernel penggabungan diimplementasikan dengan instruksi vektor tanpa percabangan, dan ekuivalen per byte dengan implementasi referensi skalar
- Mendukung format serialisasi bawaan yang berisi magic number, versi, field cadangan, dan validasi keabsahan register, serta memungkinkan estimasi langsung melalui view pinjaman zero-copy
- Implementasi Rust yang sepenuhnya aman, tanpa `unsafe`

## Contoh Penggunaan

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Menulis himpunan kunci yang tumpang tindih ke dua sketsa independen.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Menggunakan penggabungan register secara vektor.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Menserialisasi lalu memverifikasi dan membaca melalui view pinjaman zero-copy.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Deskripsi Antarmuka

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: konstanta batas akurasi dan panjang header serialisasi
- `UltraLogLog`: sketsa estimasi kardinalitas yang dapat diubah, menyediakan `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: view baca-only zero-copy berdasarkan byte serialisasi, menyediakan `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: fungsi penggabungan byte register in-place berbasis instruksi vektor
- `merge_bytes_scalar`, `merge_reg_scalar`: fungsi penggabungan referensi skalar, digunakan untuk verifikasi ekuivalensi dan evaluasi perbandingan
- `Error`: enum error yang dikembalikan saat kegagalan validasi parameter, penggabungan, atau deserialisasi, mengimplementasikan `Display` dan `core::error::Error`
