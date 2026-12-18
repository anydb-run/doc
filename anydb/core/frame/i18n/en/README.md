# anydb_frame

Adaptive compression frames provide LZ4 encoding with CRC32 integrity checks for records, pages, and overflow files.

Short and incompressible payloads are stored as-is; frames are added only when compression actually yields a benefit. The frame header records the original length and an IEEE CRC-32. During unpacking, the magic number, version, length, and checksum are verified to detect truncation and corruption. The default maximum decompression output is 64 MiB.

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

- `Frame::pack_adaptive`: Short and incompressible payloads are returned as-is; any original payload starting with a frame magic number is always wrapped in a frame to ensure the two forms can be distinguished.
- `Frame::pack_adaptive_into`: Writes data into a caller-provided buffer and reuses the compression buffer via a separate `scratch` buffer; when repeatedly compressing data of the same size, this buffer is no longer zeroed.
- `Frame::unpack`: Unwrapped input is borrowed directly; wrapped input is decompressed and returned as owned bytes.
