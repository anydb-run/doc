# anydb_frame

自适应压缩帧，为记录、页与溢写文件提供带 CRC32 完整性校验的 LZ4 编码。

短负载与不可压缩负载原样保存，只有压缩确有收益时才加帧。帧头记录原始长度与 IEEE CRC-32，解包时统一校验魔数、版本、长度与校验和，能发现截断与损坏。解压结果默认上限为 64 MiB。

## 使用

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("打包");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("解包") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("可压缩负载会加帧"),
}
```

高频调用可复用同一块缓冲：

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("打包");
```

## 接口

- `Frame::pack_adaptive`：短负载与不可压缩负载原样返回；以帧魔数开头的原始负载始终加帧，保证两种形式可区分。
- `Frame::pack_adaptive_into`：写入调用方缓冲，并用独立的 `scratch` 复用压缩缓冲区；重复压缩同一尺寸时不再重新清零。
- `Frame::unpack`：未加帧的输入直接借用，加帧的输入解压后返回自有字节。
