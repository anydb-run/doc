# ultra_loglog

Pustaka anggaran kardinaliti UltraLogLog yang menyokong `no_std` dan `alloc`, melaksanakan pengekodan daftar 8-bit dan penganggar FGRA bentuk tertutup yang dicadangkan oleh Otmar Ertl dalam VLDB 2024.

Menggunakan [fearless_simd](https://crates.io/crates/fearless_simd) untuk mempercepat penggabungan daftar melalui vektorisasi, menggunakan [libm](https://crates.io/crates/libm) untuk menyediakan pengiraan matematik tanpa pustaka standard, dan menggunakan [ihash](https://crates.io/crates/ihash) untuk menyediakan fungsi cincangan bait lalai.

## Penilaian prestasi

Berikut ialah hasil ukur yang diperoleh daripada pelaksanaan ujian asas pada binaan penerbitan Apple Silicon.

Daya pemprosesan penggabungan (perbandingan pelaksanaan vektor dengan pelaksanaan rujukan skalar):

- `p=10` (daftar 1024 bait): vektor `91.5 ns` (`11.19 GB/s`), skalar `941.9 ns`, pecutan `10.30x`
- `p=12` (daftar 4096 bait): vektor `370.9 ns` (`11.04 GB/s`), skalar `4150.9 ns`, pecutan `11.19x`
- `p=14` (daftar 16384 bait): vektor `1488.4 ns` (`11.01 GB/s`), skalar `26190.1 ns`, pecutan `17.60x`

Daya pemprosesan sisipan satu-satu dan pukal pengembangan empat laluan (1 juta cincangan 64-bit rawak):

- `p=10`: satu-satu `1.75 ns/op` (`570.5 M/s`), pukal `1.59 ns/op` (`630.5 M/s`)
- `p=12`: satu-satu `2.32 ns/op` (`431.2 M/s`), pukal `2.16 ns/op` (`463.4 M/s`)
- `p=14`: satu-satu `3.79 ns/op` (`263.6 M/s`), pukal `3.44 ns/op` (`290.7 M/s`)

Penilaian ketepatan (kardinaliti `100000`, 256 set ujian bebas):

- `p=10` (memori 1024 bait): sisihan purata `-0.034%`, ralat piawai relatif terukur `2.304%`, nilai teori `2.444%`, nilai teori HyperLogLog memori setara `3.250%`
- `p=12` (memori 4096 bait): sisihan purata `-0.162%`, ralat piawai relatif terukur `1.200%`, nilai teori `1.222%`, nilai teori HyperLogLog memori setara `1.625%`

## Ciri-ciri

- Julat parameter ketepatan dihadkan kepada `4..=20`; ralat dikembalikan secara eksplisit jika di luar julat atau ketepatan tidak sepadan
- Daftar satu bait diekodkan sebagai `(k << 2) | h`, dengan `0` menandakan slot kosong, 6 bit tinggi merekodkan pangkat utama dan 2 bit rendah merekodkan bit sejarah sekunder
- Sisipan dan penggabungan berkongsi set peraturan pemindahan daftar yang sama, memenuhi sifat tukar tertib, sekutuan dan idempoten
- Teras penggabungan dilaksanakan menggunakan arahan vektor tanpa cabang, setara bait demi bait dengan pelaksanaan rujukan skalar
- Format penjujukan terbina dalam disertakan dengan nombor ajaib, versi, medan simpanan dan pengesahan kesahan daftar, menyokong anggaran terus melalui pandangan pinjaman salinan-sifar
- Pelaksanaan Rust selamat sepenuhnya, sifar `unsafe`

## Demonstrasi penggunaan

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Tulis set kunci yang bersilang ke dalam dua lakaran bebas.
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

  // Gunakan penggabungan daftar vektor.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Juju dan sahkan serta baca melalui pandangan pinjaman salinan-sifar.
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

## Penerangan antara muka

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: pemalar had ketepatan dan panjang pengepala penjujukan
- `UltraLogLog`: lakaran anggaran kardinaliti boleh ubah, menyediakan `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: pandangan baca-sahaja salinan-sifar berasaskan bait jujukan, menyediakan `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: fungsi penggabungan bait daftar setempat berasaskan arahan vektor
- `merge_bytes_scalar`, `merge_reg_scalar`: fungsi penggabungan rujukan skalar untuk pengesahan kesetaraan dan penilaian perbandingan
- `Error`: enumerasi ralat yang dikembalikan apabila pengesahan parameter, penggabungan atau penyahjujukan gagal, melaksanakan `Display` dan `core::error::Error`
