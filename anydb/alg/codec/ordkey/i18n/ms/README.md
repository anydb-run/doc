# ordkey

Pustaka pengekodan kunci tupel bijektif terurus yang menyasarkan enjin storan, lapisan indeks dan metadata objek; menyokong `no_std` serta Rust tulen dan selamat, dengan [fearless_simd](https://crates.io/crates/fearless_simd) mempercepat imbasan sifar bait dan songsangan bit.

Memenuhi sifat injektif, tanpa awalan dan isomorfisme terurus ketat; sebarang sambungan tupel boleh dinyahkod secara unik dan boleh balik, tanpa pemisah heuristik atau tekaan pemotongan.

## Ciri-ciri

- Pemetaan susunan penuh bagi nilai lebar tetap: merangkumi integer tanpa tanda, integer bertanda dengan pembalikan bit tanda, titik apung susunan penuh IEEE-754 dan nilai Boolean, serta menyokong varian susunan menurun ketat melalui songsangan bit
- Pengekodan bait berubah panjang tanpa sifar: dalam susunan menaik, `0x00` disandarkan kepada `0x00 0xFF` dan diakhiri dengan `0x00 0x00`; input biasa tanpa sifar bait hanya menambah overhed 2 bait, manakala susunan menurun ialah pelengkap bit tepat
- Had atas awalan yang tepat: `prefix_end` dan `bytes_prefix_bounds` mengira had atas eksklusif minimum; input yang semuanya `0xFF` secara eksplisit mengembalikan `None` untuk mengelakkan limpahan senyap
- Penyahkodan berstandard ketat: `KeyCursor` dan penyahkod bait menolak pemotongan, sandaran tidak sah, nilai Boolean tidak sah serta bait sisa di hujung
- Pelaksanaan tanpa `unsafe`, boleh berjalan dalam persekitaran `no_std` dengan `alloc`

## Contoh penggunaan

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kodkan tupel versi objek komposit: (label domain, nombor tong, kunci objek, cap masa susunan menurun).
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

  // Kira julat awalan separa terbuka yang tepat untuk menyokong imbasan lompat dengan pemisah yang digabungkan.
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

## Penerangan antara muka

- `KeyEncoder`: pengekod tupel berantai, menyokong varian susunan menaik dan menurun bagi jenis asas, penulisan rentetan penamat dan awalan tidak penamat
- `KeySink`: abstraksi output pengekod; pelaksanaan lalai ialah `Vec<u8>`
- `KeyCursor`: penyahkod urutan tanpa salinan; `finish` mengesahkan secara ketat tiada bait sisa di hujung
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: fungsi penyahkodan dan pengekodan medan bait bebas
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: fungsi had atas awalan separa terbuka yang tepat, peningkatan setempat, susulan langsung dan pengiraan julat
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: fungsi penyahkodan dan pengekodan tanpa peruntukan bagi tatasusunan tumpuk panjang tetap
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: fungsi bantuan imbasan bait tervektor dan songsangan bit
- `Error`: enumerasi ralat pengekodan dan penyahkodan, melaksanakan `Display` dan `core::error::Error`
