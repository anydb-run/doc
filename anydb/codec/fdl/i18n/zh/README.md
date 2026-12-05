# anydb_fdl

Apache Fory IDL（`.fdl`）的解析、校验与 Rust 代码生成。

手写单次扫描 DFA 词法器与递归下降解析器，标识符直接借用源文本。语义校验覆盖 Tag ID、Type ID、引用与值循环，错误带行列号与源码片段。

生成结果是自包含的 Rust 模型：直接实现 `anydb_fory` 的 `ForyEncode`、`ForyDecode`、`ForyTypeDef`，不使用 `#[derive]` 过程宏，也不依赖 `syn` 或 `quote`。

## 使用

```rust
use anydb_fdl::{Decl, parse_checked};

fn main() -> anydb_fdl::Result<()> {
  let src = r#"
package demo;

enum Role [id = 100] {
  USER = 0;
  ADMIN = 1;
}

message Account [id = 200] {
  int64 id = 1;
  string email = 2;
  optional string display_name = 3;
  Role role = 4;
  list<string> tag_li = 5;
  map<string, int64> score = 6;
}
"#;

  // 解析并校验：Tag ID、Type ID、类型引用与值循环。
  let file = parse_checked(src)?;
  for decl in &file.decl_li {
    match decl {
      Decl::Message(message) => {
        // 读取声明的字段数量。
        let _ = message.field_li.len();
      }
      Decl::Enum(decl) => {
        // 读取枚举值数量。
        let _ = decl.value_li.len();
      }
      Decl::Union(decl) => {
        // 读取联合分支数量。
        let _ = decl.case_li.len();
      }
    }
  }

  // 渲染为自包含的 Rust 模型。
  let rust = file.render_rust();
  assert!(rust.starts_with("// DON'T EDIT , GEN BY anydb_fdl"));
  Ok(())
}
```

`examples/basic.rs` 演示同一流程，并把生成的代码写到标准输出。

## 接口

- `parse`：只解析，返回 `FdlFile`。
- `parse_checked`：解析并校验。
- `to_rust`：解析、校验并渲染。
- `FdlFile::validate`：校验 Tag ID、Type ID、字段与枚举名称、类型引用、值循环。
- `FdlFile::render_rust`：渲染 Rust 模型。
- `Error`：`line`、`col`、`snippet` 与结构化 `ErrorKind`。

每个 message、enum 与 union 都会生成 `FORY_SCHEMA_META` 常量，类型为 `ForySchemaMeta`，包含 Type ID、字段 Tag ID、类型描述与 wire type，供系统目录和强类型表注册。生成的 `ForyTypeDef::type_def` 直接返回 `TypeDef::new` 的结果，不使用 `expect`。

## 命令行

`fdl_gen` 把单个 `.fdl` 或目录批量渲染为同名 `.rs`：

```sh
cargo run -p anydb_fdl --bin fdl_gen -- schema/ out/
```

- 第一个参数是 `.fdl` 文件或目录，目录递归扫描。
- 第二个参数是输出目录，省略时写到输入所在目录。
- `--check` 只校验已有 `.rs` 是否与 `.fdl` 一致，不写文件；不一致时退出码非零，用于 CI 防漂移。

`tool/fdlGen.js` 提供同样能力的批量封装：

```sh
bun tool/fdlGen.js schema/ out/ --check
```

## 支持的语法

- 行注释 `//` 与块注释 `/* ... */`。
- `package`（含 `alias`）、`import`、文件级 `option`。
- `message`、`enum`、`union`，以及 message 内的嵌套声明与限定名引用。
- 字段修饰符 `optional`、`repeated`、`ref`；集合元素支持 `optional`，但 `ref` 只用于直接字段，出现在集合元素或集合字段上会显式报错。
- 标量：`bool`、`int8`/`uint8` 到 `int64`/`uint64`、`i8` 到 `u128`、`float32`、`float64`、`string`、`bytes`、`uuid`、`timestamp`、`numeric`/`decimal`、`json`、`jsonb`。
- `list<T>`、`map<K, V>`，可嵌套。
- Tag 写法 `= N` 或 `id = N`，也接受字段选项 `[id = N]`；声明级 `[id = N]`。
- 字段选项 `[packed = true]` 等原样保留。

`.fdl` 只使用 Fory IDL 语法，不混入 `PRIMARY KEY`、`INDEX` 等 SQL 关键词。关系型表与索引由 `schema.sql` 描述。

## 校验规则

- Tag ID 位于 `1..2^29`，`0` 与更大值均拒绝；同一 message 或 union 内唯一。
- Type ID 位于 `0..2^32`，全文件（含嵌套声明）唯一；同一 `[...]` 重复 `id` 报错。
- 枚举值位于 `i32` 范围且同一 enum 内唯一；枚举与联合至少有一个成员。
- 字段、枚举值与 union case 名称唯一。
- 字段引用的类型必须已定义，按当前声明路径逐层向外解析。
- map 键只支持可全序比较的 `bool`、整数、`string`、`uuid` 与 `timestamp`，以匹配生成的 `BTreeMap`。
- 直接值引用不能成环；`ref`、`list` 与 `map` 会打断环，`optional` 不会。
- `import` 只记录路径，不加载被导入文件。

## Rust 类型映射

| FDL | Rust |
| --- | --- |
| `bool`、整数、浮点 | 同名原生类型 |
| `string` | `String` |
| `bytes`、`jsonb` | 生成的 `FdlBytes` 包装 |
| `uuid` | `uuid::Uuid` |
| `timestamp` | `jiff::Timestamp` |
| `numeric` | `anydb_base::PgNumeric` |
| `json` | `sonic_rs::Value` |
| `list<T>` | `Vec<T>` |
| `map<K, V>` | `BTreeMap<K, V>` |
| `optional` | `Option<T>` |
| `ref` | `Box<T>`，仅用于直接字段；集合元素或集合字段使用 `ref` 会被拒绝 |

生成文件首行固定为 `// DON'T EDIT , GEN BY anydb_fdl`。

使用生成模型时，宿主 crate 需要依赖 `anydb_fory`、`anydb_fdl`，以及模型实际引用到的 `anydb_base`、`uuid`、`jiff`、`sonic-rs`。
