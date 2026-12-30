# Pengekodan dan penyahkodan teks medan binari

Membaca teks heksadesimal dan teks eskap lama bagi medan binari PostgreSQL. Input biasa terus menggunakan slice asal, manakala input yang di-escape menggunakan semula penimbal pihak pemanggil. Apabila menghantar nilai protokol binari, bait asal boleh dihantar secara terus.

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

`write` menambah teks heksadesimal huruf kecil berawalan `\x` ke dalam penimbal sedia ada. `encode` mengembalikan rentetan baharu. Jika tiada awalan diperlukan, `write_hex` atau `encode_hex` boleh digunakan. Untuk menambah nombor tanpa awalan ke dalam rentetan sedia ada, gunakan `append_hex`.

`decode` menerima awalan `\x` atau `\X`, dan menghendaki setiap bait diwakili oleh dua digit heksadesimal yang bersebelahan, tanpa melangkau ruang kosong. Tanpa awalan, dua tanda garis miring terbalik mewakili satu tanda garis miring terbalik, manakala eskap oktal tiga digit hanya boleh berada dalam julat `\000` hingga `\377`. Apabila ralat berlaku, kandungan sementara akan dikosongkan tetapi kapasiti dikekalkan.

Gunakan `decode_owned` jika hasil perlu dipegang secara berasingan. Gunakan `decode_hex` untuk memproses nombor heksadesimal tanpa awalan secara berasingan. Tatasusunan dan fail yang diimport mungkin telah memproses eskap lapisan luar, jadi pihak pemanggil perlu menentukan dahulu lapisan pengekodan medan tersebut.

Apabila mengeluarkan teks heksadesimal tanpa awalan ke fail atau terminal, `write_hex_to` melakukan pengekodan secara berkelompok di atas timbunan, dengan maksimum 512 bait ditulis setiap kali; ralat penulisan akan menyebabkan fungsi ini segera dikembalikan. Apabila menghurai eskap yang hanya membenarkan satu atau dua digit heksadesimal, gunakan `hex_digit` untuk membaca satu aksara, sama ada huruf besar atau kecil.
