# crc32c_simd

Pustaka checksum Castagnoli dengan akselerasi perangkat keras, mendukung komputasi inkremental streaming tanpa alokasi dan fallback berbasis tabel yang aman di lingkungan tanpa pustaka standar.

## Fitur inti

- Jalur cepat instruksi perangkat keras: pada aarch64 menggunakan instruksi CRC tiga jalur paralel dan lipatan tabel pergeseran pada saat kompilasi; pada x86_64 menggunakan instruksi SSE4.2 tiga jalur serta penugasan otomatis berdasarkan deteksi fitur saat runtime.
- Fallback aman saat kompilasi: pada target yang tidak mendukung akselerasi perangkat keras atau menonaktifkan fitur std, secara otomatis beralih ke implementasi pencarian tabel delapan jalur yang dihasilkan saat kompilasi.
- Antarmuka streaming tanpa alokasi: menyediakan crc32c untuk verifikasi satu kali, crc32c_append untuk komputasi inkremental lanjutan, serta Crc32cHasher berupa mesin status yang dapat digunakan kembali.

## Contoh penggunaan

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Perhitungan satu kali untuk vektor pengujian standar
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Komputasi lanjutan secara bertahap menghasilkan hasil yang konsisten dengan hasher streaming
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
