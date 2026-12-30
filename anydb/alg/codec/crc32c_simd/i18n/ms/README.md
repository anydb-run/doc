# crc32c_simd

Pustaka pengesahan Castagnoli yang dipesatkan dengan perkakasan, menyokong pengiraan inkremental aliran sifar alokasi dan pemulangan selamat yang dipacu tabel dalam persekitaran tanpa pustaka piawai.

## Ciri teras

- Laluan pantas arahan perkakasan: pada aarch64, menggunakan arahan CRC tiga lintasan selari dan lipatan tabel sesaran peringkat kompilasi; pada x86_64, menggunakan arahan SSE4.2 tiga lintasan selari dengan pengesanan ciri peringkat eksekusi untuk pemilihan automatik.
- Pemulangan selamat peringkat kompilasi: pada sasaran yang tidak menyokong pecutan perkakasan atau ciri std yang dilumpuhkan, secara automatik memulangkan kepada pelaksanaan pencarrian tabel jalur lapan yang dijana peringkat kompilasi.
- Antara muka aliran sifar alokasi: menyediakan pengesahan tunggal crc32c, pengiraan terusan inkremental crc32c_append, dan mesin keadaan boleh guna semula Crc32cHasher.

## Demonstrasi penggunaan

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Pengiraan tunggal vektor ujian piawai
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Hasil pengiraan terusan bersegmen dan penghura aliran selaras
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
