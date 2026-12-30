# icode

面向 Rust 与 JavaScript 的列式二进制序列化库。

Rust 端无需依赖 `serde`，通过 `icode::Encode` 与 `icode::Decode` 派生编解码实现；JavaScript 端由 [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) 提供编解码与静态代码生成，与 Rust 端线格式互通。

产物采用确定性小端序编码格式，不同架构与字节序机器产出一致字节流。

在同一帧格式下，结构体尾部追加带默认值的字段后，新旧结构体可以相互读取。Rust 支持用 `&str` 借用输入中的字符串。

从旧帧格式升级时，先用旧解码器读出已有数据，再用新编码器重新编码。同步更新 Rust 和 JavaScript 两端。新旧格式并存时，用外部版本标识选择解码器，不能仅凭末字节判断格式。

## 性能评测

${ ./bench.md }

## 使用

### Rust

完整可运行代码见 [basic.rs](https://atomgit.com/anydb/alg-codec/blob/main/icode/examples/basic.rs)。

```rust
use icode::{Buffer, decode, encode};

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
enum Kind {
  Sensor,
  Gateway,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct Metric {
  id: u32,
  kind: Kind,
  label: String,
  value: f32,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct BorrowedLog<'a> {
  host: &'a str,
  code: u16,
}

// 未实现 Default 的类型，解码缺失时通过 `#[icode(default = ...)]` 初始化。
#[derive(Debug, PartialEq, Clone, Copy, icode::Encode, icode::Decode)]
struct Limit(u32);

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV1 {
  host: String,
}

// 保持原有字段顺序与类型不变，仅在结构体尾部追加新字段。
#[derive(Debug, Default, PartialEq, icode::Encode, icode::Decode)]
struct EndpointV2 {
  host: String,
  #[icode(default = 8080)]
  port: u16,
  #[icode(default)]
  tls: bool,
}

#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
struct ProfileV1 {
  name: String,
  endpoint: EndpointV1,
}

// 容器级 `#[icode(default)]` 为未单独指定的字段默认使用 Default::default()。
#[derive(Debug, PartialEq, icode::Encode, icode::Decode)]
#[icode(default)]
struct ProfileV2 {
  name: String,
  endpoint: EndpointV2,
  retry: u16,
  #[icode(default = "guest".to_owned())]
  role: String,
  #[icode(default = Limit(100))]
  quota: Limit,
  #[icode(skip, default = Limit(1))]
  local_limit: Limit,
  #[icode(skip)]
  cached: bool,
}

fn main() {
  // 1. 结构体与枚举基础编解码，派生 `icode::Encode` 与 `icode::Decode`
  let metric_li = vec![
    Metric {
      id: 1001,
      kind: Kind::Sensor,
      label: "temp".into(),
      value: 23.5,
    },
    Metric {
      id: 1002,
      kind: Kind::Gateway,
      label: "uplink".into(),
      value: 99.0,
    },
  ];
  let raw = encode(&metric_li);
  let back: Vec<Metric> = decode(&raw).unwrap();
  assert_eq!(metric_li, back);
  println!("encoded bytes: {}", raw.len());

  // 2. 复用 Buffer，减少跨调用堆分配
  let mut buf = Buffer::new();
  let reused = buf.encode(&metric_li).to_vec();
  let again: Vec<Metric> = buf.decode(&reused).unwrap();
  assert_eq!(metric_li, again);

  // 3. 零拷贝借用解码 `&'a str` 字段
  let log = BorrowedLog {
    host: "edge-01",
    code: 200,
  };
  let log_raw = encode(&log);
  let borrowed: BorrowedLog<'_> = decode(&log_raw).unwrap();
  assert_eq!(log, borrowed);

  // 4. 结构体尾部字段演进双向兼容（含嵌套结构体）
  let v1 = ProfileV1 {
    name: "node".into(),
    endpoint: EndpointV1 {
      host: "10.0.0.1".into(),
    },
  };
  let v1_raw = encode(&v1);
  let v2_from_v1: ProfileV2 = decode(&v1_raw).unwrap();
  assert_eq!(
    v2_from_v1,
    ProfileV2 {
      name: "node".into(),
      endpoint: EndpointV2 {
        host: "10.0.0.1".into(),
        port: 8080,
        tls: false,
      },
      retry: 0,
      role: "guest".into(),
      quota: Limit(100),
      local_limit: Limit(1),
      cached: false,
    }
  );

  let v2 = ProfileV2 {
    name: "worker".into(),
    endpoint: EndpointV2 {
      host: "10.0.0.2".into(),
      port: 9000,
      tls: true,
    },
    retry: 3,
    role: "admin".into(),
    quota: Limit(500),
    local_limit: Limit(8),
    cached: true,
  };
  let v2_raw = encode(&v2);
  let v1_from_v2: ProfileV1 = decode(&v2_raw).unwrap();
  assert_eq!(
    v1_from_v2,
    ProfileV1 {
      name: "worker".into(),
      endpoint: EndpointV1 {
        host: "10.0.0.2".into(),
      },
    }
  );
}
```

接口与派生特性说明：

- `encode` / `decode`：单次序列化与反序列化入口。
- `Buffer`：跨次复用内部列缓冲区与编码器状态，避免重复内存分配。
- `Encode` / `Decode<'a>` / `DecodeOwned`：支持派生宏生成的编解码 trait，禁用默认 `derive` 特性时仅编译核心接口与手动实现。
- `#[derive(icode::Encode, icode::Decode)]`：支持具名结构体、元组结构体、单元结构体与枚举，并支持带借用生命周期参数。

### JavaScript

JavaScript 端通过 [@i18n.site/icode](https://www.npmjs.com/package/@i18n.site/icode) 提供编解码，完整示例见 [basic.js](https://atomgit.com/i18n-site/rs/blob/main/icode.js/examples/basic.js)。

```js
import {
  bool as boolE,
  def as defE,
  enu as enuE,
  enuVal as enuValE,
  f32 as f32E,
  str as strE,
  struct as structE,
  u16 as u16E,
  u32 as u32E,
  vec as vecE
} from '@i18n.site/icode/encode.js'
import {
  bool as boolD,
  def as defD,
  enu as enuD,
  enuVal as enuValD,
  f32 as f32D,
  str as strD,
  struct as structD,
  u16 as u16D,
  u32 as u32D,
  vec as vecD
} from '@i18n.site/icode/decode.js'
import { DEF, ENUM, STR, STRUCT, U16, VEC } from '@i18n.site/icode/const.js'
import gen from '@i18n.site/icode/gen.js'

// 1. 直接使用组合子进行列式编码与解码
const metricE = structE([u32E, enuE(2), strE, f32E]),
  metricD = structD([u32D, enuD(2), strD, f32D]),
  listE = vecE(metricE),
  listD = vecD(metricD),
  metric_li = [
    [1001, 0, 'temp', 23.5],
    [1002, 1, 'uplink', 99.0]
  ],
  raw = listE(metric_li)

console.log('decoded metrics:', listD(raw))

// 2. 结构体尾部字段演进双向兼容
const endV1E = structE([strE]),
  endV1D = structD([strD]),
  endV2E = structE([strE, defE(u16E, 8080), boolE]),
  endV2D = structD([strD, defD(u16D, 8080), boolD]),
  v1_raw = endV1E(['10.0.0.1']),
  v2_raw = endV2E(['10.0.0.2', 9000, true])

console.log('v2 reads v1:', endV2D(v1_raw))
console.log('v1 reads v2:', endV1D(v2_raw))

// 3. 稀疏数组枚举（空洞表示无载荷变体）
const eventE = enuValE([, , [u32E, strE]]),
  eventD = enuValD([, , [u32D, strD]]),
  ev_raw = eventE([2, 42, 'ready'])

console.log('sparse enum:', eventD(ev_raw))

// 4. 基于数值描述生成按需导入的 JS 编解码模块
const schema = {
    Kind: [ENUM, ['Sensor', 'Gateway']],
    Endpoint: [
      STRUCT,
      [
        ['host', STR],
        ['port', [DEF, U16, 8080]],
        ['tags', [VEC, STR]]
      ]
    ],
    Node: [
      STRUCT,
      [
        ['kind', 'Kind'],
        ['tags', [VEC, STR]],
        ['endpoint', 'Endpoint']
      ]
    ]
  },
  file_li = gen(schema)

console.log(
  'generated files:',
  file_li.map(([path]) => path + '.js')
)
```

JavaScript 模块说明：

- `@i18n.site/icode/encode.js` / `@i18n.site/icode/decode.js`：编解码分离为独立组合子，结构体、元组与枚举载荷均映射为位置数组，配合打包器按需摇树优化。
- `@i18n.site/icode/const.js` / `@i18n.site/icode/gen.js`：以数值类型描述生成静态 JS 编解码模块，并由命令行 `icode2js` 批量输出。
- 完整类型列表、错误码与代码生成说明见 [icode.js 文档](https://atomgit.com/i18n-site/rs/tree/main/icode.js)。

## 结构演进与兼容

结构体按位置匹配字段。保持已编码字段的顺序、类型和编码方式不变，在尾部追加带默认值的字段即可跨版本读取。此规则对嵌套结构体和集合中的结构体同样适用。

- 新结构体读取旧数据时，仅为缺少的尾列填充默认值。已声明存在的列被截断时返回错误。
- 旧结构体读取新数据会跳过未知尾列，重新编码时会丢弃这些列。需要保留扩展字段时，应由了解完整结构的程序写回。
- 同类型字段调换顺序可能静默改变含义。普通元组和枚举载荷没有独立结构体边界，需要扩展时可用结构体包装。多变体枚举在末尾追加包含结构体的变体且新变体计数为零时，新旧版本可以双向读取；单变体枚举扩展为多变体枚举会改变标签列布局，不在此列。
- 保持集合键的唯一性。若读取后不同的键合并为同一值，`BTreeMap` 和 `BTreeSet` 返回 `Error::DuplicateKey`。

配置属性说明：

- `#[icode(default)]`（字段）：标记结构体尾部新增字段，缺失时调用 `Default::default()`；该属性之后的非跳过字段同样须标记 `default` 或 `skip`。
- `#[icode(default)]`（结构体）：为当前结构体中未单独配置且非跳过的字段统一启用 `Default::default()`，字段类型须实现 `Default`。
- `#[icode(default = 表达式)]`：为缺失字段指定初始化表达式，适用于未实现 `Default` 的类型或需要非零默认值的场景。表达式中的 `Self` 指向原结构体或枚举，`return` 仅返回该字段的初始值。
- `#[icode(skip)]`：忽略该字段的编码与解码，解码时通过 `Default::default()` 填充，或结合 `#[icode(skip, default = 表达式)]` 指定初始值。
- `#[icode(crate = 路径)]`：通过包装 crate 重导出 `icode` 时指定宏展开路径。

整个嵌套字段缺失时，按外层字段的初始化规则构造对象。以示例中的 `EndpointV2` 为例，读取已有的旧端点时缺少 `port` 会得到 `8080`。若整个端点缺失且外层使用 `#[icode(default)]`，派生的 `EndpointV2::default()` 会把端口设为 `0`。

## 帧格式

每个根值都编码为一帧，依次存放列数据、前序排列的结构体元数据、按字节逆序写入的元数据总长度。元数据整数与打包列异常计数均采用最短无符号 LEB128。

没有结构体节点时，帧尾仍写一个 `0`。例如 `()` 编为 `[0]`，`7u8` 编为 `[7, 0]`。即使新增的枚举变体首次引入结构体，只要这一帧没有用到它，原有变体的帧布局就保持不变。

结构体列组仅在元素计数大于零时发射节点，空集合、`Option::None` 与零计数枚举变体不产生载荷也不写入节点。节点先写紧凑头 `(字段数 << 2) | (有载荷 << 1) | 有后代`，随后仅在对应标志为 1 时写入非零的载荷字节数与非零的后代元数据字节数。字段数排除 `skip`，包含零字节字段；后代长度不包含当前节点。

设写入字段数为 `w`，读取字段数为 `r`，必填前缀长度为 `p`。

- `w < p` 时拒绝解码。
- 否则读取前 `min(w, r)` 列。每个嵌套节点独立应用这一规则。
- `w <= r` 时，本节点内的载荷和后代元数据必须恰好耗尽，余下的 `r - w` 个字段使用默认值。
- `w > r` 时，按节点边界跳过未知尾部，不解析未知列的内部内容。

可按树高验证这一规则。叶节点由字段数确定共同前缀，即使列占用零字节也能判定它是否存在。父节点读取子节点头部后，先按两个长度切出子树，再在切片内递归解码。因此无论子节点补齐或跳过多少尾列，父节点都从子树结束处读取下一个兄弟列。每个已访问节点只读一次，跳过未知子树的时间与子树大小无关。

这项保证要求输入帧有效，且双方约定共同前缀。帧不携带字段名和类型，无法自动识别同宽字段换序，也无法验证未知尾列的内部语义。

## 列校验

- 位打包列的每个增量必须满足 `base + delta <= 255`，末字节未使用的高位必须为零。解码器可先用位宽证明整列不会溢出，否则逐项检查。
- `PFOR` 使用环形窗口。令 `d = (value - base) mod 256`。当 `d < 15` 时，半字节必须直接写入 `d`。其余值写标记 `15`，原字节按标记顺序存入逃逸表。标记与表项必须一一对应。
- 长度列用 `255` 标记存放在辅助列中的长度。先检查每个辅助值都至少为 `255`，再检查总长度上限。
- 字符串字典先校验每个条目的 UTF-8 编码，再查重。哈希相同的候选条目逐字节比较。新编号从 `0` 开始按首次出现顺序递增，已见编号可重复。解码时逐行先检查编号，再累计该行的字节数并检查上限，最后确认所有条目都已使用。
- 编码器可以根据采样选择压缩方式。解码器只依据完整数据或可证明的界限判定合法性。

## 解码上限

`decode` 和 `Buffer::decode` 默认按列限制展开长度，默认值为 `DEFAULT_LIMIT`（`2^24`）。集合按同列所有行的元素总数计算，定长数组按展开后的元素数计算，字符串按展开后的 UTF-8 字节总数计算。压缩率不影响限额。

`decode_with_limit(raw, max_len)` 和 `Buffer::decode_with_limit(raw, max_len)` 只调整本次调用。64 位平台可指定 `0..=2^30-1`，32 位平台最大为 `2^27-1`，超出范围返回 `Error::Len`。编码时不套用默认解码上限。处理大批量数据时，需在读取端设置足够的上限或分批编码。上限只约束帧中实际解码的列。缺失字段的默认值由本地代码构造，调用方需单独控制其开销和结果的总内存占用。

## 核心设计

- 确定性小端序：全部整数与浮点数按固定小端序与位宽布局编码，产出字节流与平台字节序及指针宽度无关。
- 列式存储与字节平面拆分：同名字段连续聚集存储，整数（经帧基准减法后）与浮点数按有效字节平面拆分，提升面向 `zlib` 与 `zstd` 的局部相关性。
- 自适应列编码：字节平面根据取值分布选取常量、位宽打包、`PFOR` 异常补丁或原始通道；字符串列根据基数切换常量、分档词典与原始切片通道。
- 向量原语隔离：架构相关向量实现收敛在内部统一核 trait 中，小端架构分派至 SIMD 路径，其余架构与尾长回退至标量实现。
- 解码完备校验：按确定性规则校验帧尾、规范 LEB128、节点非零标志双射、列边界、压缩列尾部未使用补零位、枚举判别值与 UTF-8 有效性。

## 性能评测明细

${ ./bench/detail.md }
