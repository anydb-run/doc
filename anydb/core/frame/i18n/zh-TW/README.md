# anydb_frame

自適應壓縮幀，為記錄、頁面與溢寫檔案提供具備 CRC32 完整性驗證的 LZ4 編碼。

短負載與無法壓縮的負載會原封不動地保留，只有在壓縮確實有收益時才會新增幀。幀頭會記錄原始長度與 IEEE CRC-32，解包時會統一驗證魔數、版本、長度與校驗和，從而偵測截斷與損壞。解壓結果預設上限為 64 MiB。

## 使用方式

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("打包");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("解包") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("可壓縮負載會新增幀"),
}
```

高頻呼叫時可以複用同一個緩衝區：

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("打包");
```

## 介面

- `Frame::pack_adaptive`：短負載與無法壓縮的負載會原封不動地回傳；以幀魔數開頭的原始負載一定會新增幀，確保兩種形式可以區分。
- `Frame::pack_adaptive_into`：將資料寫入呼叫方提供的緩衝區，並使用獨立的 `scratch` 複用壓縮緩衝區；重複壓縮相同尺寸時，將不再重新清零。
- `Frame::unpack`：未新增幀的輸入會直接借用，已新增幀的輸入解壓後則回傳獨有的位元組。
