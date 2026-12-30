# 串流式去重計數

`sampled_ndv` 接收均勻分佈的 64 位雜湊，依容量上限保留樣本。適合分片統計訪客、索引鍵或事件類型。

## 用法

兩個分片有一部分相同的鍵。合併後，每個雜湊只計一次。

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## 精度與合併

首次超過容量之前，結果等於不同雜湊的數量。雜湊碰撞會合併不同的鍵。超限後逐步提高低位連續零的要求，以保留數量乘以取樣率的倒數估計基數。容量很小時樣本可能為空，結果也可能為零。切勿直接輸入遞增編號。

各分片共用相同的容量、鍵編碼、雜湊演算法與種子。`merge` 採用更嚴格的取樣條件再去重。重複合併同一份樣本不會重複計數。

用 `mask()` 和 `sample()` 儲存狀態，迭代順序不固定。`Sketch::restore` 會拒絕不連續的低位掩碼、重複雜湊、未滿足取樣條件的雜湊及超出容量的快照。呼叫方負責記錄演算法、種子與容量。
