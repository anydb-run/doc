# ordkey

面向存储引擎、索引层与对象元数据的保序双射元组键编码库，支持 `no_std` 与纯安全 Rust，借助 [fearless_simd](https://crates.io/crates/fearless_simd) 加速零字节扫描与按位取反。

满足单射性、无前缀性与严格保序同构，任意元组拼接均可唯一可逆解码，不含启发式分隔符或截断猜测。

## 特性

- 固定宽度数值全序映射：覆盖无符号整数、符号位翻转有符号整数、IEEE-754 全序浮点与布尔值，同时支持按位取反的严格降序变体
- 变长字节零转义编码：升序将 `0x00` 转义为 `0x00 0xFF` 并以 `0x00 0x00` 终结，常规无零字节输入仅增加 2 字节开销，降序为其精确按位补码
- 精确前缀上界：`prefix_end` 与 `bytes_prefix_bounds` 计算最小互斥上界，全 `0xFF` 输入显式返回 `None`，避免静默回绕
- 严格规范解码：`KeyCursor` 与字节解码器拒绝截断、非法转义、非法布尔值与尾部脏字节
- 零 `unsafe` 实现，可在 `no_std` 加 `alloc` 环境运行

## 使用演示

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // 编码复合对象版本元组：(域标签, 桶编号, 对象键, 降序时间戳)。
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // 计算精确半开前缀区间，支撑分隔符折叠跳扫。
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## 接口说明

- `KeyEncoder`：链式元组编码器，支持基础类型升序与降序变体、终结字节串与未终结前缀写入
- `KeySink`：编码器输出抽象，默认实现 `Vec<u8>`
- `KeyCursor`：零拷贝顺序解码器，`finish` 严格校验无尾部残留字节
- `encode_bytes`、`encode_bytes_prefix`、`encode_bytes_desc`、`encode_bytes_desc_prefix`、`decode_bytes`、`decode_bytes_desc`：独立字节字段编解码函数
- `prefix_end`、`prefix_end_into`、`prefix_end_in_place`、`next_key`、`bytes_prefix_bounds`：精确半开前缀上界、原地递增、直接后继与区间计算函数
- `encode_*_arr`、`encode_*_desc_arr`、`decode_*_arr`、`decode_*_desc_arr`：定长栈数组零分配编解码函数
- `first_byte`、`first_zero`、`last_non_byte`、`invert_copy`：向量化字节扫描与按位取反辅助函数
- `Error`：编码与解码错误枚举，实现 `Display` 与 `core::error::Error`
