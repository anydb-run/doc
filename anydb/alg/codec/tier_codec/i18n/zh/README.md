# tier_codec

面向单核存储引擎的分层压缩编解码库。根据输入特征和存储层选择原样保存、LZ4 或 Zstd 压缩。

## 核心特性

- `LocalTierCodec` 只能在创建它的线程上使用。`with_local_tier_codec` 首次借用时在堆上创建对齐的编解码器，同一线程后续复用，线程退出时释放。嵌套借用返回 `CodecBusy`。原始帧解码无需初始化编解码器。
- 魔数与高熵快筛：自动识别 JPEG、PNG、WebP、MP4、HEIC、GZIP、ZSTD 等已压缩魔数并直接旁路，对大块输入抽样使用 FearlessSIMD 统计分布，支持透传 inherited_high_entropy 避免重复探测。
- 收益与安全护栏：压缩率不足约 3.125% 或输入过小时自动回退 Raw；严格校验解压上限与解码窗口防止解压炸弹。

## 使用演示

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
