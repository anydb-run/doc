# 二進制欄位的文字編解碼

讀取 PostgreSQL 二進制欄位的十六進制文字與舊式轉義文字。一般輸入直接沿用原切片，轉義輸入則複用呼叫方的緩衝區。傳送二進制協定值時，可直接傳送原位元組。

## 用法

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` 會將帶有 `\x` 前綴的小寫十六進制文字追加到既有緩衝區。`encode` 回傳新字串。若不需前綴，可使用 `write_hex` 或 `encode_hex`。向既有字串追加無前綴數字時，可使用 `append_hex`。

`decode` 接受 `\x` 或 `\X` 前綴，要求每個位元組對應連續的兩位十六進制數字，不跳過空白。無前綴時，雙反斜線代表一個反斜線；三位八進制轉義只能落在 `\000` 到 `\377` 之間。遇到錯誤時，會清空暫存內容並保留容量。

需要獨立持有結果時，使用 `decode_owned`。僅處理無前綴十六進制數字時，使用 `decode_hex`。陣列與匯入檔案可能已處理外層轉義，呼叫方應先確認欄位所在的編碼層。

向檔案或終端輸出無前綴的十六進制文字時，`write_hex_to` 會在堆疊上分批編碼，每次最多寫入 512 位元組；寫出錯誤時會立即回傳。解析時若只允許一位或兩位十六進制數字的轉義，使用 `hex_digit` 讀取單一字符，大小寫皆可。
