# myers_dist

支持 `no_std` 的 Myers 位并行编辑距离与 Ukkonen 带状加权 Levenshtein 距离库，内置基于 [fearless_simd](https://crates.io/crates/fearless_simd) 的共享前后缀剥离。

单位代价场景走 Myers 位并行路径，非负自定义权重与阈值截断场景走 Ukkonen 非对称带状动态规划，语义与 PostgreSQL `levenshtein` 及 `levenshtein_less_equal` 保持一致。

## 性能评测

评测环境为 Apple M2 Max，使用 `bench` 配置文件（开启全量链接时优化）实测，全部路径校验指纹一致。

- ASCII 长度 16：Myers 63.12 ns，标量动态规划 250.68 ns（加速 3.97 倍）
- ASCII 长度 64：Myers 277.41 ns，标量动态规划 3581.13 ns（加速 12.91 倍）
- ASCII 长度 128：Myers 857.79 ns，标量动态规划 18604.90 ns（加速 21.69 倍）
- ASCII 长度 255：Myers 2176.60 ns，标量动态规划 69448.55 ns（加速 31.91 倍）
- Unicode 长度 16：字符切片 80.02 ns，字符串 122.71 ns，标量动态规划 337.07 ns（加速 4.21 倍）
- Unicode 长度 64：字符切片 369.12 ns，字符串 650.58 ns，标量动态规划 4393.22 ns（加速 11.90 倍）
- Unicode 长度 128：字符切片 1620.96 ns，字符串 1163.87 ns，标量动态规划 18795.30 ns（加速 11.60 倍）
- Unicode 长度 255：字符切片 3309.11 ns，字符串 4949.59 ns，标量动态规划 72872.69 ns（加速 22.02 倍）
- 共享前缀 256 字节（位置 240 失配）：向量路径 6.69 ns，标量路径 95.93 ns（加速 14.33 倍）

## 特性

- 共享前缀与共享后缀先经 SIMD 剥离，UTF-8 字符串按字符边界收敛，减少核心计算长度
- 单位代价使用 Myers 位并行算法：短输入走单字路径，中等输入走栈上多字块，超长输入在启用 `alloc` 时回退堆分配
- 支持任意非负插删替权重与阈值截断，按真实对角线偏移约束带宽，正确处理零代价与非对称权重
- 纯安全 Rust 实现，零 `unsafe`，禁用 `alloc` 时仍可在栈容量内无分配运行

## 使用演示

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // 单位代价字节编辑距离（Myers 位并行）。
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD 共享前缀与共享后缀长度。
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 字符串 Unicode 编辑距离。
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // 对齐 PostgreSQL 语义的加权 Levenshtein 距离。
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // 拒绝负数权重。
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## 接口说明

- `Cost`：非负操作权重结构体，包含 `ins`、`del`、`sub` 字段及 `UNIT`、`new`、`try_new`、`is_unit`
- `Error`：错误枚举，涵盖 `NegativeCost`、`InputTooLong`、`Overflow`，实现 `Display` 与 `core::error::Error`
- `edit_bytes`：单位代价字节切片编辑距离（需启用 `alloc` 特性）
- `try_edit_bytes`、`try_edit_chars`、`try_edit_str`：可返回错误的单位代价编辑距离，支持无分配 `no_std` 调用
- `try_distance_bytes`、`try_distance_chars`、`try_distance_str`：任意非负权重下的精确加权编辑距离
- `try_distance_bytes_less_equal`、`try_distance_chars_less_equal`、`try_distance_str_less_equal`：带阈值截断的加权编辑距离，返回 `min(distance, max_d + 1)`
- `common_prefix_len`、`common_suffix_len`：基于向量指令计算最长共享字节前缀与后缀长度
