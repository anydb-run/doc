# anydb_frame

自适应压缩帧，为记录、页面和溢出文件提供带 CRC32 完整性校验的 LZ4 编码。

短负载和不可压缩负载将原样存储；仅当压缩确实带来收益时才会添加帧。帧头会记录原始长度和 IEEE CRC-32。解包时，会验证魔数、版本、长度和校验和，从而检测截断和损坏。默认最大解压缩输出为 64 MiB。

## 用法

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

对于高频调用，请复用同一个缓冲区：

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## 接口

- `Frame::pack_adaptive`：短负载和不可压缩负载将原样返回；以帧魔数开头的原始负载始终会被封装成帧，以确保这两种形式能够被区分。
- `Frame::pack_adaptive_into`：将数据写入调用方提供的缓冲区，并通过独立的 `scratch` 复用压缩缓冲区；当重复压缩相同大小时，该缓冲区将不再被清零。
- `Frame::unpack`：未封装的输入将直接被借用；已封装的输入则会被解压缩并以拥有所有权的字节形式返回。
