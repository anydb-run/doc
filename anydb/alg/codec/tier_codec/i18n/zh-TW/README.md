# tier_codec

面向單核儲存引擎的分層壓縮編解碼庫。根據輸入特徵與儲存層選擇原樣保存、LZ4 或 Zstd 壓縮。

## 核心特性

- `LocalTierCodec` 只能在建立它的執行緒上使用。`with_local_tier_codec` 首次借用時會在堆上建立對齊的編解碼器，同一執行緒後續重複使用，執行緒結束時釋放。嵌套借用傳回 `CodecBusy`。原始幀解碼無需初始化編解碼器。
- 魔數與高熵快篩：自動識別 JPEG、PNG、WebP、MP4、HEIC、GZIP、ZSTD 等已壓縮魔數並直接旁路；對大型輸入抽樣使用 FearlessSIMD 統計分佈，支援透傳 inherited_high_entropy 以避免重複偵測。
- 效益與安全護欄：壓縮率不足約 3.125% 或輸入過小時自動回退 Raw；嚴格校驗解壓上限與解碼視窗以防止解壓炸彈。

## 使用示範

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
