# 变更数据捕获

`CdcChangeBatch` 按提交顺序提供变更记录。把批次交给同步回调时，使用 `logical_with`，让调用方复用同一块缓冲。

```rust
let mut buf = Vec::new();
for batch in &batch_li {
  batch.logical_with(&mut buf, |logical| {
    for change in logical.mutation_li {
      consume(change.key, change.value());
    }
  })?;
}
```

键和值直接借用原批次。写入空字节时，`value()` 返回 `Some(&[])`，删除时返回 `None`。空批次仍调用回调，变更列表为空。

回调结束后，缓冲长度归零，容量保留。系统槽位不能作为逻辑复制来源，返回 `SysSlotForSink`，清空缓冲且不调用回调。

只需要变更切片时，可调用 `write_mutations`。它先清空缓冲，再写入当前批次的视图，返回后仍可读取这些视图。
