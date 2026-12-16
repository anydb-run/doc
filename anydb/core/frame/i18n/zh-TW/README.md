# anydb_frame

自適應壓縮框架，針對記錄、頁面與溢位檔案提供 LZ4 編碼及 CRC32 完整性檢查。

有效負載較短或無法壓縮的資料會原封不動地儲存；唯有當壓縮確實帶來效益時，才會新增框架。框架標頭會記錄原始長度與 IEEE CRC-32。解包時，會驗證魔術數字、版本、長度與校驗碼，以偵測截斷與損毀。預設解壓縮後的最大輸出大小為 64 MiB。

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

對於高頻率的呼叫，請重複使用相同的緩衝區：

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## 介面

- `Frame::pack_adaptive`：有效負載較短或無法壓縮的資料會原封不動地回傳；以框架魔術數字開頭的原始資料一律會被包裝成框架，以確保兩種形式能夠區分。
- `Frame::pack_adaptive_into`：將資料寫入呼叫者提供的緩衝區，並透過獨立的 `scratch` 緩衝區重複使用壓縮緩衝區；當反覆壓縮相同大小的資料時，不再將緩衝區重設為零。
- `Frame::unpack`：未包裝的輸入會直接以借用方式回傳；已包裝的輸入則會解壓縮後，以擁有所有權的位元組形式回傳。
