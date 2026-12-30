# ihash

基于 AES 轮函数的跨平台非加密哈希库，支持扩展输出与可寻址流密码。

在 6 台 `x86_64` 与 `aarch64` 主机实测中，全长度切片吞吐位居 16 个参测算法首位、`HashMap` 在通过质量检验的算法中位居首位，且 32 / 64 / 128 / 256 位全部零失败通过 [smhasher3](https://crates.io/crates/smhasher3) 20 套统计质量检验（非密码学用途，不提供密码学抗碰撞保证）。

通用非加密哈希常面临两类工程取舍：

- 只追求哈希表速度的实现，不保证跨架构结果一致。
- 仅面向硬件指令集的实现，无法在 WebAssembly 或无 AES 扩展环境下编译。

`ihash` 提供 32 / 64 / 128 / 256 位前缀一致摘要、任意长度流式密钥流与 8 字节哈希表状态。

输出在 `x86_64`、`x86`、`aarch64`、内置标量 T-table 后备（[soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)）与纯 CPU 软件向量（[fearless_simd](https://docs.rs/fearless_simd)）间逐位相等，支持 `#![no_std]` 与 C ABI 导出。

${ ./bench/overview.md }

## 使用

完整示例代码见 [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs)，运行命令：

```bash
cargo run -p ihash --example basic --all-features
```

```rust
use std::hash::Hasher;

#[cfg(feature = "cpu")]
use ihash::cpu;
use ihash::{
  HashMap, HashMapExt, HashSet, HashSetExt, IHasher, Stream, hash_xof, hash32, hash64, hash128,
  hash256, seed,
};

fn main() {
  let msg = b"Hello World";

  // Seedless default API (deterministic & bit-exact across x86_64, aarch64, and pure CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // Explicit seed API lives under `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Seekable stream cipher (default unseeded key or seeded keystream).
  let mut buf_li = *b"fast non-cryptographic stream cipher";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("stream  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Stateful Hasher and standard-style HashMap / HashSet.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hasher  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "map/set = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Optional pure-CPU SIMD fallback (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### 编译配置

推荐在项目或工作区根目录的 `.cargo/config.toml` 中开启硬件 AES 与基础 SIMD 特性：

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

为什么需要开启？

- Rust 默认仅按最低公共指令基线编译，未开启 `+aes` 时硬件 AES 需经运行期函数指针表分派，编译器无法将其内联进 `HashMap` 探测循环与 `<= 128 B` 短键调用点。
- 开启后 `0..=128 B` 可跨 crate 直接内联为原生 AES 指令；启用 `std` 时 `x86_64` 对 `> 128 B` 仍按运行期探测自动升级至 `AVX + AES`、`AVX2 + VAES` 或 `AVX-512F + VAES`。
- 硬件普及度：Intel Westmere（2010）、AMD Bulldozer（2011）及之后 `x86_64`，以及主流服务器与桌面/移动端 `aarch64` 处理器均原生配备硬件 AES。
- 无硬件 AES 环境：省略 `rustflags` 即可自动走内置标量 T-table 后备，`RISC-V` 与 `WebAssembly` 无需额外配置；如需纯 CPU 软件向量加速，可启用特性 `cpu` 并调用 `ihash::cpu`。

## 接口

### 无种子默认接口

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`：`Stream::new(data)`、`Stream::from_root(root)`、`root()`、`position()`、`seek(pos)`、`fill(out)`、`xor_keystream(buf)`，启用 `std` 时实现 `std::io::Read`
- `IHasher`：`new()`、`finish_u128()`，实现 `core::hash::Hasher`
- `IBuildHasher`：`new()`、`default()`（`std` 下为每线程随机独立种子，`no_std` 下回退种子 `0`）
- `HashMap<K, V>`、`HashSet<T>`、`Entry`、`OccupiedEntry`、`VacantEntry`、`HashMapExt`、`HashSetExt`（启用 `std` 时基于 `hashbrown` 提供，支持 `new()` 与 `with_capacity(cap)`）

### 显式种子模块

传入固定 `u64` 种子时调用 `ihash::seed` 下的对应函数：

- `seed::hash32(data, seed)`、`seed::hash64(data, seed)`、`seed::hash128(data, seed)`、`seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`、`seed::keystream(seed)`（由 `hash256(&[], seed)` 派生）
- `seed::hasher(seed)`、`seed::build_hasher(seed)`、`seed::hash_map(seed)`、`seed::hash_set(seed)`（后二者需 `std`）

### 纯软件后备与 C 接口

- `ihash::cpu`（需特性 `cpu`）：镜像根模块全部函数、`Stream`、`IHasher`、`IBuildHasher`、`HashMap` / `HashSet`（需 `std`，共用根模块 `HashMapExt` / `HashSetExt`）与 `cpu::seed` 子模块，并为自由函数、`Stream`、`IHasher`、`IBuildHasher` 与带种子集合构造提供指定 `fearless_simd::Level` 的 `*_with_level`、`with_level` 与 `from_root_with_level` 入口。
- `ihash::c`（需特性 `c`）：导出与头文件 [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) 一致的 C ABI 符号（`ihash_hash32`、`ihash_hash64`、`ihash_hash128`、`ihash_hash128_out`、`ihash_hash256`、`ihash_hash_xof`、`ihash_xor_stream` 及对应 `*_seed` 入口），可执行 `cargo rustc -p ihash --release --features c --crate-type staticlib` 构建静态库。

## 特性开关

- `std`（默认开启）：启用 `HashMap` / `HashSet`、运行期指令集分派、`std::io::Read` 与每线程随机哈希表种子。关闭后处于 `#![no_std]` 环境。
- `cpu`：启用 `ihash::cpu` 纯软件 AES + SIMD 后备实现。
- `c`：导出 `ihash::c` 稳定 C ABI 符号。

## 扩展输出与可寻址流

### 前缀一致与随机定位

传统哈希只返回固定长度整数，需要更多伪随机字节时往往要加盐重算。`ihash` 将输出扩展为任意长度字节流：

- 前缀逐位相等：`hash32`、`hash64`、`hash128`、`hash256` 分别与 `hash_xof` 及 `Stream` 输出的前 4、8、16、32 字节逐位相等，同一输入的多位宽摘要可一次截取、无需重算。
- 常数时间定位：`Stream::seek(pos)` 直接按块号计算任意字节偏移的密钥流或就地异或解密，无需顺序生成前置字节。

### 适用场景

- 单摘要派生多组参数：一次计算 `hash256` 或读取 `hash_xof`，切分出布隆过滤器多组索引、权重表或初始化向量。
- 分片流式混淆与并发读取：多线程持同一 256 位根节点 `seek` 至各自偏移并行执行 `xor_keystream`。
- 确定性压测与语料生成：通过 `Stream` 流式生成 GB 级可复现伪随机载荷，免去整块内存预分配。

`Stream` 面向高速非密码学流混淆场景；需要密码学机密性与抗攻击保证时应选用标准密码学套件。

## 选型对比

选型除吞吐外，还需评估输出位宽、跨端一致性与结构体体积。

### 输出位宽与流式扩展

| 算法     | 输出位宽            | 扩展输出 | 输出流随机定位 |
| -------- | ------------------- | -------- | -------------- |
| ihash    | 32 / 64 / 128 / 256 | 支持     | 支持           |
| gxhash   | 32 / 64 / 128       | 不支持   | 不支持         |
| lanehash | 64 / 128            | 不支持   | 不支持         |
| xxh3     | 64 / 128            | 不支持   | 不支持         |
| foldhash | 64                  | 不支持   | 不支持         |
| ahash    | 64                  | 不支持   | 不支持         |
| fxhash   | 32 / 64             | 不支持   | 不支持         |

32 / 64 位适合内存哈希表与分片取模；持久化内容寻址、内容分块去重或十亿级对象缓存建议选用 128 / 256 位。

`ihash` 通过编译期常量泛型裁剪高半区轮次，短摘要调用零额外轮次开销。

### 跨平台一致与运行环境

| 算法     | 跨平台一致           | 无硬件 AES 后备 | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash    | 硬件 / 软实现 / 标量 | 支持            | 支持         |
| gxhash   | 同主版本硬件间一致   | 编译失败        | 支持         |
| lanehash | 跨平台一致           | 支持            | 支持         |
| xxh3     | 跨平台一致           | 支持            | 支持         |
| foldhash | 不保证               | 支持            | 支持         |
| ahash    | 不保证               | 支持            | 支持         |
| fxhash   | 不保证               | 支持            | 支持         |

`foldhash`、`ahash` 与 `fxhash` 面向单进程内存哈希表，不保证跨架构摘要相等；持久化索引校验与跨端缓存分片需跨平台逐位一致。

### 状态体积与哈希表开销

以下为各库流式哈希器与表种子状态在 64 位目标下的结构体大小（单位：字节；`ahash` 软回退下流式状态为 32 字节，启用 `x86_64` 硬件 AES 时为 48 字节；`xxh3` 自定义种子/密钥时构造器与流式状态分别升至 216 与 576 字节）：

| 算法     | 流式状态 | 表种子状态 |
| -------- | -------: | ---------: |
| ihash    |        8 |          8 |
| gxhash   |       16 |         16 |
| lanehash |       48 |         24 |
| xxh3     |      384 |          0 |
| foldhash |       48 |          8 |
| ahash    |       32 |         32 |
| fxhash   |        8 |          0 |
| std      |       72 |         16 |

`IBuildHasher` 与 `IHasher` 均只占 8 字节，维护海量小表时元数据内存占用更低，且热路径可直接保留在单个 64 位通用寄存器中。

${ ./bench/quality.md }

## 设计原理

`ihash` 综合 [gxhash](https://docs.rs/gxhash) 的单指令 AES 轮函数扩散、[lanehash](https://crates.io/crates/lanehash) 的多路并行条带与 [foldhash](https://docs.rs/foldhash) 的单寄存器状态折叠，确保每 16 字节输入至少经历一轮 AES 状态变换。

编译期由固定主种子经 `SplitMix64` 生成全部轮常数与 16 路初始密钥并打包于 64 字节对齐的只读常数表 `TBL`；针对无种子快路径，`TBL` 预展开 `sv0 = F(fin_li[6])` 与预异或密钥 `lane_sv0_li[i] = lane_li[i] ^ sv0`，省去每次调用的种子展开。

下文以 `F(x) = MixColumns(ShiftRows(SubBytes(x)))` 表示完整无密钥 AES 轮，`FL(x) = ShiftRows(SubBytes(x))` 表示省去列混合的末轮 AES，以 `+` 表示两条 64 位通道的回绕向量加法 `u64x2::wrapping_add`，四列广播长度键记作 `lk = [len32; 4]`（`> 2048 B` 时将高 32 位折叠为 `(len as u32) ^ ((len >> 32) as u32)`）。

### 分级吸收

| 长度档位       | 并行路数 | 吸收与混合结构                                                                                                                                                                                                                                  |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`     |        1 | `16 B` 整块加载、`8..=15 B` 首尾双 8B、`4..=7 B` 首尾双 4B、`1..=3 B` 采样 `[0, len >> 1, len - 1]`、`0 B` 取零向量；有种子先展开 `sv = F([seed, seed] ^ c)`，算 `u = F(F(b ^ sv) ^ lk)`，再经前馈输出 `lo = F(u) + u`                          |
| `17..=32 B`    |        2 | 两路并行吸收首尾 16B 得 `a = F(b0 ^ k0)` 与 `c = F(b1 ^ k1)`，第 0 路先混入 `lk` 经一轮 `F` 后与第 1 路合并：`u = F(F(a ^ lk) ^ c)`，前馈输出 `lo = F(u) + u`                                                                                   |
| `33..=64 B`    |        4 | 四路并行吸收首尾各 32B（`[ptr, ptr+16, end-32, end-16]`）得 `l_i = F(b_i ^ key_i)`，进入 4 路非对称终结器                                                                                                                                       |
| `65..=128 B`   |        4 | 首轮四路吸收前 64B `head[0..4]`，次轮第 `i` 路以对称槽位 `tail[i ^ 2] + head[i ^ 2]`（`tail = end - 64`）为输入吸收一轮 `F`，零额外 AES 轮消除稀疏键与重叠字节差分对消                                                                          |
| `129..=512 B`  |        4 | `129..=192 B` 走 3 条带快路径；其余按 64B 条带交替正序与半宽换槽 `i ^ 2` 吸收，尾段处理 `end - 128` 与 `end - 64` 后归并                                                                                                                        |
| `513..=2048 B` |        8 | 以 128B 为步长、64B 交替半组吸收，尾段在 `end - 128` 做 32B 换槽 `i ^ 2`，按 `p_i = F(A_i) ^ A_{i+4}`（`A_i` 为各路吸收后状态）归并至 4 路                                                                                                      |
| `> 2048 B`     |       16 | 按 256B 条带交替跨组（`lo`/`hi` 互换半组）与正序吸收且始终按地址递增顺序读取；`x86` / `x86_64` 在 `> 32 KiB` 提前 768..1152 B 预取 L1 缓存；尾段 `end - 256` 换组吸收后两级折叠（`m_i = F(A_i) ^ A_{i+8}`，再 `p_i = F(m_i) ^ m_{i+4}`）至 4 路 |

### 非对称终结与高位派生

4 路状态 `[l0, l1, l2, l3]` 进入非对称终结器消除同构列线性消元与截断区分器：

1. 通道 0 执行无列混合末轮并与通道 2 异或：`q0 = FL(l0 ^ lk) ^ l2`（`aarch64` 单条 `aese` 省去 `aesmc`，`x86` 单条 `aesenclast`）。
2. 通道 1 经一轮 `F` 后与通道 3 做 64 位向量加法再按字节交织高低半区：`q1 = zip_u8(F(l1) + l3)`，打散列对齐与异或对消。
3. 合并双支并经算术 Davies-Meyer 前馈输出低 128 位：`s = F(q0) ^ q1`、`u = F(s)`、`lo = F(u) + u`。

256 位高半区 `hi` 由编译期常量泛型 `const HI: bool` 按需开启（`hash32` / `hash64` / `hash128` 编译期零开销裁剪），由 `lo`、混合状态 `mix`（4 路终结取 `q1`，`0..=16 B` 取 `sv`，`17..=32 B` 取第 1 路输出 `c`）、长度键 `lk` 与终结常数经 3 轮串联 AES 派生：`hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`。

### 扩展输出与流密码

`hash_xof` 与 `Stream` 以 `hash256` 输出的 32 字节作为根节点 `root`：

- 偏移 `0..32` 直接复制或异或 `root` 对应切片，从而保证与 `hash32` / `hash64` / `hash128` / `hash256` 逐位前缀一致。
- 第 32 字节起按 16 字节块运行 3 轮简化 AES-CTR：块号 `blk = (pos - 32) / 16` 构造计数器 `(blk, blk.wrapping_mul(M_CTR))`，由 `root` 与流常数派生 3 组轮密钥 `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`、`rk1 = root[16..32] ^ STREAM_FIN`、`rk2 = root[0..16] ^ STREAM_KEY`，经 2 轮 `F` 与 1 轮 `FL` 后终结异或 `rk0` 输出。
- 硬件路径按 8 路 128 位（`aarch64` NEON / `x86_64` AES-NI）、4 路 128 位（32 位 `x86`）或 4 路宽向量（`VAES256` 每次 8 块、`VAES512` 每次 16 块）并行计算，直接支持任意偏移跳转。

### 硬件适配与软件后备

- 双语义 AES 融合：编译期通过 `AesMode` 区分 `PreXor`（`aarch64` 原生 `aese + aesmc` 宏融合与标量 T-table）与 `PostXor`（`x86` / `x86_64` 原生 `aesenc` / `aesenclast`）异或融合顺序，热循环不引入额外异或指令。
- 静态内联与运行期分派：`std` 下按需分派至 `AVX-512F + VAES`、`AVX2 + VAES`、`AVX + AES`、`SSE2 + AES`、`ARMv8 AES + NEON` 或标量 T-table；`x86` / `x86_64` 编译期开启 `+aes,+sse2` 时，`0..=128 B` 直接内联，`> 128 B` 仍按运行期探测自动升级至更宽后端。
- 纯软件向量（[ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)）：`<= 128 B` 走 64 字节对齐 4×1 KiB 标量 T-table（[soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)）；`129..=2048 B` 走 4 / 8 路条带分块，`> 2048 B` 按每批 32 组双条带对 4 组 64B 状态切片就地轮换推进 16 路状态以消除寄存器溢出；`>= 64 B` 流式输出走 4 块并行 3 轮 SIMD CTR；基于 [fearless_simd](https://docs.rs/fearless_simd) 零平台条件编译分派，宽字节查表后端（NEON `TBL4`、AVX-512、WASM）走全表 S-box，AVX2 / SSE4.2 走 `GF((2^4)^2)` 复合域塔式查表，无硬件字节洗牌时自动回退标量 T-table，结果逐位一致。

### 哈希表状态与种子隔离

`IHasher` 将流式状态压缩为单个 8 字节 `u64`：定长整数与 `0..=64 B` 切片写入走 64×64->128 位折叠乘法快路径，`> 64 B` 切片写入回退至主 AES 64 位路径（128 位输出 `finish_u128` 对状态再做一次折叠乘法生成高 64 位）。

启用 `std` 时，`IBuildHasher::default()` 从线程局部 `RandomState` 初始化的种子槽位执行无锁黄金比例步进并折叠派生每表独立种子，在保持 8 字节状态体积的同时抵御跨键/跨表哈希洪水（对照测试见 [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)）。

${ ./bench/detail.md }
