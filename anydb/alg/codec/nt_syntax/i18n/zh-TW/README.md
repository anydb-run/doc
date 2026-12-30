# nt_syntax

解析 [NestedText](https://nestedtext.org) 時，詞法切分、縮排校驗與值樹構建拆成多趟掃描會帶來多次堆積分配與拷貝。

`nt_syntax` 在單遍掃描內完成語法校驗、零拷貝值樹解析、行級流式掃描與國際化子集提取。

單行鍵和值均直接借用輸入切片。

上層的 [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt)、[`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) 與 [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) 均基於該語法層。

## 使用

範例程式碼請見 [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs)。

執行指令：`cargo run -p nt_syntax --example parse`

```rust
//! 校驗並解析 NestedText，提取帶行號的 i18n 子集樹

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("非空文件");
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

## 介面

### check

`pub fn check(src: &str) -> Result<()>`

單遍校驗語法，並額外拒絕行中裸 CR，防止行向寫回錯位。

語法錯誤優先於子集限制報錯，輸入不合規時不會誤報為裸 CR 限制。

### validate

`pub fn validate(src: &str) -> Result<()>`

只校驗文件語法，不構建容器，也不拼接多行字串。

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

解析文件為 `Value`；空文件或僅含註解與空行的輸入返回 `None`。

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

解析國際化子集樹，返回帶 1 起始行號的 `Entry` 列表。

支援根字典、巢狀字典、單行或多行字串以及純字串列表。

超出子集的寫法（頂層非字典、行內集合、多行鍵、列表巢狀、行中裸 CR）會先跑完語法校驗。

之後再報 `SyntaxError::Unsupported`。

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

先執行 `check`，再掃描可翻譯值段，返回位元組區間、縮排、行結構與文字，空值不產出條目。

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

零拷貝解析單行 `[...]` 或 `{...}` 行內集合為 `Value`。

### line_iter 與 Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

流式產出非空且非註解的 `Line`：

- `line_no`：行號
- `start` / `end` / `after`：當前行起止偏移與下一行起始位元組偏移
- `depth` / `rest`：縮排空格數與去縮排正文

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

提供 `empty_str`、`as_str`、`as_list`、`as_dict` 與 `into_owned` 方法。

### Entry 與 Node

`Entry<'a>` 記錄字典鍵 `key`、行號 `line_no` 與值節點 `node`。

`Node<'a>` 區分 `Str(Cow<'a, str>)`、`List(Vec<(u32, Cow<'a, str>)>)` 與 `Dict(Vec<Entry<'a>>)`。

### Item 與 Kind

`Item<'a>` 儲存位元組區間 `span`、縮排空格數 `indent`、行結構 `kind` 與文字 `text`。

`Kind<'a>` 區分 `Block`（`>` 多行區塊）、`List`（`-` 列表項）與 `Dict(&'a str)`（帶冒號的字典標籤）。

### render_inline、render_block 與 push_indent

寫回原語：

- `render_inline(out, indent, tag, text)`：寫出單行標籤與值；`text` 含換行或列表項形如 `key: val` 時轉為 `>` 區塊
- `render_block(out, indent, text)`：按多行 `>` 區塊寫出，把 `\r\n` 與 `\r` 統一為 `\n`
- `push_indent(out, indent)`：批量寫入前導縮排空格

### SyntaxError 與 Result

`SyntaxError` 分為語法錯誤 `Line { line_no, msg }` 與子集限制 `Unsupported { line_no, msg }`。

提供 `line`、`unsupported`、`is_unsupported` 與 `dup_key` 方法。

`Result<T>` 為 `Result<T, SyntaxError>` 別名。

## 語意

- 狀態機在單趟遍歷中完成行分類、縮排校驗、重複鍵檢查與樹構建；`validate` 走同一狀態機但不分配容器
- 單行鍵與單行值借用輸入切片，僅在合併多行 `>` 區塊時分配字串
- 官方 NestedText 測試集 148 個用例全部通過；66 個 UTF-8 用例逐項比對文案與行號，另 2 個非 UTF-8 用例在解碼層被拒
- 巢狀深度上限 256，超出時返回錯誤，不會溢出呼叫執行緒堆疊
- 去掉空行與註解後，同縮排的相鄰 `>` 行合併為一個值；`scan` 的 `span` 覆蓋整段多行區塊
- 擴充支援 `- <key>: <value>` 列表內聯映射（鍵限 ASCII 字母、數字與 `_`/`-`/`.`）；`parse_tree` 與 `scan` 拒絕該寫法
