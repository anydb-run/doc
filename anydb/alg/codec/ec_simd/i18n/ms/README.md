# ec_simd

Kod pemadaman Reed–Solomon sistemik untuk storan berorientasikan objek. Semasa penulisan, serpihan data asal dikekalkan dan serpihan semakan dijana. Apabila permintaan bacaan menghadapi cakera luar talian, julat bait yang diperlukan sahaja boleh dipulihkan. Pembaikan latar belakang boleh melengkapkan semua serpihan yang hilang sekali gus.

## Penggunaan

Serpihan dihantar mengikut urutan serpihan data dahulu, diikuti serpihan semakan. Dalam contoh ini, serpihan data `b` dan serpihan semakan `q` tidak tersedia.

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

  // Bacaan degradasi hanya memulihkan julat yang diminta, melangkau serpihan semakan yang hilang.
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

  // Pembaikan latar belakang melengkapkan dua serpihan.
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

- `Codec::new(k, p)` menentukan bilangan serpihan data dan serpihan semakan; kedua-duanya mestilah nombor positif dan jumlahnya tidak melebihi 255. Instans boleh digunakan semula merentasi jalur.
- `encode` menuntut semua serpihan mempunyai panjang yang sama. Jika bahagian akhir tidak mencukupi untuk satu jalur, pemanggil perlu mengisi dan merekodkan panjang asal.
- `reconstruct_data` digunakan untuk bacaan degradasi. Semua serpihan yang tersedia dan penimbal sasaran mesti meliputi julat yang sama dalam serpihan. Tandakan serpihan yang tidak dibaca atau gagal semakan sebagai `false`. Untuk serpihan hilang yang tidak perlu dipulihkan, hantar hirisan kosong; serpihan semakan dikekalkan seperti sedia ada.
- `reconstruct` digunakan untuk pembaikan; semua serpihan hilang perlu dibekalkan dengan penimbal boleh tulis yang sama panjang. Jika jumlah serpihan hilang melebihi `p`, kedua-dua antara muka pemulihan akan mengembalikan `TooManyMissing`.

Kod pemadaman tidak dapat mengenal pasti serpihan rosak yang tersalah tandakan sebagai tersedia. Semasa pembacaan, jumlah semakan serpihan disahkan terlebih dahulu; bacaan julat perlu meliputi unit semakan yang sepadan.

## Format Storan

GF(2⁸) digunakan, dengan polinomial primitif `0x11d`. Koordinat untuk lajur data `j` ialah `z = p + j`, manakala pekali untuk baris semakan `i` ialah `z / (i XOR z)`. Pembahagian dilakukan dalam medan terhingga; baris dan lajur bermula dari sifar.

Serpihan semakan pertama ialah hasil XOR semua serpihan data. Format ini tidak serasi dengan serpihan semakan lama yang tidak dinormalkan. Metadata objek perlu merekodkan format pengekodan, susun atur serpihan, dan saiz jalur. Semasa migrasi, serpihan semakan perlu dijana semula menggunakan data yang lengkap.

## Overhed Pengiraan

Pembinaan, pengekodan, dan pemulihan tidak melibatkan peruntukan heap. Laluan pemulihan am menggunakan tatasusunan tindanan bersaiz tetap untuk menyimpan koordinat dan pemberat, serta mengira pekali pemulihan secara langsung berdasarkan kedudukan serpihan yang hilang.

Setiap serpihan memproses `L` bait; `d` serpihan data hilang dan `r` serpihan dikeluarkan.

- Masa pengekodan ialah O(k + p + kpL).
- Masa pemulihan ialah O(k + p + kd + krL). Apabila hanya satu serpihan data hilang dan serpihan semakan pertama tersedia, pemulihan serpihan tersebut hanya memerlukan operasi XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) menyediakan operasi vektor. Antara muka peringkat rendah `mul_slice`, `mul_add_slice`, dan `xor_slice` hanya memproses awalan dalam julat panjang yang bertindih antara input dan output.
