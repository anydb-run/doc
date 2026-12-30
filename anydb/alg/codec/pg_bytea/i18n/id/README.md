# Pengodean dan penguraian teks untuk bidang biner

Membaca teks heksadesimal dan teks eskap gaya lama dari bidang biner PostgreSQL. Input biasa langsung menggunakan slice asli, sedangkan input yang di-escape menggunakan kembali buffer dari pemanggil. Saat mengirimkan nilai protokol biner, byte asli dapat langsung diteruskan.

## Penggunaan

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` menambahkan teks heksadesimal huruf kecil berawalan `\x` ke buffer yang sudah ada. `encode` mengembalikan string baru. Jika tidak diperlukan awalan, gunakan `write_hex` atau `encode_hex`. Untuk menambahkan angka tanpa awalan ke string yang sudah ada, gunakan `append_hex`.

`decode` menerima awalan `\x` atau `\X`, dengan syarat setiap byte diwakili oleh dua digit heksadesimal berurutan, dan spasi tidak dilewati. Tanpa awalan, dua backslash berarti satu backslash, dan eskap oktal tiga digit hanya boleh berada di antara `\000` dan `\377`. Jika terjadi kesalahan, konten sementara akan dihapus tetapi kapasitasnya tetap dipertahankan.

Gunakan `decode_owned` jika hasil perlu dimiliki secara terpisah. Untuk menangani angka heksadesimal tanpa awalan secara terpisah, gunakan `decode_hex`. Array dan file yang diimpor mungkin sudah memproses eskap lapisan luar, sehingga pemanggil harus terlebih dahulu menentukan lapisan pengodean tempat bidang tersebut berada.

Saat mengeluarkan teks heksadesimal tanpa awalan ke file atau terminal, `write_hex_to` melakukan pengodean secara bertahap di stack, dengan penulisan maksimal 512 byte setiap kali. Jika terjadi kesalahan penulisan, fungsi akan langsung mengembalikan hasil. Saat mengurai eskap yang hanya mengizinkan satu atau dua digit heksadesimal, gunakan `hex_digit` untuk membaca satu karakter, baik huruf besar maupun kecil.
