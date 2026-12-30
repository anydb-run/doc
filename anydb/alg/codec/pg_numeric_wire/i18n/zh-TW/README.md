# 十進位數的二進位編解碼

在 PostgreSQL 的二進位數值格式與十進位係數之間進行轉換。僅讀寫欄位內容，長度前綴由呼叫方處理。常用整數係數直接在堆疊上分組，解碼借用輸入，超出整數範圍時才建構十進位字串。

本套件處理 `NUMERIC`。日期、時間與間隔由同一工作區的 [pg_temporal_wire](../../../pg_temporal_wire) 處理。資料庫類型轉換及協定錯誤映射留在 `db/pg/proto`。

## 用法

```rust
use pg_numeric_wire::Numeric;

fn main() {
  let mut buf = Vec::new();
  Numeric::write_i128(&mut buf, -12345, 2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(-12345, 2));
  buf.clear();
  Numeric::write_coefficient(&mut buf, "123", -2).unwrap();
  assert_eq!(Numeric::decode(&buf).unwrap(), Numeric::Small(12300, 0));
}
```

係數乘以十的負標度次冪得到實際數值。`write_i128` 接受非負標度，`write_coefficient` 接受帶可選正負號的十進位整數字串，也支援負標度。`Special::write` 寫入非數或正負無窮。寫入追加到現有緩衝區，參數無效時保留原內容。

`Numeric::decode` 校驗整段資料，回傳整數係數與標度、精確的小數文字或特殊值。顯示標度最多為 16383，權重為有符號短整數，分組數量為無符號短整數。多餘位元組、非法分組和超出顯示精度的非零數字都會報錯。
