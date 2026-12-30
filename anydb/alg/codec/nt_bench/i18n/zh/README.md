# nt_bench

评估解析器与序列化库时，只统计耗时无法反映堆分配带来的内存压力。

`nt_bench` 为 [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) 与 [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt) 提供对照基准。

以 [`nested-text`](https://docs.rs/nested-text) 为基线，同步测量平均耗时与每次操作的堆分配次数。

基准结束前交叉校验反序列化与序列化回环结果，确保对比双方语义一致。

## 使用

```bash
cargo run --profile bench -p nt_bench
```

样本在内存中生成：200 条嵌套字典，每项包含两个字符串、一个三元素列表与一个两键子字典（其中 `desc` 为三行多行值）。

每项操作先预热 10 次，再计时 200 轮，打印平均耗时与单次操作分配次数。

## 性能对比

`aarch64` 实测，`--profile bench`（`opt-level = 3`、`lto = "fat"`、`codegen-units = 1`）：

| 操作             | 本次实现                       | [`nested-text`](https://docs.rs/nested-text) | 分配次数        |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| 语法校验         | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849     |
| 解析为值树       | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849   |
| 反序列化（拥有） | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682 |
| 反序列化（借用） | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682   |
| 序列化           | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415     |

绝对耗时随硬件与编译参数变化，横向比较倍数更有参考价值。

## 说明

- 基线采用 `nested-text` 的 `loads`、`from_str` 与 `to_string`，与本仓处于相同优化构建配置。
- 分配次数通过 `GlobalAlloc` 包装器统计，`alloc` 与 `realloc` 均计一次。
- 样本在内存中生成，不读写磁盘，排除文件读写干扰。
- 结束前校验两种实现反序列化结果一致、借用版与拥有版逐字段相同，且序列化输出可回环解析。
