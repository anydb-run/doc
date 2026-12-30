# 等深直方圖

`equi_depth` 將數值樣本壓縮成有序的桶，用於估計單點密度、區間佔比與合併分片統計。每個桶記錄上界與計數，直方圖單獨保存最小值。

## 合併分片

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## 選用介面

- `build` 接收未排序樣本，移除非有限值後就地排序。`from_sorted` 借用已依升序排列的有限樣本。相同上界會合併，實際桶數可能少於上限。
- `merge` 以兩個游標依上界依次前進。桶內按均勻分佈估算累計計數，再計算相鄰差值。合併耗時隨輸入桶數線性增長，僅分配結果空間。總數保持不變，重新分桶會損失精度，合併順序可能影響分佈。
- `selectivity_eq` 以二分搜尋定位數值所在的桶。單點桶僅匹配該點，超出範圍時沿用邊緣桶的密度。`selectivity_range` 估計閉區間涵蓋比例，缺失的一端表示無界。
- 用 `lower()` 和 `bucket_li()` 讀取最小值與桶。空直方圖用 `Histogram::default()` 建立。恢復非空直方圖時，`restore` 校驗上界遞增、計數為正且總量不溢出。
