# xor_filter

静态 Binary Fuse 过滤器，给 LSM 的 SST 分区过滤层用。

写入时把键哈希成 `u64` 建表；读取只回答“肯定不存在”或“可能存在”，没有假阴性。8 位指纹在 100 万键时约 9 bits/key，误报率约 0.4%，每次查询 3 次内存访问。

不依赖 `std`，只用 `alloc`。过滤器不自描述：描述符、键数、指纹数组就是全部内容，魔数、头、字节序和校验和由外层 SST 页槽负责。读取端可以直接借用缓存块中的指纹，不需要解码整个过滤器。

## 性能

100 万键，10 万次查询，Apple M2 Max，release 构建。速度表用吞吐表示，单位是每秒百万次操作，越高越好；内存表仍是越低越好。预哈希路径接收上层已经算好的 `u64`，ihash key 路径从原始键开始哈希。

<!-- BENCH:BEGIN -->

![性能对比](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| 实现 | 构建 M keys/s | 命中 M query/s | 未命中 M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（预哈希） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（缓存视图） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| 实现 | bits/key | 误报率 | 内存 |
| --- | ---: | ---: | ---: |
| xor_filter（预哈希） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### 跨平台向量加速对比

使用 `cargo +nightly bench -p xor_filter --bench simd` 在 Apple M2 Max 上实测（262144 键、10 万次查询，所有向量与标量路径结果完全一致）：

- `FastLocalBloom` 命中：标量 197.35 M query/s，向量 368.69 M query/s，批量 405.07 M query/s
- `FastLocalBloom` 未命中：标量 72.76 M query/s，向量 379.43 M query/s，批量 429.46 M query/s
- `Ribbon` 7 位命中：标量 22.09 M query/s，向量 93.79 M query/s，批量 110.89 M query/s
- `Ribbon` 7 位未命中：标量 22.57 M query/s，向量 93.92 M query/s，批量 112.53 M query/s
- `Ribbon` 8 位命中：标量 26.56 M query/s，向量 175.78 M query/s，批量 247.82 M query/s
- `Ribbon` 8 位未命中：标量 26.70 M query/s，向量 175.50 M query/s，批量 253.93 M query/s
- `Bf8` 批量探测：命中 1046.87 M query/s，未命中 982.24 M query/s

“预哈希”表示输入已经是 `ihash::hash64` 的 `u64`，过滤器只做一次按 seed 的位旋转，不再计算完整哈希。与 `xorf`、`xorfilter-rs` 对比时看这一行，三者都只测过滤器本身。“ihash key”包含每个键的哈希成本，代表从原始键字节进入过滤器的端到端耗时。

查询路径每个键固定 3 次指纹读取、3 次 XOR、一次比较，没有分支。4 路批量查询把 12 次读取交错排列，小分区在 L1 中时比逐条查询快约 10%。

构建时指纹数组零初始化，未分配的槽保持 0，省掉一次全数组填充。构建失败重试最多 1000 次，每次只重置计数数组、槽占用标记与指纹数组，不重新分配。

分区构建时，4K 键约 11 bits/key，32K 键约 9.75 bits/key，64K 键约 9.5 bits/key，1M 键约 9.0 bits/key；4K 到 64K 的查询吞吐基本不变。连续存放可取 64K 键；按 4 KiB 槽存放时取 32K 键，3 KiB 探测窗口最多跨 2 个槽，64K 恒跨 2 个槽。

对比对象是 [xorf 0.13](https://crates.io/crates/xorf) 与 [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs)。`Xorfilter` 0.2.2 与 `xorfilter-rs` 使用同一个库名，`fusefilter` 0.1.0 无法在当前 nightly 编译，两者未纳入自动基准。

`./bench.sh` 会跑 Criterion、读取 `target/criterion`、生成 SVG 并替换上面的表格和图片。上传失败时保留 `i18n/zh/bench.svg` 本地文件。

## 使用

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

同一个键在写入与查询时必须使用同一个哈希函数。键接口固定使用 `ihash::hash64`。如果上层已经算过这个哈希，就走预哈希接口复用，避免第二次哈希。

## 接口

### 构建

- `Bf8::from_keys(&keys)`：接受原始键，内部用 `ihash::hash64` 哈希、排序、去重。
- `Bf8::try_from_hashes(&hash_li)`：接受任意顺序的 hash，内部排序去重，适合上层已经算好 hash 的场景。
- `Bf8::from_sorted_hashes(&hashes)`：要求严格递增，省掉排序与拷贝，适合 SST 构建阶段已经有序的 hash。
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`：从调用方拥有的描述符与指纹重建 owned 过滤器。调用方必须先校验外层 crc32 与长度。
- `Scratch::with_capacity(key_n)` 预留可复用暂存。`from_keys_with`、`try_from_hashes_with`、`from_sorted_hashes_with` 复用同一份暂存，避免每个分区重复分配 peeling 数组。暂存不序列化，纯构建数组约 26 B/key，含 hash 缓冲约 34 B/key。
- `FastLocalBloomBuilder::with_key_count(key_cnt)`（或 `with_key_count_and_bits`）：面向流式单遍构建的 64 字节对齐块式布隆过滤器构建器；调用 `push_hash` 直接置位且不缓存完整哈希数组，`finish()` 在空输入时返回 `None`，可用 `byte_len_for_keys` 提前估算分配字节数。

### 查询

- `contains(hash)`：查询已经哈希好的 `u64`，不会再次哈希。
- `contains_key(key)`：查询原始键，内部用 `ihash::hash64` 哈希。
- `contains_keys(keys, out)`：批量查询原始键，每个键只哈希一次，4 路交错。
- `contains_batch(hashes, out)`：批量查询预哈希值，结果写入 `out`。
- `contains_batch_vec(hashes)`：批量查询预哈希值，返回新分配的 `Vec<bool>`。

批量接口只处理 `keys` 与 `out` 的公共前缀，超出的条目保持原值。

### 借用与重建

- `as_ref()`：零拷贝借用过滤器。
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`：从缓存块中的描述符与指纹切片重建视图，只校验布局与长度。
- `Filter::from_parts` 接收 `Vec`，`Ref::from_parts` 接收切片；前者拥有指纹，后者借用。
- `desc()` 返回 `Desc`，`fingerprint_li()` 返回原始指纹数组。

`Bf8`、`Bf16`、`Bf32`、`Bf64` 是四种指纹宽度的别名。默认用 `Bf8`；需要更低误报率时用 `Bf16`，约 18 bits/key，误报率约 0.0015%。

### 槽式探测

SST 的指纹数组可以存在不连续的 4 KiB 裸槽里。此时不构造 `Ref`，直接用 `Desc` 探测：

- `Desc::probe::<T>(hash)` 返回 `Probe { fingerprint, index_li }`，三个下标落在三个连续段内，窗口为 `3 * seg_len`。
- 存储层用 `index * size_of::<T>()` 换算字节偏移，再除以 `slot_bytes` 得到槽号与槽内偏移，只加载覆盖窗口的槽（32K 通常 1 到 2 个，64K 最多 3 个），校验槽 crc 后读取三个指纹并 XOR。
- `Desc::fingerprint_len()` 返回指纹总数，用于校验槽覆盖范围。

按 Bf8 计，32K 键的分区 `seg_len` 为 1024，窗口 3 KiB，最多跨 2 个 4 KiB 槽；64K 键的分区窗口 6 KiB，恒跨 2 个槽（Bf16 窗口 12 KiB，跨 3 个槽）。

### 元信息

- `len()`：插入的 hash 数量。
- `is_empty()`：是否为空过滤器。
- `bits_per_key()`：每键占用的指纹位数。
- `bytes()`：指纹数组的字节数，不含外层头与校验和。

## 暴露格式

过滤器不写头，也不写魔数。外层 SST 页槽负责 kind、分区号、长度与 crc32，因此同一份指纹可以放进 SST 页、缓存或 mmap，不需要再次解码。

- `Desc`：`seed`、`seg_len`、`seg_count_len`
- `n`：插入的 hash 数量
- 指纹数组：`seg_count_len + 2 * seg_len` 个元素，宽度为 8、16、32 或 64 位
- 字节序与完整性：由外层决定，写入和读取必须一致

指纹数组长度由描述符唯一确定。`seg_len` 是不小于 4 的 2 的幂，最大 1048576；`seg_count_len` 是 `seg_len` 的整数倍。

空过滤器 `n` 为 0，指纹数组为空，仍然可以查询。

## 构建失败与损坏

Binary Fuse 构建在极端输入下可能失败，返回 `Error::BuildFailed`，不会 panic。分区构建失败时，把分区对半拆开重建；仍失败则该分区不建过滤器，读路径直接查数据页。不回退到 Bloom。

指纹内容损坏无法靠布局校验发现。读取端必须先校验外层 crc32，再调用 `Ref::from_parts`；跳过校验可能把存在的键误判为不存在。布局不一致返回 `Error::InvalidLayout` 或 `Error::LengthMismatch`。

实现依赖 [fearless_simd](https://crates.io/crates/fearless_simd)、[libm](https://crates.io/crates/libm)、[thiserror](https://crates.io/crates/thiserror) 与 [ihash](https://crates.io/crates/ihash)，均可用于 `no_std`。开启 `std` 特性时，`FastLocalBloom`、`FastBloom` 与 `Ribbon` 通过 `fearless_simd` 自动启用跨平台向量加速，未开启时回退到标量实现。
