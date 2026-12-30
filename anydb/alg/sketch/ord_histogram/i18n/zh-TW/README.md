# 有序鍵直方圖

`ord_histogram` 處理可排序的鍵。一次排序取得每個鍵的頻次、原始位置與鍵序的相關係數，並支援依不同桶數建立直方圖。適合位元組串、整數與複合鍵。

## 用法

相同的鍵始終在同一個桶中。即使熱點跨過目標分桶位置，也能完整保留其頻次。

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## 估計方法

- `Ranked::new` 依鍵排序，並列鍵取平均秩。在同一緩衝區壓縮頻次，依組累加協方差。空樣本和常量的相關係數依約定取一。
- `histogram` 依剩餘行數與桶數調整目標，每個桶至少保留一個不同的鍵。每個桶記錄兩端的鍵與頻次、累計行數和桶內不同值數。
- `selectivity_eq` 二分定位桶。桶端點的頻次精確，桶間空隙回傳零。桶內其他鍵使用去掉兩個端點後的平均頻次，可能高估不存在的鍵。
- `selectivity_range` 透過 `Bound` 區分開閉區間，兩次二分即可求解。整桶與已知端點依實際行數計算。鍵只有順序時無法推斷桶內距離，單一未知邊界取內部中間秩，兩個不同邊界同處一個桶內時依均勻位置的期望跨距估算。偏斜或狹區間應增加桶數，或保留精確計數。

## 記憶體與複雜度

樣本排序耗時 O(n log n)，排序後依不同鍵數線性分桶。直方圖只複製邊界鍵，查詢耗時 O(log b)，其中 b 是桶數。`into_counts` 移交排序緩衝區。`retain_frequent` 先選擇再排序，依頻次降序、同頻鍵升序保留前綴。兩者均保留原容量，長期持有小結果時可依需縮容。

## 已聚合的頻次

已有依鍵嚴格遞增的正整數頻次時，用 `Histogram::from_counts` 直接建構直方圖。耗時隨不同鍵數線性增長，不會依權重展開。亂序、重複鍵、零權重或總數溢位均回傳 `None`。

`compact_counts` 原地將相鄰鍵的權重合併到組內最大鍵，適合限制範圍統計的儲存量。容量大於一時保留最小與最大鍵，總權重不變。回傳值是本輪合併引入的最大累計行數誤差。多次壓縮需累計誤差上界。壓縮後的權重不能用作單鍵的精確頻次。
