# blob_pack

面向海量小檔案物件儲存與鍵值日誌的不可變打包卷庫，純安全 Rust 實現並支援 `no_std`。組合 [ptr_mph](https://crates.io/crates/ptr_mph) 與 [eliasfano](https://crates.io/crates/eliasfano) 構建緊湊尾置索引，透過雙重 CRC32C 保障單次範圍讀的完整性與零誤報。

將成千上萬個小檔案依對齊邊界合併為唯讀打包卷，消除底層檔案系統海量 inode 開銷，並提供純無狀態的空間放大回收選卷規劃器。

## 特性

- 對齊追加寫入：`PackBuilder` 支援 64 位元組至 64 KiB 的冪次對齊，逐條封裝編號、長度與 CRC32C 校驗頭
- 緊密尾置索引：複用 [ptr_mph](https://crates.io/crates/ptr_mph) 最小完美雜湊與 [eliasfano](https://crates.io/crates/eliasfano) 單調偏移編碼，配合 48 位元組 `PackTrailer` 雙重 slicing-by-8 CRC32C 校驗
- 單次範圍讀零誤報：`PackIndexRef::locate` 與向量化批次介面 `locate_batch` 在常數時間內給出候選範圍讀區間，`decode_needle_record` 嚴格校驗編號、長度與 CRC32C，不存在的鍵不會返回假陽性
- 零拷貝全卷視圖：`PackView` 提供按編號讀取與順序校驗迭代器
- 確定性回收規劃：`CompactionPicker` 依存活率升序、可回收位元組降序與卷號升序在 IO 預算內選卷
- 零 `unsafe` 實現，支援 `no_std` 加 `alloc`

## 使用演示

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 依 64 位元組對齊打包小物件。
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // 記憶體零拷貝全卷視圖查詢。
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // 基於尾塊與索引模擬遠端單次範圍讀。
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // 確定性選擇待回收壓縮的打包卷。
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## 介面說明

- `PackBuilder`：追加小物件並產生包含正文、尾置索引與尾塊的不可變位元組序列
- `PackTrailer`：48 位元組固定尾塊編解碼，校驗魔數、版本、保留位、對齊與 CRC32C
- `PackIndexRef`：只借用尾塊與尾置索引的零拷貝視圖，提供 `locate` 與 `span_at_phys`
- `PackView` 與 `PackIter`：完整打包卷的零拷貝視圖與順序校驗迭代器
- `decode_needle_record`：校驗單條遠端範圍讀返回的編號、長度與 CRC32C
- `CompactionPicker`、`CompactionPolicy` 與 `PackStat`：無狀態回收選卷規劃器
- `Error`：構建、解析與校驗錯誤列舉，實現 `Display` 與 `core::error::Error`
