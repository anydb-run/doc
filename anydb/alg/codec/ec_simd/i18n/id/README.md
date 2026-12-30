# ec_simd

Kode erasure Reed–Solomon sistemik untuk penyimpanan berorientasi objek. Saat menulis, fragmen data asli dipertahankan dan fragmen paritas dibuat. Saat permintaan baca menemui disk yang luring, hanya rentang byte yang diperlukan yang dapat dipulihkan. Perbaikan latar belakang dapat melengkapi semua fragmen yang hilang sekaligus.

## Penggunaan

Teruskan fragmen dalam urutan fragmen data terlebih dahulu, diikuti fragmen paritas. Dalam contoh ini, fragmen data `b` dan fragmen paritas `q` tidak tersedia.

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

  // Baca degradasi hanya memulihkan rentang yang diminta dan melewati fragmen paritas yang hilang.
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

  // Perbaikan latar belakang melengkapi kedua fragmen.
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

## Penulisan dan Pembacaan

- `Codec::new(k, p)` menentukan jumlah fragmen data dan fragmen paritas; keduanya harus berupa bilangan positif dan jumlahnya tidak melebihi 255. Instans dapat digunakan kembali lintas strip.
- `encode` mensyaratkan semua fragmen memiliki panjang yang sama. Jika bagian akhir kurang dari satu strip, pemanggil harus mengisi sisanya dan mencatat panjang asli.
- `reconstruct_data` digunakan untuk baca degradasi. Semua fragmen yang tersedia dan buffer target harus mencakup rentang yang sama dalam fragmen. Tandai fragmen yang tidak dibaca atau gagal diverifikasi sebagai `false`. Untuk fragmen hilang yang tidak perlu dipulihkan, teruskan irisan kosong; fragmen paritas tetap tidak diubah.
- `reconstruct` digunakan untuk perbaikan; semua fragmen hilang harus dilengkapi dengan buffer tulis yang memiliki panjang sama. Jika jumlah total fragmen hilang melebihi `p`, kedua antarmuka pemulihan akan mengembalikan `TooManyMissing`.

Kode erasure tidak dapat mengenali fragmen rusak yang salah ditandai sebagai tersedia. Saat membaca, jumlah periksa fragmen diverifikasi terlebih dahulu; baca rentang harus mencakup unit paritas yang bersangkutan.

## Format Penyimpanan

Menggunakan GF(2⁸), dengan polinomial primitif `0x11d`. Koordinat kolom data `j` adalah `z = p + j`, dan koefisien baris paritas `i` adalah `z / (i XOR z)`. Pembagian dilakukan di lapangan hingga. Baris dan kolom dimulai dari nol.

Fragmen paritas pertama adalah XOR dari semua fragmen data. Format ini tidak kompatibel dengan fragmen paritas lama yang tidak dinormalisasi. Metadata objek harus mencatat format pengodean, tata letak fragmen, dan ukuran strip. Saat bermigrasi, fragmen paritas harus dibuat ulang menggunakan data lengkap.

## Beban Komputasi

Pembuatan, pengodean, dan pemulihan tidak melakukan alokasi heap. Jalur pemulihan umum menggunakan tumpuk berukuran tetap untuk menyimpan koordinat dan bobot, lalu menghitung koefisien pemulihan secara langsung berdasarkan posisi fragmen yang hilang.

Setiap fragmen memproses `L` byte, dengan `d` fragmen data hilang dan menghasilkan `r` fragmen.

- Waktu pengodean adalah O(k + p + kpL).
- Waktu pemulihan adalah O(k + p + kd + krL). Jika hanya satu fragmen data yang hilang dan fragmen paritas pertama tersedia, pemulihan fragmen tersebut hanya memerlukan XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) menyediakan operasi vektor. Antarmuka tingkat rendah `mul_slice`, `mul_add_slice`, dan `xor_slice` hanya memproses awalan dalam rentang panjang tumpang tindih antara input dan output.
