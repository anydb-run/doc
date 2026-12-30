# tier_codec

Pustaka pengekodan dan penyahkodan pemampatan berperingkat untuk enjin storan teras tunggal. Berdasarkan ciri input dan lapisan storan, ia memilih untuk disimpan secara asal atau dipampat dengan LZ4 atau Zstd.

## Ciri Teras

- `LocalTierCodec` hanya boleh digunakan pada bebenang yang menciptanya. Apabila `with_local_tier_codec` dipinjam buat kali pertama, ia mencipta pengekod dan penyahkod yang dijajarkan pada timbunan, dan menggunakannya semula pada bebenang yang sama untuk panggilan seterusnya; ia dilepaskan apabila bebenang tersebut tamat. Pinjaman bersarang akan mengembalikan `CodecBusy`. Penyahkodan bingkai mentah tidak memerlukan pemulaan pengekod dan penyahkod.
- Nombor ajaib dan tapisan pantas entropi tinggi: Mengenal pasti secara automatik nombor ajaib yang telah dimampatkan seperti JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD dan sebagainya lalu dipintas terus; bagi input bersaiz besar, pensampelan menggunakan FearlessSIMD untuk mengira taburan, dan menyokong penghantaran terus inherited_high_entropy bagi mengelakkan pengesanan berulang.
- Faedah dan penghad keselamatan: Jika kadar pemampatan kurang daripada kira-kira 3.125% atau input terlalu kecil, ia akan jatuh balik kepada Raw secara automatik; had nyahmampat dan tetingkap penyahkodan disemak dengan ketat untuk mencegah bom nyahmampat.

## Demonstrasi Penggunaan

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
