# crc32c_simd

硬體加速的 Castagnoli 校驗庫，支援串流式零分配增量計算與無標準函式庫環境下的安全表格驅動後退。

## 核心功能

- 硬體指令快速路徑：在 aarch64 下使用三路並行 CRC 指令與編譯期位移表折疊，在 x86_64 下使用三路 SSE4.2 指令並結合執行期功能偵測自動分發。
- 編譯期安全後退：在不支援硬體加速或停用 std 功能的目標上，自動後退至編譯期生成的八路切片查表實作。
- 零分配串流式介面：提供單次校驗 crc32c、增量續算 crc32c_append 與可重用狀態機 Crc32cHasher。

## 使用範例

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // 單次計算標準測試向量
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // 分段續算與串流式雜湊器結果一致
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
