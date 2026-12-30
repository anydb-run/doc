# nt_syntax

When parsing [NestedText](https://nestedtext.org), splitting lexical tokenization, indentation validation, and value tree construction into multiple passes incurs multiple heap allocations and copies.

`nt_syntax` completes syntax validation, zero-copy value tree parsing, line-level streaming scanning, and i18n subset extraction in a single pass.

Single-line keys and values both directly borrow input slices.

The upper-level [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse), and [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) are all based on this syntax layer.

## Usage

See [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) for example code.

Run command: `cargo run -p nt_syntax --example parse`

```rust
//! Validate and parse NestedText, extracting an i18n subset tree with line numbers

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("non-empty document");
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

## Interface

### check

`pub fn check(src: &str) -> Result<()>`

Validate syntax in a single pass, and additionally reject bare CR within lines to prevent line-oriented write-back misalignment.

Syntax errors take precedence over subset restriction errors; non-compliant input will not be falsely reported as a bare CR restriction.

### validate

`pub fn validate(src: &str) -> Result<()>`

Only validates document syntax; it does not construct containers or concatenate multi-line strings.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Parses the document into `Value`; empty documents or input containing only comments and blank lines return `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Parses the i18n subset tree and returns a list of `Entry` with 1-based line numbers.

Supports root dictionaries, nested dictionaries, single-line or multi-line strings, and pure string lists.

Constructions beyond the subset (non-dictionary top level, inline collections, multi-line keys, nested lists, bare CR in lines) will first run full syntax validation.

Afterwards, `SyntaxError::Unsupported` is reported.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

First runs `check`, then scans translatable value segments, returning byte spans, indentation, line structure, and text; empty values produce no entries.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Zero-copy parses single-line `[...]` or `{...}` inline collections into `Value`.

### line_iter and Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Yields non-empty, non-comment `Line` in a streaming manner:

- `line_no`: line number
- `start` / `end` / `after`: current line start and end offsets and the starting byte offset of the next line
- `depth` / `rest`: indentation space count and dedented body text

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Provides `empty_str`, `as_str`, `as_list`, `as_dict`, and `into_owned` methods.

### Entry and Node

`Entry<'a>` records the dictionary key `key`, line number `line_no`, and value node `node`.

`Node<'a>` distinguishes `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)`, and `Dict(Vec<Entry<'a>>)`.

### Item and Kind

`Item<'a>` stores the byte span `span`, indentation space count `indent`, line structure `kind`, and text `text`.

`Kind<'a>` distinguishes `Block` (`>` multi-line block), `List` (`-` list item), and `Dict(&'a str)` (dictionary label with a colon).

### render_inline, render_block and push_indent

Write-back primitives:

- `render_inline(out, indent, tag, text)`: writes out a single-line label and value; when `text` contains a newline or a list item in the form `key: val`, it is converted to a `>` block
- `render_block(out, indent, text)`: writes out as a multi-line `>` block, normalizing `\r\n` and `\r` to `\n`
- `push_indent(out, indent)`: writes leading indentation spaces in bulk

### SyntaxError and Result

`SyntaxError` is divided into syntax error `Line { line_no, msg }` and subset restriction `Unsupported { line_no, msg }`.

Provides `line`, `unsupported`, `is_unsupported`, and `dup_key` methods.

`Result<T>` is an alias for `Result<T, SyntaxError>`.

## Semantics

- The state machine completes line classification, indentation validation, duplicate key checking, and tree construction in a single traversal; `validate` uses the same state machine but does not allocate containers
- Single-line keys and single-line values borrow input slices; strings are allocated only when merging multi-line `>` blocks
- All 148 cases in the official NestedText test set pass; for the 66 UTF-8 cases, message text and line numbers are compared item by item, and another 2 non-UTF-8 cases are rejected at the decoding layer
- The nesting depth limit is 256; exceeding it returns an error and does not overflow the calling thread stack
- After removing blank lines and comments, adjacent `>` lines at the same indentation are merged into one value; `scan`'s `span` covers the entire multi-line block
- Extension supports `- <key>: <value>` inline mapping in lists (keys are limited to ASCII letters, digits, and `_`/`-`/`.`); `parse_tree` and `scan` reject this syntax
