# ec_simd

面向对象存储的系统型 Reed–Solomon 纠删码。写入时保留原始数据分片，生成校验分片。读请求遇到磁盘离线时，可只恢复所需的字节范围。后台修复可一次补齐所有缺片。

## 使用

按数据片在前、校验片在后的顺序传入分片。示例中，数据片 `b` 和校验片 `q` 不可用。

```rust
use ec_simd::{Codec, Result};

fn main() -> Result<()> {
  let codec = Codec::new(3, 2)?;
  let mut a = [0x11; 4096];
  let b = [0x22; 4096];
  let mut c = [0x44; 4096];
  let mut p = [0; 4096];
  let mut q = [0; 4096];
  codec.encode(&[&a, &b, &c], &mut [&mut p, &mut q])?;

  // 降级读只恢复请求范围，跳过缺失的校验片。
  let mut out = [0; 512];
  let present = [true, false, true, true, false];
  codec.reconstruct_data(
    &mut [
      &mut a[512..1024],
      &mut out,
      &mut c[512..1024],
      &mut p[512..1024],
      &mut [],
    ],
    &present,
  )?;
  assert_eq!(out, b[512..1024]);

  // 后台修复补齐两个分片。
  let mut data = [0; 4096];
  let mut parity = [0; 4096];
  codec.reconstruct(
    &mut [&mut a, &mut data, &mut c, &mut p, &mut parity],
    &present,
  )?;
  assert_eq!(data, b);
  assert_eq!(parity, q);
  Ok(())
}
```

## 写入与读取

- `Codec::new(k, p)` 指定数据片数和校验片数，两者均为正数且总和不超过 255。实例可跨条带复用。
- `encode` 要求所有分片等长。末尾不足一条带时，由调用方填充并记录原始长度。
- `reconstruct_data` 用于降级读。所有可用分片和目标缓冲区须覆盖片内同一范围。将未读取或校验失败的分片标为 `false`。不需要恢复的缺片传空切片，校验片保持不变。
- `reconstruct` 用于修复，所有缺片都要提供等长的可写缓冲区。缺片总数超过 `p` 时，两种恢复接口都返回 `TooManyMissing`。

纠删码无法识别被误标为可用的坏片。读取时先核验分片校验和，范围读需覆盖相应的校验单元。

## 存储格式

使用 GF(2⁸)，本原多项式为 `0x11d`。数据列 `j` 的坐标为 `z = p + j`，校验行 `i` 的系数为 `z / (i XOR z)`，除法在有限域中进行，行列从零开始。

首个校验片为全部数据片的异或。此格式与未归一化的旧校验片不兼容。对象元数据应记录编码格式、分片布局与条带大小。迁移时需用完整数据重新生成校验片。

## 计算开销

构造、编码与恢复均无堆分配。通用恢复路径用固定大小的栈数组保存坐标和权重，按缺片位置直接计算恢复系数。

每片处理 `L` 字节，缺失 `d` 个数据片，输出 `r` 个分片。

- 编码耗时 O(k + p + kpL)。
- 恢复耗时 O(k + p + kd + krL)。仅缺一个数据片且首个校验片可用时，恢复该片只需异或。
- [fearless_simd](https://crates.io/crates/fearless_simd) 提供向量运算。底层接口 `mul_slice`、`mul_add_slice` 和 `xor_slice` 只处理输入输出重叠长度内的前缀。
