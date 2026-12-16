# anydb_frame

Bingkai pemampatan adaptif, menyediakan pengekodan LZ4 dengan pemeriksaan integriti CRC32 untuk rekod, halaman, dan fail limpahan.

Muatan pendek dan muatan yang tidak boleh dimampatkan disimpan seadanya; bingkai hanya ditambah apabila pemampatan benar-benar memberikan manfaat. Pengepala bingkai merekodkan panjang asal dan IEEE CRC-32. Semasa penyahbungkusan, nombor ajaib, versi, panjang, dan jumlah semak semuanya disahkan, bagi mengesan pemendekan dan kerosakan. Had maksimum lalai untuk output yang dinyahmampatkan ialah 64 MiB.

## Penggunaan

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

Untuk panggilan berfrekuensi tinggi, guna semula penimbal yang sama:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Antara muka

- `Frame::pack_adaptive`: Muatan pendek dan muatan yang tidak boleh dimampatkan dikembalikan seadanya; muatan mentah yang bermula dengan nombor ajaib bingkai sentiasa dibingkaikan, bagi memastikan kedua-dua bentuk dapat dibezakan.
- `Frame::pack_adaptive_into`: Menulis ke dalam penimbal pemanggil dan mengggunakan semula penimbal pemampatan melalui `scratch` yang berasingan; apabila memampatkan saiz yang sama secara berulang, ia tidak lagi menyifarkan semula penimbal tersebut.
- `Frame::unpack`: Input yang tidak dibingkaikan dipinjam secara langsung; input yang dibingkaikan dinyahmampatkan dan dikembalikan sebagai bait milik.
