# anydb_frame

Bingkai mampat adaptif, menyediakan pengekodan LZ4 dengan pengesahan integriti CRC32 untuk rekod, halaman, dan fail limpahan.

Beban pendek dan beban yang tidak boleh dimampatkan disimpan seadanya; bingkai hanya ditambah apabila pemampatan benar-benar memberikan manfaat. Kepala bingkai merekodkan panjang asal dan IEEE CRC-32; semasa penyahbungkusan, nombor ajaib, versi, panjang, dan jumlah semakan disahkan secara seragam untuk mengesan pemotongan dan kerosakan. Had lalai hasil penyahmampatan ialah 64 MiB.

## Penggunaan

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Pembungkusan");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Penyahbungkusan") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Beban yang boleh dimampatkan akan ditambah bingkai"),
}
```

Panggilan berkefrekuensi tinggi boleh menggunakan semula penimbal yang sama:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Pembungkusan");
```

## Antara muka

- `Frame::pack_adaptive`: beban pendek dan beban yang tidak boleh dimampatkan dikembalikan seadanya; beban asal yang bermula dengan nombor ajaib bingkai sentiasa ditambah bingkai, untuk menjamin kedua-dua bentuk boleh dibezakan.
- `Frame::pack_adaptive_into`: menulis ke penimbal pemanggil dan menggunakan `scratch` berasingan untuk menggunakan semula zon mampat; apabila memampatkan saiz yang sama berulang kali, zon tidak ditetapkan semula.
- `Frame::unpack`: input yang tidak ditambah bingkai dipinjam secara terus; input yang ditambah bingkai mengembalikan bait miliknya sendiri selepas penyahmampatan.
