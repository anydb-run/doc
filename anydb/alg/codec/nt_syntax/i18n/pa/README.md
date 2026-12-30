# nt_syntax

[NestedText](https://nestedtext.org) ਦਾ ਵਿਸਲੇਸ਼ਣ ਕਰਦੇ ਸਮੇਂ, ਲੈਕਸੀਕਲ ਕੱਟ, ਇੰਡੈਂਟੇਸ਼ਨ ਪ੍ਰਮਾਣਿਕਤਾ ਅਤੇ ਮੁੱਲ-ਟ੍ਰੀ ਬਣਾਅ ਨੂੰ ਕਈ ਪਾਸਿਆਂ ਦੀ ਸਕੈਨਿੰਗ ਵਿੱਚ ਵੰਡਣ ਨਾਲ ਕਈ ਡੂੰਘਾਈ ਵੰਡ ਅਤੇ ਕਾਪੀ ਹੁੰਦੀ ਹੈ।

`nt_syntax` ਇੱਕ ਪਾਸੇ ਦੀ ਸਕੈਨਿੰਗ ਦੇ ਅੰਦਰ ਵਿਆਕਰਣ ਪ੍ਰਮਾਣਿਕਤਾ, ਜ਼ੀਰੋ-ਕਾਪੀ ਮੁੱਲ-ਟ੍ਰੀ ਵਿਸਲੇਸ਼ਣ, ਲਾਈਨ-ਪੱਧਰ ਦੇ ਫਲੋਇੰਗ ਸਕੈਨ ਅਤੇ ਅੰਤਰਰਾਸ਼ਟਰੀੀਕਰਣ ਅੰਦਰੂਨੀ ਵੰਡ ਦੀ ਖਿੱਚੀ ਪੂਰੀ ਕਰਦਾ ਹੈ।

ਇੱਕ-ਲਾਈਨ ਦੇ ਢੰਗ ਅਤੇ ਮੁੱਲ ਦੋਵੇਂ ਸਿੱਧੇ ਤੌਰ 'ਤੇ ਇਨਪੁਟ ਸਲਾਈਸ ਬੋਰੋ ਕਰਦੇ ਹਨ।

ਉੱਪਰਲੇ ਪੱਧਰ ਦੇ [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) ਅਤੇ [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) ਸਾਰੇ ਇਸ ਸਿੰਟੈਕਸ ਪੱਧਰ 'ਤੇ ਆਧਾਰਿਤ ਹਨ।

## ਵਰਤੋਂ

ਡੈਮੋ ਕੋਡ ਲਈ [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) ਵੇਖੋ।

ਚਲਾਉਣ ਦੀ ਕਮਾਂਡ: `cargo run -p nt_syntax --example parse`

```rust
//! NestedText ਦੀ ਪ੍ਰਮਾਣਿਕਤਾ ਅਤੇ ਵਿਸਲੇਸ਼ਣ ਕਰੋ, ਲਾਈਨ ਨੰਬਰ ਵਾਲਾ i18n ਅੰਦਰੂਨੀ ਵੰਡ ਟ੍ਰੀ ਖਿੱਭੋ

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("ਗ਼ੈਰ-ਖਾਲੀ ਦਸਤਾਵੇਜ਼");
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

## ਇੰਟਰਫੇਸ

### check

`pub fn check(src: &str) -> Result<()>`

ਇੱਕ ਪਾਸੇ ਵਿਆਕਰਣ ਪ੍ਰਮਾਣਿਕਤਾ ਕਰਦਾ ਹੈ, ਅਤੇ ਏਕਾਹਣ ਤੌਰ 'ਤੇ ਲਾਈਨ ਵਿੱਚ ਨੰਗੇ CR ਨੂੰ ਅਸਮਾਕਿਰਤ ਕਰਦਾ ਹੈ, ਤਾਂ ਜੋ ਲਾਈਨ-ਅਧਾਰਿਤ ਲਿਖਾਈ ਮਿਲਾਨ ਵਿੱਚ ਵਿਕ੍ਰਿਤੀ ਨਾ ਹੋਵੇ।

ਵਿਆਕਰਣ ਤਰੁੱਟੀ ਅੰਦਰੂਨੀ ਵੰਡ ਸੀਮਾ ਰਿਪੋਰਟ ਤੋਂ ਪਹਿਲਾਂ ਆਉਂਦੀ ਹੈ, ਇਨਪੁਟ ਗ਼ੈਰ-ਮਾਪਦੰਡੀ ਦੇ ਸਮੇਂ ਨੰਗੇ CR ਸੀਮਾ ਲਈ ਗ਼ਲਤ ਰਿਪੋਰਟ ਨਹੀਂ ਹੁੰਦੀ।

### validate

`pub fn validate(src: &str) -> Result<()>`

ਸਿਰਫ਼ ਦਸਤਾਵੇਜ਼ ਵਿਆਕਰਣ ਦੀ ਪ੍ਰਮਾਣਿਕਤਾ ਕਰਦਾ ਹੈ, ਕੰਟੇਨਰ ਨਹੀਂ ਬਣਾਉਂਦਾ, ਅਤੇ ਮਲਟੀ-ਲਾਈਨ ਸਟ੍ਰਿੰਗ ਨਹੀਂ ਜੋੜਦਾ।

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

ਦਸਤਾਵੇਜ਼ ਨੂੰ `Value` ਵਿੱਚ ਵਿਸਲੇਸ਼ਣ ਕਰਦਾ ਹੈ; ਖਾਲੀ ਦਸਤਾਵੇਜ਼ ਜਾਂ ਸਿਰਫ਼ ਕਮੈਂਟ ਅਤੇ ਖਾਲੀ ਲਾਈਨਾਂ ਵਾਲਾ ਇਨਪੁਟ `None` ਮੁੱਲ ਦਿੰਦਾ ਹੈ।

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

ਅੰਤਰਰਾਸ਼ਟਰੀੀਕਰਣ ਅੰਦਰੂਨੀ ਵੰਡ ਟ੍ਰੀ ਦਾ ਵਿਸਲੇਸ਼ਣ ਕਰਦਾ ਹੈ, 1 ਤੋਂ ਸ਼ੁਰੂ ਹੋਣ ਵਾਲੀਆਂ ਲਾਈਨ ਨੰਬਰਾਂ ਵਾਲੀ `Entry` ਸੂਚੀ ਮੁੱਲ ਦਿੰਦਾ ਹੈ।

ਮੂਲ ਡਿਕਸ਼ਨਰੀ, ਨੈਸਟਿਡ ਡਿਕਸ਼ਨਰੀ, ਇੱਕ-ਲਾਈਨ ਜਾਂ ਮਲਟੀ-ਲਾਈਨ ਸਟ੍ਰਿੰਗ ਅਤੇ ਸ਼ੁੱਧ ਸਟ੍ਰਿੰਗ ਲਿਸਟ ਦਾ ਸਹਾਰਾ ਦਿੰਦਾ ਹੈ।

ਅੰਦਰੂਨੀ ਵੰਡ ਤੋਂ ਬਾਹਰ ਦੀਆਂ ਲੇਖਾਂ (ਟਾਪ-ਲੈਵਲ ਗ਼ੈਰ-ਡਿਕਸ਼ਨਰੀ, ਇੰਲਾਈਨ ਸੈੱਟ, ਮਲਟੀ-ਲਾਈਨ ਢੰਗ, ਲਿਸਟ ਨੈਸਟਿੰਗ, ਲਾਈਨ ਵਿੱਚ ਨੰਗੇ CR) ਪਹਿਲਾਂ ਵਿਆਕਰਣ ਪ੍ਰਮਾਣਿਕਤਾ ਪੂਰੀ ਕਰਦੀ ਹੈ।

ਫਿਰ `SyntaxError::Unsupported` ਦੀ ਰਿਪੋਰਟ ਕੀਤੀ ਜਾਂਦੀ ਹੈ।

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

ਪਹਿਲਾਂ `check` ਚਲਾਉਂਦਾ ਹੈ, ਫਿਰ ਅਨੁਵਾਦਯੋਗ ਮੁੱਲ ਖੰਡਾਂ ਦਾ ਸਕੈਨ ਕਰਦਾ ਹੈ, ਬਾਈਟ ਰੇਂਜ, ਇੰਡੈਂਟੇਸ਼ਨ, ਲਾਈਨ ਬਣਾਅ ਅਤੇ ਟੈਕਸਟ ਮੁੱਲ ਦਿੰਦਾ ਹੈ, ਖਾਲੀ ਮੁੱਲ ਐਂਟਰੀ ਨਹੀਂ ਬਣਾਉਂਦੇ।

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

ਜ਼ੀਰੋ-ਕਾਪੀ ਵਿਸਲੇਸ਼ਣ ਇੱਕ-ਲਾਈਨ `[...]` ਜਾਂ `{...}` ਇੰਲਾਈਨ ਸੈੱਟ ਨੂੰ `Value` ਵਿੱਚ।

### line_iter ਅਤੇ Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

ਚੱਲਦੀਆਂ ਗ਼ੈਰ-ਖਾਲੀ ਅਤੇ ਗ਼ੈਰ-ਕਮੈਂਟ `Line` ਪੈਦਾ ਕਰਦਾ ਹੈ:

- `line_no`: ਲਾਈਨ ਨੰਬਰ
- `start` / `end` / `after`: ਮੌਜੂਦਾ ਲਾਈਨ ਦੇ ਸ਼ੁਰੂ ਅਤੇ ਆਖਰੀ ਆਫਸੈਟ ਅਤੇ ਅਗਲੀ ਲਾਈਨ ਦੇ ਸ਼ੁਰੂ ਬਾਈਟ ਆਫਸੈਟ
- `depth` / `rest`: ਇੰਡੈਂਟੇਸ਼ਨ ਸਪੇਸਾਂ ਦੀ ਗਿਣਤੀ ਅਤੇ ਇੰਡੈਂਟ-ਹਟਾਓ ਟੈਕਸਟ

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`, `as_str`, `as_list`, `as_dict` ਅਤੇ `into_owned` ਮੈਥਡ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।

### Entry ਅਤੇ Node

`Entry<'a>` ਡਿਕਸ਼ਨਰੀ ਢੰਗ `key`, ਲਾਈਨ ਨੰਬਰ `line_no` ਅਤੇ ਮੁੱਲ ਨੋਡ `node` ਨੂੰ ਰਿਕਾਰਡ ਕਰਦਾ ਹੈ।

`Node<'a>` `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` ਅਤੇ `Dict(Vec<Entry<'a>>)` ਵਿੱਚ ਫ਼ਰਕ ਕਰਦਾ ਹੈ।

### Item ਅਤੇ Kind

`Item<'a>` ਬਾਈਟ ਰੇਂਜ `span`, ਇੰਡੈਂਟੇਸ਼ਨ ਸਪੇਸਾਂ ਦੀ ਗਿਣਤੀ `indent`, ਲਾਈਨ ਬਣਾਅ `kind` ਅਤੇ ਟੈਕਸਟ `text` ਨੂੰ ਸੰਭਾਲਦਾ ਹੈ।

`Kind<'a>` `Block` (`>` ਮਲਟੀ-ਲਾਈਨ ਬਲਾਕ), `List` (`-` ਲਿਸਟ ਆਈਟਮ) ਅਤੇ `Dict(&'a str)` (ਕਾਲਨ ਵਾਲਾ ਡਿਕਸ਼ਨਰੀ ਟੈਗ) ਵਿੱਚ ਫ਼ਰਕ ਕਰਦਾ ਹੈ।

### render_inline、render_block ਅਤੇ push_indent

ਲਿਖਾਈ-ਮੁੜ-ਰਾਜ਼ੀ ਮੂਲ ਸੰਕਲਪ:

- `render_inline(out, indent, tag, text)`: ਇੱਕ-ਲਾਈਨ ਟੈਗ ਅਤੇ ਮੁੱਲ ਲਿਖਦਾ ਹੈ; `text` ਵਿੱਚ ਨਵੀਂ ਲਾਈਨ ਜਾਂ ਲਿਸਟ ਆਈਟਮ `key: val` ਦੇ ਰੂਪ ਵਿੱਚ ਹੋਣ 'ਤੇ `>` ਬਲਾਕ ਵਿੱਚ ਬਦਲਦਾ ਹੈ
- `render_block(out, indent, text)`: ਮਲਟੀ-ਲਾਈਨ `>` ਬਲਾਕ ਅਨੁਸਾਰ ਲਿਖਦਾ ਹੈ, `\r\n` ਅਤੇ `\r` ਨੂੰ `\n` ਵਿੱਚ ਇਕਸਾਰ ਕਰਦਾ ਹੈ
- `push_indent(out, indent)`: ਬੈਚ ਵਿੱਚ ਅੱਗੇ ਦਾ ਇੰਡੈਂਟੇਸ਼ਨ ਸਪੇਸ ਲਿਖਦਾ ਹੈ

### SyntaxError ਅਤੇ Result

`SyntaxError` ਵਿਆਕਰਣ ਤਰੁੱਟੀ `Line { line_no, msg }` ਅਤੇ ਅੰਦਰੂਨੀ ਵੰਡ ਸੀਮਾ `Unsupported { line_no, msg }` ਵਿੱਚ ਵੰਡੀ ਹੋਈ ਹੈ।

`line`, `unsupported`, `is_unsupported` ਅਤੇ `dup_key` ਮੈਥਡ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।

`Result<T>` `Result<T, SyntaxError>` ਦਾ ਐਲੀਅਸ ਹੈ।

## ਸੈਮਾਂਟਿਕਸ

- ਸਟੇਟ ਮੈਸ਼ੀਨ ਇੱਕ ਪਾਸੇ ਦੀ ਟਰਾਵਰਸਲ ਵਿੱਚ ਲਾਈਨ ਵਰਗੀਕਰਨ, ਇੰਡੈਂਟੇਸ਼ਨ ਪ੍ਰਮਾਣਿਕਤਾ, ਦੁਹਰਾਏ ਢੰਗ ਚੈੱਕ ਅਤੇ ਟ੍ਰੀ ਬਣਾਅ ਪੂਰਾ ਕਰਦਾ ਹੈ; `validate` ਉਸੇ ਸਟੇਟ ਮੈਸ਼ੀਨ 'ਤੇ ਚਲਦਾ ਹੈ ਪਰ ਕੰਟੇਨਰ ਨਹੀਂ ਵੰਡਦਾ
- ਇੱਕ-ਲਾਈਨ ਢੰਗ ਅਤੇ ਇੱਕ-ਲਾਈਨ ਮੁੱਲ ਇਨਪੁਟ ਸਲਾਈਸ ਬੋਰੋ ਕਰਦੇ ਹਨ, ਸਿਰਫ਼ ਮਲਟੀ-ਲਾਈਨ `>` ਬਲਾਕ ਜੋੜਦੇ ਸਮੇਂ ਸਟ੍ਰਿੰਗ ਵੰਡੀ ਜਾਂਦੀ ਹੈ
- ਸਕਾਤਮੀ NestedText ਟੈਸਟ ਸੈੱਟ ਦੇ 148 ਕੇਸ ਸਾਰੇ ਪਾਸ ਹੋਏ ਹਨ; 66 UTF-8 ਕੇਸ ਟੈਕਸਟ ਅਤੇ ਲਾਈਨ ਨੰਬਰ ਦੀਆਂ ਉਲਟਦੇ ਹਨ, ਬਾਕੀ 2 ਗ਼ੈਰ-UTF-8 ਕੇਸ ਡੀਕੋਡਿੰਗ ਪੱਧਰ 'ਤੇ ਰੱਦ ਕੀਤੇ ਗਏ ਹਨ
- ਨੈਸਟਿੰਗ ਡੂੰਘਾਈ ਦੀ ਸਿੱਖਾ 256 ਹੈ, ਵੱਧ ਹੋਣ 'ਤੇ ਤਰੁੱਟੀ ਮੁੱਲ ਦਿੰਦਾ ਹੈ, ਕਾਲ ਕਰਨ ਵਾਲੇ ਥ੍ਰਿੱਡ ਸਟੈਕ ਵਿੱਚ ਓਵਰਫਲੋ ਨਹੀਂ ਹੁੰਦਾ
- ਖਾਲੀ ਲਾਈਨਾਂ ਅਤੇ ਕਮੈਂਟ ਹਟਾਉਣ ਦੇ ਬਾਅਦ, ਇੰਡੈਂਟੇਸ਼ਨ ਵਾਲੇ ਆਦਰਸ਼ਿਕ `>` ਲਾਈਨ ਇੱਕ ਮੁੱਲ ਵਿੱਚ ਮੇਲਦੇ ਹਨ; `scan` ਦਾ `span` ਪੂਰੇ ਮਲਟੀ-ਲਾਈਨ ਬਲਾਕ 'ਤੇ ਫੈਲਦਾ ਹੈ
- ਐਕਸਟੈਂਸ਼ਨ `- <key>: <value>` ਲਿਸਟ ਇੰਲਾਈਨ ਮੈਪਿੰਗ ਦਾ ਸਹਾਰਾ ਦਿੰਦਾ ਹੈ (ਢੰਗ ਦੀ ਸੀਮਾ ASCII ਅੱਖਰ, ਅੰਕ ਅਤੇ `_`/`-`/`.`); `parse_tree` ਅਤੇ `scan` ਇਹ ਲੇਖਾ ਰੱਦ ਕਰਦੇ ਹਨ
