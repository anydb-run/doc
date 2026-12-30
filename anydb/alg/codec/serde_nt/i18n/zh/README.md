# serde_nt

[NestedText](https://nestedtext.org) 面向配置文件与人工编辑文本。

与 [serde](https://serde.rs) 生态对接时，先构造中间树再转换会增加堆分配与拷贝开销。

`serde_nt` 基于 [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) 提供流式反序列化与序列化。

反序列化支持零拷贝借用 `&str` 与 `Cow<str>`，叶子值按字符串映射为数字、布尔、字符与枚举。

## 使用

演示代码见 [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs)。

运行命令：`cargo run -p serde_nt --example conf`

```rust
//! 将 NestedText 反序列化为结构体，再序列化回文本

use serde::{Deserialize, Serialize};

#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Conf {
  host: String,
  port: u16,
  debug: bool,
  tag_li: Vec<String>,
}

fn main() -> serde_nt::Result<()> {
  let text = "host: example.com\nport: 8080\ndebug: no\ntag_li:\n  - alpha\n  - beta\n";
  let conf: Conf = serde_nt::from_str(text)?;
  assert_eq!(conf.port, 8080);

  let out = serde_nt::to_string(&conf)?;
  assert_eq!(serde_nt::from_str::<Conf>(&out)?, conf);
  Ok(())
}
```

## 接口

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

单遍流式将 NestedText 文本反序列化为 `T`，不构建中间树，可直接借用 `&str` 或 `Cow<'_, str>`。

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

从已解析的 `nt_syntax::Value` 值树反序列化为 `T`。

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

单遍流式序列化为 NestedText 文本，不分配中间 `Value` 树，输出末尾带换行。

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

将 `T` 序列化为拥有所有权的 `nt_syntax::Value<'static>`。

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

把 `nt_syntax::Value` 值树写回文本，排版规则与 `to_string` 一致。

### Error 与 Result

`Error` 包含 `Syntax(nt_syntax::SyntaxError)` 与 `Msg(String)`，提供 `Error::msg` 构造语义错误。

`Result<T>` 为 `Result<T, Error>` 别名。

## 类型映射

- 字符串原样映射；数字、布尔（`true`/`yes` 与 `false`/`no`，不区分大小写）、`char` 及 `FromStr` 类型按字符串解析
- `Option<T>`：空值对应 `None`，非空值对应 `Some`
- 列表、元组、映射与结构体对应 NestedText 列表与字典
- 枚举对应字符串或单键字典，支持单元变体与带数据变体
- 支持 `#[serde(untagged)]` 与 `#[serde(borrow)]`；借用反序列化零拷贝

## 写回规则

- 缩进固定 2 空格；含换行或首尾空白的字符串写成 `>` 多行块
- 无法单行写出的键（含 `: `、首尾空白、换行，或以语法引导符开头）改写为 `: ` 多行键
- 空列表写 `[]`，空字典写 `{}`，空字符串写成 `key:`
- `\r\n` 与裸 `\r` 统一写为 `\n`

## 错误

NestedText 没有模式约束，语法错误按行报告。

文案与官方实现逐字一致，如 `invalid indentation.`、`duplicate key: name.`、`expected ‘:’, found ‘}’.`。

`from_str` 与 `from_value` 的类型不匹配归为 `Error::Msg`，不带行号。

## 性能

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) 实测：200 条嵌套字典，`aarch64`，`--profile bench`，每次操作耗时与堆分配次数。

| 操作             | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | 分配次数        |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| 语法校验         | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| 解析为值树       | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| 反序列化（拥有） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| 反序列化（借用） | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| 序列化           | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## 限制

- 不支持字节数组，NestedText 没有二进制类型
- 字典键必须序列化为字符串，用列表或字典作键会报错

一致性测试覆盖官方测试集 148 个用例，合法文档写回后重新解析保持值树不变。

错误文案与行号的逐字比对见 `nt_syntax` 测试。
