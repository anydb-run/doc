# ordkey

Pustaka pengodean kunci tupel bijektif yang menjaga urutan untuk mesin penyimpanan, lapisan indeks, dan metadata objek; mendukung `no_std` dan Rust yang sepenuhnya aman, serta memanfaatkan [fearless_simd](https://crates.io/crates/fearless_simd) untuk mempercepat pemindaian byte nol dan negasi bitwise.

Memenuhi sifat injektif, tanpa awalan, dan isomorfisme pengurutan ketat; setiap penggabungan tupel dapat didekodekan secara unik dan reversibel, tanpa menggunakan pemisah heuristik atau tebakan pemotongan.

## Fitur

- Pemetaan urutan total untuk nilai berlebar tetap: mencakup bilangan bulat tak bertanda, bilangan bulat bertanda dengan pembalikan bit tanda, bilangan titik mengambang IEEE-754 berurutan total, serta nilai boolean; juga mendukung varian urutan menurun ketat
- Penyandian byte variabel tanpa escape: dalam urutan naik, `0x00` di-escape menjadi `0x00 0xFF` dan diakhiri dengan `0x00 0x00`; input biasa tanpa byte nol hanya menambah overhead 2 byte, sedangkan dalam urutan menurun merupakan komplemen bit yang presisi
- Batas atas prefiks yang presisi: `prefix_end` dan `bytes_prefix_bounds` menghitung batas atas minimum yang saling eksklusif; input seluruhnya `0xFF` secara eksplisit mengembalikan `None` untuk menghindari overflow diam-diam
- Penyandian balik yang ketat: `KeyCursor` dan penyandi balik byte menolak pemotongan, escape ilegal, nilai boolean ilegal, serta byte sisa di akhir
- Implementasi tanpa `unsafe`, dapat dijalankan di lingkungan `no_std` dengan `alloc`

## Contoh penggunaan

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Menyandikan tuple versi objek majemuk: (label domain, nomor bucket, kunci objek, stempel waktu menurun).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Menghitung rentang prefiks separuh terbuka yang presisi untuk mendukung pemindaian lompat lipatan pemisah.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Deskripsi antarmuka

- `KeyEncoder`: penyandi tuple berantai yang mendukung varian naik dan turun untuk tipe dasar, serta penulisan string byte berakhiran dan prefiks tak berakhiran
- `KeySink`: abstraksi output penyandi, dengan implementasi default `Vec<u8>`
- `KeyCursor`: penyandi balik urutan tanpa salinan; `finish` secara ketat memverifikasi tidak ada byte sisa di akhir
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: fungsi penyandian dan penyandian balik field byte independen
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: fungsi untuk batas atas prefiks separuh terbuka yang presisi, peningkatkan in-place, penerus langsung, dan perhitungan rentang
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: fungsi penyandian dan penyandian balik tanpa alokasi untuk array tumpuk berukuran tetap
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: fungsi bantu untuk pemindaian byte vector dan pembalikan bit
- `Error`: enumerasi kesalahan penyandian dan penyandian balik yang mengimplementasikan `Display` dan `core::error::Error`
