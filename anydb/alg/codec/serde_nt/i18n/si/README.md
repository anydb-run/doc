# serde_nt

[NestedText](https://nestedtext.org) වින්‍යාස ගොනු සහ මිනිසුන් විසින් සංස්කරණය කරන පෙළ සඳහා ය.

[serde](https://serde.rs) පරිසරය සමඟ සම්බන්ධ කරන විට, මුලින් අතරමැදි ගසක් ගොඩනඟා පසුව පරිවර්තනය කිරීම heap වෙන්කිරීම් සහ පිටපත් කිරීම්වල වියදම වැඩි කරයි.

`serde_nt` විසින් [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) මත පදනම් වී ප්‍රවාහාකාර ප්‍රතිවිකාලනීකරණය සහ විකාලනීකරණය සපයයි.

Deserialization ශුන්‍ය-පිටපත් ණයට ගැනීම් `&str` සහ `Cow<str>` සඳහා සහාය දක්වයි, පත්‍ර අගයන් අකුරු පෙළ ලෙසින් සංඛ්‍යා, boolean, char සහ enum වලට සිතියම් වේ.

## භාවිතය

ප්‍රදර්ශන කේතය [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) හි දැක්වේ.

ධාවන විධානය: `cargo run -p serde_nt --example conf`

```rust
//! NestedText එක ව්‍යුහයකට deserialize කර නැවත පෙළට serialize කරන්න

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

## අතුරුමුහුණත

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

NestedText පෙළ තනි-වාර ප්‍රවාහගතව `T` බවට deserialize කරයි, අතරමැදි ගසක් නොගොඩනඟයි, `&str` හෝ `Cow<'_, str>` කෙලින්ම ණයට ගත හැක.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

දැනටමත් විග්‍රහ කළ `nt_syntax::Value` අගය ගසෙන් `T` බවට deserialize කරයි.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

NestedText පෙළට තනි-වාර ප්‍රවාහගතව serialize කරයි, අතරමැදි `Value` ගසක් වෙන් නොකරයි, ප්‍රතිදානය අවසානයේ නව පේළියක් ඇත.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T` `nt_syntax::Value<'static>` බවට හිමිකම සහිතව serialize කරයි.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

`nt_syntax::Value` අගය ගස නැවත පෙළට ලියයි, පිරිසැලසුම් නීති `to_string` සමඟ සමාන වේ.

### Error සහ Result

`Error` හි `Syntax(nt_syntax::SyntaxError)` සහ `Msg(String)` අඩංගු වේ, අර්ථ දෝෂ සඳහා `Error::msg` සපයයි.

`Result<T>` යනු `Result<T, Error>` සඳහා alias වේ.

## වර්ග සිතියම්කරණය

- අකුරු පෙළ එලෙසම සිතියම් වේ; සංඛ්‍යා, boolean (`true`/`yes` සහ `false`/`no`, අකුරු විශාල/කුඩා නොසලකා), `char` සහ `FromStr` වර්ග අකුරු පෙළ ලෙසින් විග්‍රහ කරයි
- `Option<T>`: හිස් අගය `None` ට, හිස් නොවන අගය `Some` ට අනුරූප වේ
- ලැයිස්තු, tuple, සිතියම් සහ ව්‍යුහ NestedText ලැයිස්තු සහ ශබ්දකෝෂවලට අනුරූප වේ
- Enum අකුරු පෙළකට හෝ තනි යතුරක් සහිත ශබ්දකෝෂයකට අනුරූප වේ, ඒකක ප්‍රභේද සහ දත්ත සහිත ප්‍රභේද සඳහා සහාය දක්වයි
- `#[serde(untagged)]` සහ `#[serde(borrow)]` සඳහා සහාය දක්වයි; ණයට ගෙන deserialize කිරීම zero-copy වේ

## ආපසු ලිවීමේ නීති

- Indent නිශ්චිතව හිස්තැන් 2කි; නව පේළියක් හෝ ආරම්භ/අවසන් හිස්තැන් අඩංගු අකුරු පෙළ `>` බහු-පේළි කොටසක් ලෙස ලියයි
- තනි පේළියකින් ලිවිය නොහැකි යතුරු (`: `, ආරම්භ/අවසන් හිස්තැන්, නව පේළි, හෝ වාක්‍ය විද්‍යාත්මක හඳුන්වාදෙන ලකුණකින් ආරම්භ වන) `: ` බහු-පේළි යතුරක් ලෙස නැවත ලියයි
- හිස් ලැයිස්තුව `[]` ලෙස, හිස් ශබ්දකෝෂය `{}` ලෙස, හිස් අකුරු පෙළ `key:` ලෙස ලියයි
- `\r\n` සහ හුදකලා `\r` ඒකාකාරව `\n` ලෙස ලියයි

## දෝෂ

NestedText සඳහා schema සීමා නොමැත, වාක්‍ය විද්‍යාත්මක දෝෂ පේළි අනුව වාර්තා කරයි.

පණිවිඩ පෙළ නිල ක්‍රියාත්මක කිරීම සමඟ වචනයෙන් වචනයට සමාන වේ, උදා: `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

`from_str` සහ `from_value` හි වර්ග නොගැළපීම් `Error::Msg` ලෙස වර්ග කර ඇත, පේළි අංකයක් නොමැත.

## කාර්ය සාධනය

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) සත්‍ය පරීක්ෂණය: නෙස්ට් වචනකෝෂ 200ක්, `aarch64`, `--profile bench`, සෑම මෙහෙයුමකට ගතවන කාලය සහ හීප වෙන්කරගැනීම් සංඛ්‍යාව.

| මෙහය                        | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | වෙන්කිරීම් ගණන  |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| ව්‍යාකරණ තහවුරු කිරීම       | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| අගය වීක්ෂයට විශ්ලේෂණය       | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| ප්‍රති-දත්තීකරණය（ස්වාධීන） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| ප්‍රති-දත්තීකරණය（උදාගත）   | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| දත්තීකරණය                   | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## සීමාවන්

- Byte array සඳහා සහාය නැත, NestedText හි binary වර්ගයක් නොමැත
- ශබ්දකෝෂ යතුරු අකුරු පෙළ ලෙස serialize කළ යුතුය, ලැයිස්තුවක් හෝ ශබ්දකෝෂයක් යතුර ලෙස භාවිත කිරීම දෝෂයක් ලබා දේ

අනුකූලතා පරීක්ෂණ නිල පරීක්ෂණ කට්ටලයේ අවස්ථා 148ක් ආවරණය කරයි, වලංගු ලේඛන නැවත ලිවීමෙන් පසු නැවත විග්‍රහ කළ විට අගය ගස නොවෙනස්ව පවතී.

දෝෂ පණිවිඩ සහ පේළි අංක වචනයෙන් වචනයට සංසන්දනය `nt_syntax` පරීක්ෂණවල දැකගත හැක.
