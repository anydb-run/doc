# nt_syntax

[NestedText](https://nestedtext.org) විග්‍රහ කිරීමේදී, වචනාක්ෂර කැඩීම, ඉන්ඩෙන්ටේෂන් තහවුරු කිරීම සහ අගය-ගස ගොඩනැගීම බහු-පාස් ස්කෑන් වලට බෙදීම නිසා heap allocations සහ copies කිහිපයක් සිදුවේ.

`nt_syntax` තනි පාස් ස්කෑනයක් තුළ ව්‍යාකරණ තහවුරු කිරීම, zero-copy අගය-ගස විග්‍රහ කිරීම, පේළි-මට්ටමේ streaming ස්කෑනය සහ i18n උපකුල උපුටා ගැනීම සම්පූර්ණ කරයි.

තනි-පේළි යතුරු සහ අගයන් සියල්ලම ඍජුවම input slices වලින් borrow කරයි.

ඉහළ ස්තරයේ ඇති [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) සහ [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) සියල්ලම මෙම වාක්‍ය විද්‍යා ස්තරය මත පදනම් වේ.

## භාවිතය

ප්‍රදර්ශන කේතය සඳහා [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) බලන්න.

ධාවන විධානය:`cargo run -p nt_syntax --example parse`

```rust
//! NestedText තහවුරු කර විග්‍රහ කර, පේළි අංක සහිත i18n උපකුල ගස උපුටා ගන්න

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("හිස් නොවන ලේඛනය");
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

## අතුරුමුහුණත

### check

`pub fn check(src: &str) -> Result<()>`

තනි පාස් එකකින් ව්‍යාකරණය තහවුරු කරයි, එසේම පේළිය තුළ තනි CR ප්‍රතික්ෂේප කරයි; මෙය පේළි-අනුකූල write-back විස්ථාපනය වැළැක්වීමටය.

ව්‍යාකරණ දෝෂ උපකුල සීමා දෝෂවලට වඩා ප්‍රමුඛ වේ; ආදානය නීති විරෝධී වූ විට තනි CR සීමාව ලෙස වැරදි ලෙස වාර්තා නොකරයි.

### validate

`pub fn validate(src: &str) -> Result<()>`

ලේඛන ව්‍යාකරණය පමණක් තහවුරු කරයි, containers ගොඩනගන්නේ නැත, බහු-පේළි strings එකට එකතු කරන්නේද නැත.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

ලේඛනය `Value` ලෙස විග්‍රහ කරයි; හිස් ලේඛනයක් හෝ comments සහ blank lines පමණක් අඩංගු ආදානයක් සඳහා `None` ලබා දෙයි.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

i18n උපකුල ගස විග්‍රහ කර, 1 සිට ආරම්භ වන පේළි අංක සහිත `Entry` ලැයිස්තුවක් ලබා දෙයි.

root dict, nested dict, තනි-පේළි හෝ බහු-පේළි strings, සහ pure-string lists සඳහා සහාය දක්වයි.

උපකුලයෙන් ඔබ්බට යන ආකෘති (top-level non-dict, inline collections, multiline keys, nested lists, line තුළ bare CR) සඳහා මුලින්ම සම්පූර්ණ ව්‍යාකරණ තහවුරු කිරීම ධාවනය වේ.

ඉන්පසුව `SyntaxError::Unsupported` වාර්තා කරයි.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

මුලින්ම `check` ධාවනය කර, පසුව පරිවර්තනය කළ හැකි අගය කොටස් ස්කෑන් කර, byte span, indent, line structure සහ text ලබා දෙයි; හිස් අගයන් සඳහා items නිපදවන්නේ නැත.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

තනි-පේළි `[...]` හෝ `{...}` inline collections zero-copy ලෙස `Value` බවට විග්‍රහ කරයි.

### line_iter සහ Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

හිස් නොවන සහ comment නොවන `Line` streaming ලෙස නිපදවයි:

- `line_no`:පේළි අංකය
- `start` / `end` / `after`:වත්මන් පේළියේ ආරම්භක/අවසන් offsets සහ ඊළඟ පේළියේ ආරම්භක byte offset
- `depth` / `rest`:indent spaces ගණන සහ de-indented body

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`, `as_str`, `as_list`, `as_dict` සහ `into_owned` ක්‍රම ලබා දෙයි.

### Entry සහ Node

`Entry<'a>` dict key `key`, line number `line_no` සහ value node `node` වාර්තා කරයි.

`Node<'a>` `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` සහ `Dict(Vec<Entry<'a>>)` වෙන්කර හඳුනාගනී.

### Item සහ Kind

`Item<'a>` byte span `span`, indent spaces ගණන `indent`, line structure `kind` සහ text `text` ගබඩා කරයි.

`Kind<'a>` `Block` (`>` multiline block), `List` (`-` list item) සහ `Dict(&'a str)` (colon සහිත dict label) වෙන්කර හඳුනාගනී.

### render_inline, render_block සහ push_indent

write-back primitives:

- `render_inline(out, indent, tag, text)`:තනි-පේළි tag සහ value ලියයි; `text` තුළ newline එකක් ඇත්නම් හෝ list item `key: val` ආකාරයෙන් ඇත්නම් `>` block බවට පරිවර්තනය කරයි
- `render_block(out, indent, text)`:බහු-පේළි `>` block ලෙස ලියයි, `\r\n` සහ `\r` `\n` බවට එකසේ කරයි
- `push_indent(out, indent)`:පෙරටු indent spaces කණ්ඩායම් ලෙස ලියයි

### SyntaxError සහ Result

`SyntaxError` ව්‍යාකරණ දෝෂ `Line { line_no, msg }` සහ උපකුල සීමා `Unsupported { line_no, msg }` ලෙස බෙදේ.

`line`, `unsupported`, `is_unsupported` සහ `dup_key` ක්‍රම ලබා දෙයි.

`Result<T>` යනු `Result<T, SyntaxError>` සඳහා alias එකකි.

## අර්ථ විද්‍යාව

- state machine එක තනි traversal එකක් තුළ line classification, indentation validation, duplicate key check සහ tree construction සම්පූර්ණ කරයි; `validate` එකම state machine එක භාවිත කරයි නමුත් containers allocate නොකරයි
- තනි-පේළි keys සහ single-line values input slices වලින් borrow කරයි; බහු-පේළි `>` blocks ඒකාබද්ධ කරන විට පමණක් strings allocate කරයි
- නිල NestedText test suite හි cases 148ම සමත් වේ; UTF-8 cases 66ක් message සහ line number එකින් එක සසඳා ඇත, තවත් UTF-8 නොවන cases 2ක් decoding layer එකේදී ප්‍රතික්ෂේප වේ
- nesting depth උපරිමය 256 වේ; ඉක්මවූ විට දෝෂයක් ලබා දෙයි, calling thread stack overflow නොවේ
- blank lines සහ comments ඉවත් කිරීමෙන් පසු, එකම indent එකක් සහිත යාබද `>` lines එක් අගයක් ලෙස ඒකාබද්ධ වේ; `scan` හි `span` මුළු multiline block එකම ආවරණය කරයි
- `- <key>: <value>` list inline mapping සඳහා දිගු සහාය (keys ASCII letters, digits සහ `_`/`-`/`.` පමණි); `parse_tree` සහ `scan` මෙම ආකෘතිය ප්‍රතික්ෂේප කරයි
