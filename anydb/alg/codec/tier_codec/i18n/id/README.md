# tier_codec

Pustaka kompresi-dekompresi berlapis untuk mesin penyimpanan single-core. Berdasarkan karakteristik input dan lapisan penyimpanan, pustaka ini memilih untuk menyimpan apa adanya, kompresi LZ4, atau kompresi Zstd.

## Fitur Inti

- `LocalTierCodec` hanya dapat digunakan pada thread yang membuatnya. Saat peminjaman pertama dengan `with_local_tier_codec`, codec yang selaras dibuat di heap, lalu digunakan kembali pada thread yang sama, dan dilepaskan saat thread berakhir. Peminjaman bersarang akan mengembalikan `CodecBusy`. Dekode frame mentah tidak memerlukan inisialisasi codec.
- Magic number dan penyaringan cepat entropi tinggi: secara otomatis mengenali magic number format terkompresi seperti JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD lalu langsung bypass; untuk input berukuran besar, dilakukan pengambilan sampel distribusi statistik menggunakan FearlessSIMD, serta mendukung penularan inherited_high_entropy untuk menghindari pendeteksian berulang.
- Batas manfaat dan pengaman: jika rasio kompresi kurang dari sekitar 3,125% atau input terlalu kecil, secara otomatis kembali ke mode Raw; batas dekompresi dan jendela dekode diverifikasi secara ketat untuk mencegah decompression bomb.

## Contoh Penggunaan

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
