# anydb_frame

Frame kompresi adaptif, menyediakan pengodean LZ4 dengan pemeriksaan integritas CRC32 untuk rekaman, halaman, dan file spill.

Payload pendek dan payload yang tidak dapat dikompresi disimpan apa adanya; frame hanya ditambahkan ketika kompresi benar-benar memberikan keuntungan. Header frame mencatat panjang asli dan IEEE CRC-32. Saat di-unpack, nomor magic, versi, panjang, dan checksum semuanya diverifikasi untuk mendeteksi pemotongan dan kerusakan. Batas maksimum default untuk output yang didekompresi adalah 64 MiB.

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

Untuk pemanggilan berfrekuensi tinggi, gunakan kembali buffer yang sama:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Antarmuka

- `Frame::pack_adaptive`: Payload pendek dan payload yang tidak dapat dikompresi dikembalikan apa adanya; payload mentah yang diawali nomor magic frame selalu dibungkus frame, sehingga kedua bentuk tersebut dapat dibedakan.
- `Frame::pack_adaptive_into`: Menulis ke buffer pemanggil dan menggunakan kembali buffer kompresi melalui `scratch` terpisah; saat berulang kali mengompresi data berukuran sama, buffer tidak lagi di-nol-kan.
- `Frame::unpack`: Input tanpa frame dipinjam langsung; input ber-frame didekompresi dan dikembalikan sebagai byte milik sendiri.
