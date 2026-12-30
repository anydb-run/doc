# fsst_str

基于 FSST 静态符号表算法的短字符串压缩库，支持单条独立解压与无标准库环境。

适合 URL、文件路径、租户键与日志字段等重复度高的短文本。

借助 [fearless_simd](https://crates.io/crates/fearless_simd) 扫描转义字节，在无转义数据块上走无分支符号拷贝路径。

${ ./bench.md }

## 特性

- 单条短字符串随机解压，无需解压整块数据
- 多轮迭代训练静态符号表，按收益筛选高频短串
- 确定性紧凑符号表序列化与严格格式校验，损坏输入返回错误而不触发崩溃
- 转义扫描采用可移植安全 SIMD，默认启用运行期指令集探测，关闭默认特性后可在无标准库环境下使用
- 零不安全代码，零额外运行期依赖

## 使用演示

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // 从样本训练静态符号表
  let compressor = Compressor::train(&sample_li);
  // 序列化符号表并严格校验反序列化
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // 复用输出缓冲区执行压缩与解压
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## 接口说明

### Compressor

- `train`：接收样本切片，执行多轮迭代训练并构建压缩器
- `compress`：清空输出缓冲区后写入压缩字节流，便于循环复用
- `compress_vec`：压缩并返回新分配的字节数组
- `decompressor`：生成共享同一符号表的独立解压器
- `symbol_count`：返回当前符号表收录的符号数

### Decompressor

- `to_bytes`：将符号表导出为确定性字节序列
- `from_bytes`：校验魔数、版本、长度与载荷边界后加载符号表
- `decompress`：清空输出缓冲区后执行单条独立解压
- `decompress_vec`：解压并返回新分配的字节数组
- `symbol_count`：返回当前符号表收录的符号数

### Error

- `InvalidFormat`：魔数、版本或尾部字节布局不合法
- `Truncated`：表元数据、表载荷或转义字节流被截断
- `InvalidSymbolCode`：压缩流引用了超出当前符号表范围的编码
- `InvalidTable`：序列化符号表声明了非法符号长度

## 当前状态

本包保留并纳入近期主线接线，用于冷列短文本块压缩。

主仓接线任务见外层看板 `R2L1_10`，落地后由分级压缩编解码按列类型选择本包。
