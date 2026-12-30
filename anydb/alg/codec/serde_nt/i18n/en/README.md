# serde_nt

[NestedText](https://nestedtext.org) is designed for configuration files and human-edited text.

When integrating with the [serde](https://serde.rs) ecosystem, first constructing an intermediate tree and then converting increases heap allocation and copy overhead.

Based on [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax), `serde_nt` provides streaming deserialization and serialization.

Deserialization supports zero-copy borrowing of `&str` and `Cow<str>`; leaf values are mapped from strings to numbers, booleans, characters, and enums.

## Usage

For demo code, see [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Run command: `cargo run -p serde_nt --example conf`

```rust
//! Deserialize NestedText into a struct, then serialize it back to text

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

## API

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Deserialize NestedText text into `T` in a single streaming pass without building an intermediate tree; can directly borrow `&str` or `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserialize into `T` from an already parsed `nt_syntax::Value` value tree.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serialize to NestedText text in a single streaming pass without allocating an intermediate `Value` tree; the output ends with a newline.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serialize `T` into an owned `nt_syntax::Value<'static>`.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Write the `nt_syntax::Value` value tree back to text, with formatting rules consistent with `to_string`.

### Error and Result

`Error` contains `Syntax(nt_syntax::SyntaxError)` and `Msg(String)`; `Error::msg` constructs a semantic error.

`Result<T>` is an alias for `Result<T, Error>`.

## Type Mapping

- Strings map as-is; numbers, booleans (`true`/`yes` and `false`/`no`, case-insensitive), `char`, and `FromStr` types are parsed from strings
- `Option<T>`: an empty value corresponds to `None`, and a non-empty value corresponds to `Some`
- Lists, tuples, maps, and structs correspond to NestedText lists and dictionaries
- Enums correspond to strings or single-key dictionaries, supporting unit variants and variants with data
- Supports `#[serde(untagged)]` and `#[serde(borrow)]`; borrowed deserialization is zero-copy

## Write-back Rules

- Indentation is fixed at 2 spaces; strings containing newlines or leading/trailing whitespace are written as `>` multiline blocks
- Keys that cannot be written on a single line (containing `: `, leading/trailing whitespace, newlines, or starting with a syntax introducer) are rewritten as `: ` multiline keys
- Empty lists are written as `[]`, empty dictionaries as `{}`, and empty strings as `key:`
- `\r\n` and bare `\r` are uniformly written as `\n`

## Errors

NestedText has no schema constraints, and syntax errors are reported by line.

Messages match the official implementation verbatim, such as `invalid indentation.`, `duplicate key: name.`, and `expected ‘:’, found ‘}’.`.

Type mismatches in `from_str` and `from_value` are classified as `Error::Msg`, without a line number.

## Performance

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) actual test: 200 nested dictionaries, `aarch64`, `--profile bench`, time per operation and number of heap allocations.

| Operation                  | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Allocations     |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Syntax validation          | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849     |
| Parse to value tree        | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849   |
| Deserialization (owned)    | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| Deserialization (borrowed) | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| Serialization              | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## Limitations

- Byte arrays are not supported; NestedText has no binary type
- Dictionary keys must serialize to strings; using a list or dictionary as a key will report an error

Conformance tests cover 148 cases in the official test suite; after valid documents are written back and reparsed, the value tree remains unchanged.

See the `nt_syntax` tests for verbatim comparisons of error messages and line numbers.
