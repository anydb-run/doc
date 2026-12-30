# nt_syntax

解析 [NestedText](https://nestedtext.org) 时，词法切分、缩进校验与值树构建拆成多趟扫描会带来多次堆分配与拷贝。

`nt_syntax` 在单遍扫描内完成语法校验、零拷贝值树解析、行级流式扫描与国际化子集提取。

单行键和值均直接借用输入切片。

上层的 [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt)、[`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) 与 [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) 均基于该语法层。

## 使用

演示代码见 [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs)。

运行命令：`cargo run -p nt_syntax --example parse`

```rust
//! 校验并解析 NestedText，提取带行号的 i18n 子集树

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("非空文档");
  assert!(matches!(value, Value::Dict(_)));
  let dict = value.as_dict().unwrap();
  assert_eq!(dict[0].1.as_str(), Some("example.com"));
  assert_eq!(dict[2].1.as_list().unwrap().len(), 2);

  let entry_li = parse_tree(src)?;
  assert_eq!(entry_li[0].key, "host");
  assert_eq!(entry_li[2].key, "tag_li");
  Ok(())
}
```

## 接口

### check

`pub fn check(src: &str) -> Result<()>`

单遍校验语法，并额外拒绝行中裸 CR，防止行向写回错位。

语法错误优先于子集限制报错，输入不合规时不会误报为裸 CR 限制。

### validate

`pub fn validate(src: &str) -> Result<()>`

只校验文档语法，不构建容器，也不拼接多行字符串。

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

解析文档为 `Value`；空文档或仅含注释与空行的输入返回 `None`。

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

解析国际化子集树，返回带 1 起始行号的 `Entry` 列表。

支持根字典、嵌套字典、单行或多行字符串以及纯字符串列表。

超出子集的写法（顶层非字典、行内集合、多行键、列表嵌套、行中裸 CR）会先跑完语法校验。

之后再报 `SyntaxError::Unsupported`。

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

先执行 `check`，再扫描可翻译值段，返回字节区间、缩进、行结构与文本，空值不产出条目。

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

零拷贝解析单行 `[...]` 或 `{...}` 行内集合为 `Value`。

### line_iter 与 Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

流式产出非空且非注释的 `Line`：

- `line_no`：行号
- `start` / `end` / `after`：当前行起止偏移与下一行起始字节偏移
- `depth` / `rest`：缩进空格数与去缩进正文

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

提供 `empty_str`、`as_str`、`as_list`、`as_dict` 与 `into_owned` 方法。

### Entry 与 Node

`Entry<'a>` 记录字典键 `key`、行号 `line_no` 与值节点 `node`。

`Node<'a>` 区分 `Str(Cow<'a, str>)`、`List(Vec<(u32, Cow<'a, str>)>)` 与 `Dict(Vec<Entry<'a>>)`。

### Item 与 Kind

`Item<'a>` 保存字节区间 `span`、缩进空格数 `indent`、行结构 `kind` 与文本 `text`。

`Kind<'a>` 区分 `Block`（`>` 多行块）、`List`（`-` 列表项）与 `Dict(&'a str)`（带冒号的字典标签）。

### render_inline、render_block 与 push_indent

写回原语：

- `render_inline(out, indent, tag, text)`：写出单行标签与值；`text` 含换行或列表项形如 `key: val` 时转为 `>` 块
- `render_block(out, indent, text)`：按多行 `>` 块写出，把 `\r\n` 与 `\r` 统一为 `\n`
- `push_indent(out, indent)`：批量写入前导缩进空格

### SyntaxError 与 Result

`SyntaxError` 分为语法错误 `Line { line_no, msg }` 与子集限制 `Unsupported { line_no, msg }`。

提供 `line`、`unsupported`、`is_unsupported` 与 `dup_key` 方法。

`Result<T>` 为 `Result<T, SyntaxError>` 别名。

## 语义

- 状态机在单趟遍历中完成行分类、缩进校验、重复键检查与树构建；`validate` 走同一状态机但不分配容器
- 单行键与单行值借用输入切片，仅在合并多行 `>` 块时分配字符串
- 官方 NestedText 测试集 148 个用例全部通过；66 个 UTF-8 用例逐项比对文案与行号，另 2 个非 UTF-8 用例在解码层被拒
- 嵌套深度上限 256，超出时返回错误，不会溢出调用线程栈
- 去掉空行与注释后，同缩进的相邻 `>` 行合并为一个值；`scan` 的 `span` 覆盖整段多行块
- 扩展支持 `- <key>: <value>` 列表内联映射（键限 ASCII 字母、数字与 `_`/`-`/`.`）；`parse_tree` 与 `scan` 拒绝该写法
