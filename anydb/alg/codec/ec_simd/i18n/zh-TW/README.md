# ec_simd

面向物件儲存的系統型 Reed–Solomon 糾刪碼。寫入時保留原始資料分片，產生校驗分片。讀取請求遇到磁碟離線時，可只恢復所需的位元組範圍。後台修復可一次補齊所有缺片。

## 使用

依資料分片在前、校驗分片在後的順序傳入分片。範例中，資料分片 `b` 和校驗分片 `q` 無法使用。

```rust
use ec_simd::{Codec, Result};

fn main() -> Result<()> {
  let codec = Codec::new(3, 2)?;
  let mut a = [0x11; 4096];
  let b = [0x22; 4096];
  let mut c = [0x44; 4096];
  let mut p = [0; 4096];
  let mut q = [0; 4096];
  codec.encode(&[&a, &b, &c], &mut [&mut p, &mut q])?;

  // 降級讀取只恢復請求範圍，跳過缺失的校驗分片。
  let mut out = [0; 512];
  let present = [true, false, true, true, false];
  codec.reconstruct_data(
    &mut [
      &mut a[512..1024],
      &mut out,
      &mut c[512..1024],
      &mut p[512..1024],
      &mut [],
    ],
    &present,
  )?;
  assert_eq!(out, b[512..1024]);

  // 後台修復補齊兩個分片。
  let mut data = [0; 4096];
  let mut parity = [0; 4096];
  codec.reconstruct(
    &mut [&mut a, &mut data, &mut c, &mut p, &mut parity],
    &present,
  )?;
  assert_eq!(data, b);
  assert_eq!(parity, q);
  Ok(())
}
```

## 寫入與讀取

- `Codec::new(k, p)` 指定資料分片數與校驗分片數，兩者均為正數且總和不得超過 255。實例可跨條帶重用。
- `encode` 要求所有分片等長。末尾不足一條帶時，由呼叫方填充並記錄原始長度。
- `reconstruct_data` 用於降級讀取。所有可用分片與目標緩衝區須覆蓋片內同一範圍。將未讀取或校驗失敗的分片標為 `false`。不需要恢復的缺片傳入空切片，校驗分片保持不變。
- `reconstruct` 用於修復，所有缺片都須提供等長的可寫緩衝區。缺片總數超過 `p` 時，兩種恢復介面都回傳 `TooManyMissing`。

糾刪碼無法識別被誤標為可用的壞分片。讀取時先核驗分片校驗和，範圍讀取需覆蓋相應的校驗單元。

## 儲存格式

使用 GF(2⁸)，本原多項式為 `0x11d`。資料列 `j` 的座標為 `z = p + j`，校驗行 `i` 的係數為 `z / (i XOR z)`，除法在有限域中進行，行列均從零開始。

首個校驗分片為全部資料分片的異或。此格式與未正規化的舊校驗分片不相容。物件的相關資料應記錄編碼格式、分片佈局與條帶大小。遷移時須用完整資料重新產生校驗分片。

## 計算開銷

構造、編碼與恢復均無堆配置。通用恢復路徑以固定大小的堆疊陣列保存座標與權重，依缺片位置直接計算恢復係數。

每片處理 `L` 位元組，缺失 `d` 個資料分片，輸出 `r` 個分片。

- 編碼耗時 O(k + p + kpL)。
- 恢復耗時 O(k + p + kd + krL)。僅缺一個資料分片且首個校驗分片可用時，恢復該分片只需異或。
- [fearless_simd](https://crates.io/crates/fearless_simd) 提供向量運算。底層介面 `mul_slice`、`mul_add_slice` 和 `xor_slice` 只處理輸入與輸出重疊長度內的前綴。
