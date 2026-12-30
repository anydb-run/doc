# fsst_str

基於 FSST 靜態符號表演算法的短字串壓縮函式庫，支援單條獨立解壓與無標準函式庫環境。

適合 URL、檔案路徑、租戶金鑰與日誌欄位等重複度高的短文本。

借助 [fearless_simd](https://crates.io/crates/fearless_simd) 掃描轉逸位元組，在無轉逸資料區塊上走無分支符號複製路徑。

${ ./bench.md }

## 功能

- 單條短字串隨機解壓，無需解壓整塊資料
- 多輪迭代訓練靜態符號表，依收益篩選高頻短串
- 確定性緊湊符號表序列化與嚴格格式校驗，損壞輸入回傳錯誤而不觸發崩潰
- 轉逸掃描採用可移植安全 SIMD，預設啟用執行期指令集偵測，關閉預設特性後可在無標準函式庫環境下使用
- 零不安全程式碼，零額外執行期相依

## 使用範例

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // 從樣本訓練靜態符號表
  let compressor = Compressor::train(&sample_li);
  // 序列化符號表並嚴格校驗反序列化
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // 複用輸出緩衝區執行壓縮與解壓
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## 介面說明

### Compressor

- `train`：接收樣本切片，執行多輪迭代訓練並建構壓縮器
- `compress`：清空輸出緩衝區後寫入壓縮位元組流，便於循環複用
- `compress_vec`：壓縮並回傳新分配的位元組陣列
- `decompressor`：產生共用同一符號表的獨立解壓器
- `symbol_count`：回傳目前符號表收錄的符號數

### Decompressor

- `to_bytes`：將符號表匯出為確定性位元組序列
- `from_bytes`：校驗魔數、版本、長度與載荷邊界後載入符號表
- `decompress`：清空輸出緩衝區後執行單條獨立解壓
- `decompress_vec`：解壓並回傳新分配的位元組陣列
- `symbol_count`：回傳目前符號表收錄的符號數

### Error

- `InvalidFormat`：魔數、版本或尾部位元組佈局不合法
- `Truncated`：表元資料、表載荷或轉逸位元組流被截斷
- `InvalidSymbolCode`：壓縮流引用了超出目前符號表範圍的編碼
- `InvalidTable`：序列化符號表宣告了非法符號長度
