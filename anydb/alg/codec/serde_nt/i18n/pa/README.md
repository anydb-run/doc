# serde_nt

[NestedText](https://nestedtext.org) ਕਨਫਿਗਰੇਸ਼ਨ ਫਾਈਲਾਂ ਅਤੇ ਮਨੁੱਖੀ ਸੰਪਾਦਨ ਵਾਲੇ ਟੈਕਸਟ ਲਈ ਹੈ।

[serde](https://serde.rs) ਈਕੋਸਿਸਟਮ ਨਾਲ ਜੋੜਦੇ ਸਮੇਂ ਪਹਿਲਾਂ ਵਿਚਕਾਰਲਾ ਰੁੱਖ ਬਣਾਉਣਾ ਅਤੇ ਫਿਰ ਬਦਲਣਾ ਹੀਪ ਐਲੋਕੇਸ਼ਨ ਅਤੇ ਕਾਪੀ ਓਵਰਹੈੱਡ ਵਧਾ ਦਿੰਦਾ ਹੈ।

`serde_nt` [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) ਦੇ ਆਧਾਰ ’ਤੇ ਸਟ੍ਰੀਮਿੰਗ ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਅਤੇ ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।

ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਜ਼ੀਰੋ-ਕਾਪੀ ਉਧਾਰ `&str` ਅਤੇ `Cow<str>` ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ; ਪੱਤਾ ਮੁੱਲ ਸਤਰਾਂ ਵਜੋਂ ਸੰਖਿਆਵਾਂ, ਬੂਲੀਅਨ, ਅੱਖਰਾਂ ਅਤੇ ਐਨਮਾਂ ਵਿੱਚ ਮੈਪ ਹੁੰਦੇ ਹਨ।

## ਵਰਤੋਂ

ਡੈਮੋ ਕੋਡ ਲਈ [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) ਵੇਖੋ।

ਚਲਾਉਣ ਦੀ ਕਮਾਂਡ: `cargo run -p serde_nt --example conf`

```rust
//! NestedText ਨੂੰ ਸਟ੍ਰਕਟ ਵਿੱਚ ਡੀਸੀਰੀਅਲਾਈਜ਼ ਕਰੋ, ਫਿਰ ਟੈਕਸਟ ਵਿੱਚ ਵਾਪਸ ਸੀਰੀਅਲਾਈਜ਼ ਕਰੋ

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

## ਇੰਟਰਫੇਸ

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

ਇੱਕ ਪਾਸ ਸਟ੍ਰੀਮਿੰਗ ਨਾਲ NestedText ਟੈਕਸਟ ਨੂੰ `T` ਵਿੱਚ ਡੀਸੀਰੀਅਲਾਈਜ਼ ਕਰਦਾ ਹੈ, ਵਿਚਕਾਰਲਾ ਰੁੱਖ ਨਹੀਂ ਬਣਾਉਂਦਾ, ਸਿੱਧਾ `&str` ਜਾਂ `Cow<'_, str>` ਉਧਾਰ ਲੈ ਸਕਦਾ ਹੈ।

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

ਪਹਿਲਾਂ ਹੀ ਪਾਰਸ ਕੀਤੇ `nt_syntax::Value` ਮੁੱਲ-ਰੁੱਖ ਤੋਂ `T` ਵਿੱਚ ਡੀਸੀਰੀਅਲਾਈਜ਼ ਕਰਦਾ ਹੈ।

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

ਇੱਕ ਪਾਸ ਸਟ੍ਰੀਮਿੰਗ ਨਾਲ NestedText ਟੈਕਸਟ ਵਿੱਚ ਸੀਰੀਅਲਾਈਜ਼ ਕਰਦਾ ਹੈ, ਵਿਚਕਾਰਲਾ `Value` ਰੁੱਖ ਐਲੋਕੇਟ ਨਹੀਂ ਕਰਦਾ, ਆਉਟਪੁੱਟ ਦੇ ਅੰਤ ਵਿੱਚ ਨਵੀਂ ਲਾਈਨ ਹੁੰਦੀ ਹੈ।

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T` ਨੂੰ ਮਾਲਕੀ ਵਾਲੇ `nt_syntax::Value<'static>` ਵਿੱਚ ਸੀਰੀਅਲਾਈਜ਼ ਕਰਦਾ ਹੈ।

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

`nt_syntax::Value` ਮੁੱਲ-ਰੁੱਖ ਨੂੰ ਟੈਕਸਟ ਵਿੱਚ ਵਾਪਸ ਲਿਖਦਾ ਹੈ, ਫਾਰਮੈਟਿੰਗ ਨਿਯਮ `to_string` ਵਾਂਗ ਹੀ ਹਨ।

### Error ਅਤੇ Result

`Error` ਵਿੱਚ `Syntax(nt_syntax::SyntaxError)` ਅਤੇ `Msg(String)` ਸ਼ਾਮਲ ਹਨ, `Error::msg` ਸੈਮਾਂਟਿਕ ਗਲਤੀ ਬਣਾਉਣ ਲਈ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।

`Result<T>` `Result<T, Error>` ਦਾ ਉਪਨਾਮ ਹੈ।

## ਕਿਸਮ ਮੈਪਿੰਗ

- ਸਤਰਾਂ ਜਿਵੇਂ ਹਨ ਉਵੇਂ ਮੈਪ ਹੁੰਦੀਆਂ ਹਨ; ਸੰਖਿਆਵਾਂ, ਬੂਲੀਅਨ (`true`/`yes` ਅਤੇ `false`/`no`, ਕੇਸ-ਅਸੰਵੇਦੀ), `char` ਅਤੇ `FromStr` ਕਿਸਮਾਂ ਸਤਰਾਂ ਵਜੋਂ ਪਾਰਸ ਹੁੰਦੀਆਂ ਹਨ
- `Option<T>`: ਖਾਲੀ ਮੁੱਲ `None` ਨਾਲ ਮੇਲ ਖਾਂਦਾ ਹੈ, ਗੈਰ-ਖਾਲੀ ਮੁੱਲ `Some` ਨਾਲ ਮੇਲ ਖਾਂਦਾ ਹੈ
- ਸੂਚੀਆਂ, ਟਿਊਪਲ, ਮੈਪਿੰਗਾਂ ਅਤੇ ਸਟ੍ਰਕਟ NestedText ਸੂਚੀਆਂ ਅਤੇ ਡਿਕਸ਼ਨਰੀਆਂ ਨਾਲ ਮੇਲ ਖਾਂਦੇ ਹਨ
- ਐਨਮ ਸਤਰਾਂ ਜਾਂ ਇੱਕ-ਕੁੰਜੀ ਡਿਕਸ਼ਨਰੀ ਨਾਲ ਮੇਲ ਖਾਂਦੇ ਹਨ, ਯੂਨਿਟ ਵੇਰੀਐਂਟ ਅਤੇ ਡੇਟਾ ਵਾਲੇ ਵੇਰੀਐਂਟ ਦਾ ਸਮਰਥਨ ਕਰਦੇ ਹਨ
- `#[serde(untagged)]` ਅਤੇ `#[serde(borrow)]` ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ; ਉਧਾਰ ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ ਜ਼ੀਰੋ-ਕਾਪੀ ਹੈ

## ਵਾਪਸ ਲਿਖਣ ਦੇ ਨਿਯਮ

- ਇੰਡੈਂਟ ਸਥਿਰ 2 ਖਾਲੀ ਥਾਵਾਂ; ਨਵੀਂ ਲਾਈਨ ਜਾਂ ਸ਼ੁਰੂ/ਅੰਤ ਵਿੱਚ ਖਾਲੀ ਥਾਂ ਵਾਲੀਆਂ ਸਤਰਾਂ `>` ਮਲਟੀ-ਲਾਈਨ ਬਲਾਕ ਵਜੋਂ ਲਿਖੀਆਂ ਜਾਂਦੀਆਂ ਹਨ
- ਜਿਹੜੀਆਂ ਕੁੰਜੀਆਂ ਇੱਕ ਲਾਈਨ ਵਿੱਚ ਨਹੀਂ ਲਿਖੀਆਂ ਜਾ ਸਕਦੀਆਂ (ਜਿਨ੍ਹਾਂ ਵਿੱਚ `: `, ਸ਼ੁਰੂ/ਅੰਤ ਦੀ ਖਾਲੀ ਥਾਂ, ਨਵੀਂ ਲਾਈਨ, ਜਾਂ ਸਿੰਟੈਕਸ ਲੀਡਰ ਨਾਲ ਸ਼ੁਰੂ ਹੋਣਾ ਸ਼ਾਮਲ ਹੈ) ਉਹਨਾਂ ਨੂੰ `: ` ਮਲਟੀ-ਲਾਈਨ ਕੁੰਜੀ ਵਜੋਂ ਬਦਲਿਆ ਜਾਂਦਾ ਹੈ
- ਖਾਲੀ ਸੂਚੀ `[]` ਵਜੋਂ ਲਿਖੀ ਜਾਂਦੀ ਹੈ, ਖਾਲੀ ਡਿਕਸ਼ਨਰੀ `{}` ਵਜੋਂ, ਖਾਲੀ ਸਤਰ `key:` ਵਜੋਂ ਲਿਖੀ ਜਾਂਦੀ ਹੈ
- `\r\n` ਅਤੇ ਨੰਗੇ `\r` ਨੂੰ ਇਕਸਾਰ `\n` ਵਜੋਂ ਲਿਖਿਆ ਜਾਂਦਾ ਹੈ

## ਗ਼ਲਤੀਆਂ

NestedText ਵਿੱਚ ਸਕੀਮਾ ਬਾਊਂਡ ਨਹੀਂ ਹਨ, ਸਿੰਟੈਕਸ ਗਲਤੀਆਂ ਲਾਈਨ ਅਨੁਸਾਰ ਰਿਪੋਰਟ ਹੁੰਦੀਆਂ ਹਨ।

ਟੈਕਸਟ ਅਧਿਕਾਰਤ ਲਾਗੂਆਂ ਨਾਲ ਸ਼ਬਦ-ਦਰ-ਸ਼ਬਦ ਮਿਲਦਾ ਹੈ, ਜਿਵੇਂ `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`।

`from_str` ਅਤੇ `from_value` ਵਿੱਚ ਕਿਸਮ ਦਾ ਮੇਲ ਨਾ ਹੋਣਾ `Error::Msg` ਵਜੋਂ ਗਿਣਿਆ ਜਾਂਦਾ ਹੈ, ਲਾਈਨ ਨੰਬਰ ਨਹੀਂ ਹੁੰਦਾ।

## ਪ੍ਰਦਰਸ਼ਨ

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) ਦਾ ਵਾਸਤਵਿਕ ਟੈਸਟ: 200 ਨੈਸਟਡ ਡਿਕਸ਼ਨਰੀਆਂ, `aarch64`, `--profile bench`, ਹਰ ਓਪਰੇਸ਼ਨ ਦਾ ਸਮਾਂ ਅਤੇ ਹੀਪ ਐਲੋਕੇਸ਼ਨਾਂ ਦੀ ਗਿਣਤੀ।

| ਆਪਰੇਸ਼ਨ                  | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | ਅਲੋਕਾਵਾਂ ਦੀ ਗਿਣਤੀ |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| ਸਿੰਟੈਕਸ ਪ੍ਰਮਾਣਿਕੀਕਰਨ     | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849       |
| ਮੁੱਲ-ਟ੍ਰੀ ਵਿੱਚ ਵਿਸ਼ਲੇਸ਼ਣ | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849     |
| ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ (ਆਪਣਾ)  | 130 µs                   | 379 µs                                       | 2,438 vs 17,682   |
| ਡੀਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ (ਉਧਾਰ)  | 101 µs                   | 379 µs                                       | 638 vs 17,682     |
| ਸੀਰੀਅਲਾਈਜ਼ੇਸ਼ਨ           | 40 µs                    | 289 µs                                       | 2 vs 10,415       |

## ਸੀਮਾਵਾਂ

- ਬਾਈਟ ਐਰੇ ਦਾ ਸਮਰਥਨ ਨਹੀਂ ਹੈ, NestedText ਵਿੱਚ ਬਾਈਨਰੀ ਕਿਸਮ ਨਹੀਂ ਹੈ
- ਡਿਕਸ਼ਨਰੀ ਕੁੰਜੀਆਂ ਨੂੰ ਸਤਰਾਂ ਵਜੋਂ ਸੀਰੀਅਲਾਈਜ਼ ਕਰਨਾ ਲਾਜ਼ਮੀ ਹੈ, ਸੂਚੀ ਜਾਂ ਡਿਕਸ਼ਨਰੀ ਨੂੰ ਕੁੰਜੀ ਵਜੋਂ ਵਰਤਣ ਨਾਲ ਗਲਤੀ ਆਵੇਗੀ

ਇਕਸਾਰਤਾ ਟੈਸਟ ਅਧਿਕਾਰਤ ਟੈਸਟ ਸੈੱਟ ਦੇ 148 ਕੇਸਾਂ ਨੂੰ ਕਵਰ ਕਰਦੇ ਹਨ, ਵੈਧ ਦਸਤਾਵੇਜ਼ ਵਾਪਸ ਲਿਖਣ ਤੋਂ ਬਾਅਦ ਦੁਬਾਰਾ ਪਾਰਸ ਕਰਨ 'ਤੇ ਮੁੱਲ-ਰੁੱਖ ਅਣਬਦਲਿਆ ਰਹਿੰਦਾ ਹੈ।

ਗਲਤੀ ਟੈਕਸਟ ਅਤੇ ਲਾਈਨ ਨੰਬਰ ਦੀ ਸ਼ਬਦ-ਦਰ-ਸ਼ਬਦ ਤੁਲਨਾ ਲਈ `nt_syntax` ਟੈਸਟ ਵੇਖੋ।
