# serde_nt

[NestedText](https://nestedtext.org) 面向設定檔案與人工編輯文本。

與 [serde](https://serde.rs) 生態對接時，先構造中間樹再轉換會增加堆分配與複製開銷。

`serde_nt` 基於 [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) 提供串流反序列化和序列化。

反序列化支援零複製借用 `&str` 與 `Cow<str>`，葉子值按字串映射為數字、布林、字元與列舉。

## 使用

示範程式碼請見 [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs)。

執行命令：`cargo run -p serde_nt --example conf`

```rust
//! 將 NestedText 反序列化為結構體，再序列化回文本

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

## 介面

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

單遍串流將 NestedText 文本反序列化為 `T`，不構造中間樹，可直接借用 `&str` 或 `Cow<'_, str>`。

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

從已解析的 `nt_syntax::Value` 值樹反序列化為 `T`。

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

單遍串流序列化為 NestedText 文本，不分配中間 `Value` 樹，輸出末尾帶換行。

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

將 `T` 序列化為擁有所有權的 `nt_syntax::Value<'static>`。

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

將 `nt_syntax::Value` 值樹寫回文本，排版規則與 `to_string` 一致。

### Error 與 Result

`Error` 包含 `Syntax(nt_syntax::SyntaxError)` 與 `Msg(String)`，提供 `Error::msg` 構造語義錯誤。

`Result<T>` 為 `Result<T, Error>` 別名。

## 型別對映

- 字串原樣映射；數字、布林（`true`/`yes` 與 `false`/`no`，不分大小寫）、`char` 及 `FromStr` 型別按字串解析
- `Option<T>`：空值對應 `None`，非空值對應 `Some`
- 清單、元組、映射與結構體對應 NestedText 清單與字典
- 列舉對應字串或單鍵字典，支援單位變體與帶資料變體
- 支援 `#[serde(untagged)]` 與 `#[serde(borrow)]`；借用反序列化零複製

## 寫回規則

- 縮排固定 2 空格；含換行或首尾空白的字串寫成 `>` 多行塊
- 無法單行寫出的鍵（含 `: `、首尾空白、換行，或以語法引導符開頭）改寫為 `: ` 多行鍵
- 空清單寫 `[]`，空字典寫 `{}`，空字串寫成 `key:`
- `\r\n` 與裸 `\r` 統一寫為 `\n`

## 錯誤

NestedText 沒有模式約束，語法錯誤按行報告。

文案與官方實作逐字一致，如 `invalid indentation.`、`duplicate key: name.`、`expected ':', found '}'.`。

`from_str` 與 `from_value` 的型別不匹配歸為 `Error::Msg`，不帶行號。

## 效能

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) 實測：200 個巢狀字典，`aarch64`，`--profile bench`，每次操作的耗時與堆配置次數。

| 操作             | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | 分配次數        |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| 語法校驗         | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| 解析為值樹       | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| 反序列化（擁有） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| 反序列化（借用） | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| 序列化           | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## 限制

- 不支援位元組陣列，NestedText 沒有二進位型別
- 字典鍵必須序列化為字串，用清單或字典作鍵會報錯

一致性測試涵蓋官方測試集 148 個用例，合法文件寫回後重新解析保持值樹不變。

錯誤文案與行號的逐字比對見 `nt_syntax` 測試。
