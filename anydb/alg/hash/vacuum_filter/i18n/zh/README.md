# vacuum_filter

动态 Vacuum Filter，支持高负载写入、查询与删除，面向 `no_std` 与便携向量化场景。

基于 Wang & Zhou（VLDB）的 Alternate Range 寻址与对称对合映射，在维持局部性的同时支持高槽位利用率。发生驱逐链超限时按逆序回滚全部替换，并返回 `Error::Full`，保证已写入键不会丢失。

提供 `Vf8` 与 `Vf16` 不同指纹宽度，均内置零 `unsafe` 的向量桶匹配内核；`no_std` 环境下自动使用目标平台基线后端。

${ ./bench.md }

## 使用

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // 删除一个键，其余已写入键保持可达。
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // 批量查询复用预哈希值，并采用交错向量匹配。
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 降低误报率，接口与 Vf8 保持对称。
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## 接口

`Vf8` 与 `Vf16` 暴露对称的方法集合：

- `with_capacity(item_n)`：按目标容量分配桶数组，自动处理空容量与极小容量边界。
- `insert_hash(hash)` / `insert_key(key)`：写入预哈希值或原始键；驱逐超限时完整回滚并返回 `Error::Full`。
- `contains_hash(hash)` / `contains_key(key)`：并行匹配主桶与备用桶的指纹槽。
- `contains_batch(hash_li, out)`：按输入与输出切片的公共前缀批量查询。
- `delete_hash(hash)` / `delete_key(key)`：移除一个匹配的指纹副本，返回是否删除成功。
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`：读取当前状态与指纹存储开销。
- `clear()`：清空全部槽位并保留已分配内存。

## 错误类型

- `Error::Full`：达到驱逐上限无法继续插入，已完成全部回滚。
- `Error::CapacityOverflow`：容量计算超出可寻址内存范围。

## 特性与依赖

默认启用 `std` 特性以开启运行时向量指令分派；关闭默认特性后仅依赖 `alloc`。

- [ihash](https://crates.io/crates/ihash)：原始键哈希计算。
- [fearless_simd](https://crates.io/crates/fearless_simd)：安全便携向量匹配。

## 当前状态

本包归档为独立实验包，移出主仓活跃接入与分层审查清单，近期不安排主线接线。

主仓没有带删除语义的过滤消费场景，动态过滤能力与既有静态过滤器 `xor_filter` 及缓存索引重叠，保留本包仅用于独立发布与评测对比。
