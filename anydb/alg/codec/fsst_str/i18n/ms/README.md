# fsst_str

Pustaka pemampatan rentetan pendek berasaskan algoritma jadual simbol statik FSST, menyokong penyahmampatan bebas bagi satu rentetan serta persekitaran tanpa pustaka standard.

Sesuai untuk teks pendek dengan kadar pengulangan tinggi seperti URL, laluan fail, kunci penyewa dan medan log.

Menggunakan [fearless_simd](https://crates.io/crates/fearless_simd) untuk mengimbas bait pengelakan, dan laluan penyalinan simbol tanpa cabang bagi blok data tanpa pengelakan.

${ ./bench.md }

## Ciri-ciri

- Penyahmampatan rawak bagi satu rentetan pendek, tanpa perlu menyahmampatkan keseluruhan blok data
- Latihan berulang berbilang pusingan untuk jadual simbol statik, menapis rentetan pendek berfrekuensi tinggi berdasarkan hasil
- Penjujukan jadual simbol yang padat dan deterministik serta pengesahan format yang ketat; input yang rosak akan mengembalikan ralat tanpa mencetuskan kegagalan
- Imbasan pengelakan menggunakan SIMD selamat yang mudah alih; pengesanan set arahan masa jalan diaktifkan secara lalai dan boleh dinyahaktifkan untuk penggunaan dalam persekitaran tanpa pustaka standard
- Sifar kod tidak selamat, sifar kebergantungan masa jalan tambahan

## Demonstrasi penggunaan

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

  // Latih jadual simbol statik daripada sampel
  let compressor = Compressor::train(&sample_li);
  // Juju jadual simbol dan sahkan penyahjujukan dengan ketat
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Guna semula penimbal output untuk pemampatan dan penyahmampatan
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

## Penerangan antara muka

### Compressor

- `train`: Menerima hirisan sampel, melaksanakan latihan berulang berbilang pusingan dan membina pemampat
- `compress`: Mengosongkan penimbal output sebelum menulis aliran bait termampat, memudahkan penggunaan semula secara berulang
- `compress_vec`: Memampat dan mengembalikan tatasusunan bait yang diperuntukkan baharu
- `decompressor`: Menjana penyahmampat bebas yang berkongsi jadual simbol yang sama
- `symbol_count`: Mengembalikan bilangan simbol yang terkandung dalam jadual simbol semasa

### Decompressor

- `to_bytes`: Mengeksport jadual simbol sebagai jujukan bait deterministik
- `from_bytes`: Memuatkan jadual simbol selepas mengesahkan nombor magik, versi, panjang dan sempadan muatan
- `decompress`: Mengosongkan penimbal output sebelum melaksanakan penyahmampatan bebas bagi satu rentetan
- `decompress_vec`: Menyahmampat dan mengembalikan tatasusunan bait yang diperuntukkan baharu
- `symbol_count`: Mengembalikan bilangan simbol yang terkandung dalam jadual simbol semasa

### Error

- `InvalidFormat`: Susun atur nombor magik, versi atau bait hujung tidak sah
- `Truncated`: Metadata jadual, muatan jadual atau aliran bait pengelakan terpotong
- `InvalidSymbolCode`: Aliran termampat merujuk kepada kod di luar julat jadual simbol semasa
- `InvalidTable`: Jadual simbol yang dijajarkan mengisytiharkan panjang simbol yang tidak sah
