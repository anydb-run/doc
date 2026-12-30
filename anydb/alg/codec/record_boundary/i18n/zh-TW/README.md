# 跨區塊記錄邊界掃描

從任意切分的位元組流中定位完整記錄。掃描器保留欄位起始、引用與轉義狀態，不儲存輸入，不分配記憶體。適合逐區塊讀取分隔文本，或逐行傳送已編碼記錄。

## 用法

```rust
use record_boundary::Scanner;

fn main() {
  let mut scan = Scanner::csv(b',', b'"', b'"');
  assert_eq!(scan.feed(b"1,\"two\n"), None);
  assert_eq!(scan.feed(b"lines\"\nnext"), Some(7));
  let mut row = scan.split(b"a,b\r\nc,d");
  assert_eq!(row.next(), Some(&b"a,b\r\n"[..]));
  assert_eq!(row.next(), Some(&b"c,d"[..]));
}
```

`Scanner::csv` 依序接收分隔符、引號與轉義符。僅欄位開頭的引號會開啟引用。引號與轉義符相同時，連續兩個引號表示字面引號。即使這兩個位元組分屬不同資料區塊也能正確判斷。`Scanner::text` 會跳過轉義符後的一個位元組。

`feed` 只接收尚未掃描的部分。回傳長度從目前切片的起點計算，包含結尾換行。讀到邊界時狀態自動重設，剩餘切片可繼續傳入。回傳 `None` 表示目前區塊已用完，保留狀態後傳入下一區塊。放棄目前記錄時呼叫 `reset`。

`split` 直接借用完整快衝區裡的記錄，保留行尾與沒有換行的最後一段。它只劃分邊界。輸入結束時是否接受殘缺引號、如何回報欄位錯誤，由上層解析器決定。
