# fsst_str

Pustaka kompresi string pendek berbasis algoritma tabel simbol statis FSST, mendukung dekompresi mandiri per string dan lingkungan tanpa pustaka standar.

Cocok untuk teks pendek dengan tingkat pengulangan tinggi, seperti URL, jalur file, kunci tenant, dan bidang log.

Memanfaatkan [fearless_simd](https://crates.io/crates/fearless_simd) untuk memindai byte escaped, lalu menjalankan jalur salin simbol tanpa percabangan pada blok data tanpa escaped.

${ ./bench.md }

## Fitur

- Dekompresi acak untuk satu string pendek, tanpa perlu mendekompresi seluruh blok data
- Pelatihan iteratif multi-putaran untuk tabel simbol statis, dengan penyaringan string pendek berfrekuensi tinggi berdasarkan tingkat keuntungan
- Serialisasi tabel simbol yang deterministik dan ringkas serta verifikasi format yang ketat; input yang rusak akan mengembalikan kesalahan tanpa memicu crash
- Pemindaian escaped menggunakan SIMD portabel yang aman, dengan deteksi set instruksi saat runtime yang diaktifkan secara default; fitur default dapat dinonaktifkan agar dapat digunakan di lingkungan tanpa pustaka standar
- Nol kode tidak aman, nol dependensi runtime tambahan

## Contoh penggunaan

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // Melatih tabel simbol statis dari sampel
  let compressor = Compressor::train(&sample_li);
  // Menserialisasi tabel simbol dan memverifikasi deserialisasinya secara ketat
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Menggunakan kembali buffer output untuk kompresi dan dekompresi
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## Deskripsi antarmuka

### Compressor

- `train`: Menerima irisan sampel, menjalankan pelatihan iteratif multi-putaran, dan membangun kompresor
- `compress`: Mengosongkan buffer output lalu menulis aliran byte terkompresi agar dapat digunakan kembali secara berulang
- `compress_vec`: Mengompresi dan mengembalikan array byte yang baru dialokasikan
- `decompressor`: Membuat dekompresor mandiri yang berbagi tabel simbol yang sama
- `symbol_count`: Mengembalikan jumlah simbol yang terkandung dalam tabel simbol saat ini

### Decompressor

- `to_bytes`: Mengekspor tabel simbol menjadi urutan byte yang deterministik
- `from_bytes`: Memuat tabel simbol setelah memverifikasi magic number, versi, panjang, dan batas payload
- `decompress`: Mengosongkan buffer output lalu melakukan dekompresi mandiri per string
- `decompress_vec`: Mendekompresi dan mengembalikan array byte yang baru dialokasikan
- `symbol_count`: Mengembalikan jumlah simbol yang terkandung dalam tabel simbol saat ini

### Error

- `InvalidFormat`: Magic number, versi, atau tata letak byte akhir tidak valid
- `Truncated`: Metadata tabel, payload tabel, atau aliran byte escaped terpotong
- `InvalidSymbolCode`: Aliran terkompresi merujuk pada kode yang berada di luar cakupan tabel simbol saat ini
- `InvalidTable`: Tabel simbol yang diserialisasi menyatakan panjang simbol yang tidak sah
