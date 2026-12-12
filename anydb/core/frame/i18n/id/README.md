# anydb_frame

Bingkai kompresi adaptif menyediakan pengodean LZ4 dengan verifikasi integritas CRC32 untuk rekaman, halaman, dan file overflow.

Beban pendek dan beban yang tidak dapat dikompresi disimpan apa adanya; bingkai hanya ditambahkan jika kompresi benar-benar memberikan keuntungan. Header bingkai mencatat panjang asli dan IEEE CRC-32. Saat unpack, magic number, versi, panjang, dan checksum diverifikasi secara seragam untuk mendeteksi pemotongan dan kerusakan. Batas atas hasil dekompresi secara default adalah 64 MiB.

## Penggunaan

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Pembungkusan");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Pembongkaran") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Beban yang dapat dikompresi akan menambahkan bingkai"),
}
```

Untuk pemanggilan berfrekuensi tinggi, buffer yang sama dapat digunakan kembali:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Pembungkusan");
```

## Antarmuka

- `Frame::pack_adaptive`: beban pendek dan beban yang tidak dapat dikompresi dikembalikan apa adanya; beban asli yang diawali magic number bingkai selalu ditambahkan bingkai, agar kedua bentuk dapat dibedakan.
- `Frame::pack_adaptive_into`: menulis ke buffer pemanggil dan menggunakan `scratch` terpisah untuk memakainya kembali buffer kompresi; saat mengompresi ulang data berukuran sama, buffer tidak lagi diinisialisasi ulang.
- `Frame::unpack`: input yang tidak dibingkai dipinjam langsung; input yang dibingkai dikembalikan sebagai byte miliknya sendiri setelah dekompresi.
