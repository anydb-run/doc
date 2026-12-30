# blob_pack

面向海量小文件对象存储与键值日志的不可变打包卷库，纯安全 Rust 实现并支持 `no_std`。组合 [ptr_mph](https://crates.io/crates/ptr_mph) 与 [eliasfano](https://crates.io/crates/eliasfano) 构建紧凑尾置索引，通过双重 CRC32C 保障单次范围读的完整性与零误报。

将成千上万个小文件按对齐边界合并为只读打包卷，消除底层文件系统海量 inode 开销，并提供纯无状态的空间放大回收选卷规划器。

## 特性

- 对齐追加写入：`PackBuilder` 支持 64 字节至 64 KiB 的幂次对齐，逐条封装编号、长度与 CRC32C 校验头
- 紧凑尾置索引：复用 [ptr_mph](https://crates.io/crates/ptr_mph) 最小完美哈希与 [eliasfano](https://crates.io/crates/eliasfano) 单调偏移编码，配合 48 字节 `PackTrailer` 双重 slicing-by-8 CRC32C 校验
- 单次范围读零误报：`PackIndexRef::locate` 与向量化批量接口 `locate_batch` 在常数时间内给出候选范围读区间，`decode_needle_record` 严格校验编号、长度与 CRC32C，不存在的键不会返回假阳性
- 零拷贝全卷视图：`PackView` 提供按编号读取与顺序校验迭代器
- 确定性回收规划：`CompactionPicker` 按存活率升序、可回收字节降序与卷号升序在 IO 预算内选卷
- 零 `unsafe` 实现，支持 `no_std` 加 `alloc`

## 使用演示

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 按 64 字节对齐打包小对象。
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // 内存零拷贝全卷视图查询。
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // 基于尾块与索引模拟远端单次范围读。
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // 确定性选择待回收压缩的打包卷。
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

## 接口说明

- `PackBuilder`：追加小对象并生成包含正文、尾置索引与尾块的不可变字节序列
- `PackTrailer`：48 字节固定尾块编解码，校验魔数、版本、保留位、对齐与 CRC32C
- `PackIndexRef`：只借用尾块与尾置索引的零拷贝视图，提供 `locate` 与 `span_at_phys`
- `PackView` 与 `PackIter`：完整打包卷的零拷贝视图与顺序校验迭代器
- `decode_needle_record`：校验单条远端范围读返回的编号、长度与 CRC32C
- `CompactionPicker`、`CompactionPolicy` 与 `PackStat`：无状态回收选卷规划器
- `Error`：构建、解析与校验错误枚举，实现 `Display` 与 `core::error::Error`
