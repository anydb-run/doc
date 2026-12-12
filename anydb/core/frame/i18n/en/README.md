# anydb_frame

Adaptive compression frames, providing LZ4 encoding with CRC32 integrity checks for records, pages, and spill files.

Short payloads and incompressible payloads are stored as-is; a frame is added only when compression actually yields a benefit. The frame header records the original length and IEEE CRC-32. On unpack, the magic number, version, length, and checksum are all verified, detecting truncation and corruption. The default maximum for decompressed output is 64 MiB.

## Usage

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

For high-frequency calls, reuse the same buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Interface

- `Frame::pack_adaptive`: Short payloads and incompressible payloads are returned as-is; raw payloads beginning with the frame magic number are always framed, ensuring the two forms can be distinguished.
- `Frame::pack_adaptive_into`: Writes into the caller's buffer and reuses the compression buffer via a separate `scratch`; when repeatedly compressing the same size, it no longer re-zeroes the buffer.
- `Frame::unpack`: Unframed input is borrowed directly; framed input is decompressed and returned as owned bytes.
