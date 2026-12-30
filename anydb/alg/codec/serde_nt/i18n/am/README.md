# serde_nt

[NestedText](https://nestedtext.org) ለማዋቀሪያ ፋይሎች እና በሰው ለሚቀየሩ ጽሑፎች የተዘጋጀ。

ከ [serde](https://serde.rs) ሥነ-ምህዳር ጋር ሲገናኝ፣ መካከለኛ ዛፍን አስቀድሞ መገንባትና ከዚያ መቀየር የሂፕ መመደብንና የመቅዳትን ወጪ ይጨምራል。

`serde_nt` በ [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) ላይ በመመሥረት ስትሪም ዳይሴሪያላይዜሽን እና ሲሪያላይዜሽን ይሰጣል።

ዲሴሪያላይዜሽን ዜሮ ኮፒ የሆነ የ`&str` እና `Cow<str>` ብድርን ይደግፋል፤ የቅጠል እሴቶች እንደ ሕብረቁምፊ ወደ ቁጥሮች፣ ቡሊያኖች፣ ቁምፊዎች እና ኢኑሞች ይካርታሉ。

## አጠቃቀም

የምሳሌ ኮዱን [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) ውስጥ ይገኛሉ።

የማስኬጃ ትዕዛዝ：`cargo run -p serde_nt --example conf`

```rust
//! NestedTextን ወደ አወቃቀር ዲሴሪያላይዝ አድርጎ፣ በመቀጠል ወደ ጽሑፍ ሴሪያላይዝ ይመልሳል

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

## መገናኛ

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

በአንድ ምዕራፍ ዥረት NestedText ጽሑፍን ወደ `T` ዲሴሪያላይዝ ያደርጋል፤ መካከለኛ ዛፍ አይገነባም፤ `&str` ወይም `Cow<'_, str>` በቀጥታ መበደር ይችላል。

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

ከተተነተነው የ`nt_syntax::Value` እሴት ዛፍ ወደ `T` ዲሴሪያላይዝ ያደርጋል。

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

በአንድ ምዕራፍ ዥረት ወደ NestedText ጽሑፍ ሴሪያላይዝ ያደርጋል፤ መካከለኛ `Value` ዛፍ አይመድብም፤ በውጤቱ መጨረሻ አዲስ መስመር ይኖራል。

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T`ን ወደ ሙሉ ባለቤትነት ያለው `nt_syntax::Value<'static>` ሴሪያላይዝ ያደርጋል。

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

የ`nt_syntax::Value` እሴት ዛፍን ወደ ጽሑፍ ይመልሳል፤ የአቀማመጥ ደንቦቹ ከ`to_string` ጋር አንድ ናቸው。

### ስህተት እና Result

`Error` የ`Syntax(nt_syntax::SyntaxError)` እና `Msg(String)` ያካትታል፤ ለትርጉም ስህተቶች መፍጠሪያ `Error::msg` ይሰጣል。

`Result<T>` የ`Result<T, Error>` ተለዋጭ ስም ነው。

## የአይነት መመሳሰል

- ሕብረቁምፊዎች እንዳሉ ይካርታሉ፤ ቁጥሮች፣ ቡሊያኖች (`true`/`yes` እና `false`/`no`፣ ፊደል መጠን የማይለዩ)፣ `char` እና `FromStr` አይነቶች እንደ ሕብረቁምፊ ይተነተናሉ
- `Option<T>`：ባዶ እሴት ከ`None` ጋር ይዛመዳል፣ ባዶ ያልሆነ እሴት ከ`Some` ጋር ይዛመዳል
- ዝርዝሮች፣ ቱፕሎች፣ ካርታዎች እና አወቃቀሮች ከNestedText ዝርዝሮች እና መዝገበ-ቃላቶች ጋር ይዛመዳሉ
- ኢኑሞች ከሕብረቁምፊ ወይም ከአንድ-ቁልፍ መዝገበ-ቃላት ጋር ይዛመዳሉ፤ ባዶ ተለዋጮችን እና ውሂብ ያላቸውን ተለዋጮች ይደግፋል
- `#[serde(untagged)]` እና `#[serde(borrow)]` ይደግፋል፤ ብድር ዲሴሪያላይዜሽን ዜሮ ኮፒ ነው

## የመመለሻ ደንቦች

- ማስገቢያው በቋሚነት 2 ክፍተቶች ነው፤ አዲስ መስመር ወይም በመጀመሪያ/መጨረሻ ክፍተት ያለው ሕብረቁምፊ እንደ `>` ብዙ-መስመር ብሎክ ይጻፋል
- በአንድ መስመር ሊጻፉ የማይችሉ ቁልፎች (`: `፣ የመጀመሪያ/መጨረሻ ክፍተት፣ አዲስ መስመር ወይም በአገባብ መመሪያ ምልክት የሚጀምሩ) እንደ `: ` ብዙ-መስመር ቁልፍ ይጻፋሉ
- ባዶ ዝርዝር እንደ `[]`፣ ባዶ መዝገበ-ቃላት እንደ `{}`፣ ባዶ ሕብረቁምፊ እንደ `key:` ይጻፋል
- `\r\n` እና ብቻውን `\r` በአንድነት እንደ `\n` ይጻፋሉ

## ስህተቶች

NestedText የስነ-ቅርጽ ገደብ የለውም፤ የአገባብ ስህተቶች በመስመር ይዘገባሉ。

የጽሑፍ ይዘት ከኦፊሴላዊው አተገባበር ጋር ቃል በቃል አንድ ነው፣ ለምሳሌ `invalid indentation.`፣ `duplicate key: name.`፣ `expected ‘:’, found ‘}’.`。

የ`from_str` እና `from_value` የአይነት አለመመጣጠን በ`Error::Msg` ስር ይመደባል፣ የመስመር ቁጥር አያካትትም。

## አፈጻጸም

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) ዋና ሙከራ፦ 200 የተወላለፉ ዲክሽነሪዎች፣ `aarch64`፣ `--profile bench`፣ በእያንዳንዱ ኦፕሬሽን የሚወስደው ጊዜና የሆፕ አሎኬሽን ብዛት።

| ምግባረ ትግበራ      | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | የማዋጫ ቁጥር        |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| የቋንቋ ምርመራ      | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| ወደ ዋጋ-ጥልፍ ማጣራት | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| መግለቢያ（ባቅላት）  | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| መግለቢያ（ተሸካም）  | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| ማብራሪያ          | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## ገደቦች

- የባይት ድርድሮች አይደገፉም፤ NestedText ሁለትዮሽ አይነት የለውም
- የመዝገበ-ቃላት ቁልፎች እንደ ሕብረቁምፊ መሆን አለባቸው፤ ዝርዝር ወይም መዝገበ-ቃላት እንደ ቁልፍ መጠቀም ስህተት ያስነሳል

የተኳሃኝነት ሙከራዎች የኦፊሴላዊውን የፈተና ስብስብ 148 ጉዳዮችን ይሸፍናሉ፤ ትክክለኛ ሰነዶች ከተመለሱ በኋላ እንደገና ሲተነተኑ የእሴት ዛፉ ሳይቀየር ይቆያል。

የስህተት ጽሑፍ እና የመስመር ቁጥር ቃል በቃል ማመሳከሪያ በ`nt_syntax` ሙከራዎች ይመልከቱ。
