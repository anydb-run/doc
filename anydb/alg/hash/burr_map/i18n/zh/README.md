# burr_map

面向静态只读键值映射的 Bumped Ribbon Retrieval（BuRR）实现，支持任意位宽值存储（1 到 64 位）、接近信息论下界的空间开销、无对齐要求的零拷贝视图，以及基于 `fearless_simd` 的带状 GF(2) 向量化点积查询。

${ ./bench.md }

## 特性

- 纯 `no_std` + `alloc` 实现，无 `unsafe` 代码
- 使用多层带状线性系统与分桶溢出阈值（bump threshold），尾项落入有序精确回退区，确保唯一键集合构建成功
- 写入值自动按位宽掩码截断，查询未收录键时返回任意同位宽值
- 严格带版本号的序列化格式，解码时完整校验魔数、版本、位宽、布局、填充位与尾部冗余，支持任意对齐字节切片的零拷贝借用
- 针对常见字节对齐位宽（8、16、32、64 位）提供无分支 SIMD 点积与四路交错批量查询，并在 `no_std` 环境下回退到编译期基准向量级别

## 使用演示

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // 以 8 位值宽度构建静态只读映射
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // 序列化后直接零拷贝借用视图进行查询
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## 接口说明

### BurrMap

- `from_pairs`：从预哈希的 `(hash, val)` 对构建映射，拒绝重复哈希与越界位宽
- `from_key_vals`：使用 `ihash::hash64` 对字节键哈希后构建映射
- `get_hash` / `get_key`：单键查询
- `get_batch`：批量哈希查询，写入输入与输出切片的公共前缀
- `len` / `is_empty` / `bits`：返回键数量、是否为空与值位宽
- `bytes` / `overhead_ratio`：返回完整序列化字节数与相对理想下界的额外空间比例
- `to_bytes` / `from_bytes`：编码与解码严格校验的二进制格式
- `as_ref`：借用为零拷贝视图 `BurrMapRef`

### BurrMapRef

- `from_bytes`：零堆分配校验并借用字节切片，无对齐要求
- `get_hash` / `get_key` / `get_batch`：与 `BurrMap` 一致的查询接口
- `len` / `is_empty` / `bits`：返回键数量、是否为空与值位宽

### Error

- `DuplicateKey`：输入存在重复键哈希
- `InvalidBits`：值位宽不在 `1..=64` 范围内
- `InvalidFormat`：魔数、版本、保留标志、填充位或尾部字节非法
- `Truncated`：输入缓冲区提前结束
- `InvalidLayout`：头部、层参数或回退区约束被破坏

## 相关依赖

- [ihash](https://crates.io/crates/ihash)：确定性高速 64 位非加密哈希
- [fearless_simd](https://crates.io/crates/fearless_simd)：零 `unsafe` 跨平台 SIMD 抽象

## 当前状态

本包归档为独立实验包，移出主仓活跃接入与分层审查清单，近期不安排主线接线。

静态只读字典的能力与主仓既有哈希索引及静态过滤器重叠，保留本包仅用于独立发布与评测对比。
