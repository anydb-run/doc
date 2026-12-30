# serde_nt

[NestedText](https://nestedtext.org) کنفیگریشن فائلوں اور دستی طور پر ترمیم شدہ متن کے لیے ہے۔

[serde](https://serde.rs) ایکو سسٹم سے مربوط ہوتے وقت، پہلے درمیانی درخت بنا کر پھر تبدیل کرنے سے ہیپ مختص کرنے اور کاپی کرنے کا خرچ بڑھ جاتا ہے۔

`serde_nt`، [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) پر مبنی ہے اور اسٹریمنگ ڈی سیرلائزیشن اور سیرلائزیشن فراہم کرتا ہے۔

ڈی سیریلائزیشن `&str` اور `Cow<str>` کے زیرو کاپی ادھار کی حمایت کرتی ہے، پتی قدریں سٹرنگ کے طور پر اعداد، بولین، کریکٹر اور اینمز میں میپ ہوتی ہیں۔

## استعمال

نمائشی کوڈ کے لیے [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) دیکھیں۔

چلانے کا کمانڈ:`cargo run -p serde_nt --example conf`

```rust
//! NestedText کو اسٹرکٹ میں ڈی سیریلائز کریں، پھر دوبارہ متن میں سیریلائز کریں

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

## انٹرفیس

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

ایک پاس میں اسٹریمنگ انداز میں NestedText متن کو `T` میں ڈی سیریلائز کرتا ہے، درمیانی درخت نہیں بناتا، اور براہ راست `&str` یا `Cow<'_, str>` ادھار لے سکتا ہے۔

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

پہلے سے پارس شدہ `nt_syntax::Value` ویلیو ٹری سے `T` میں ڈی سیریلائز کرتا ہے۔

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

ایک پاس میں اسٹریمنگ انداز میں NestedText متن میں سیریلائز کرتا ہے، درمیانی `Value` درخت مختص نہیں کرتا، اور آؤٹ پٹ کے آخر میں نیو لائن ہوتی ہے۔

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T` کو ملکیت رکھنے والے `nt_syntax::Value<'static>` میں سیریلائز کرتا ہے۔

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

`nt_syntax::Value` ویلیو ٹری کو دوبارہ متن میں لکھتا ہے، ترتیب و ترتیب کے قواعد `to_string` کے مطابق ہیں۔

### Error اور Result

`Error` میں `Syntax(nt_syntax::SyntaxError)` اور `Msg(String)` شامل ہیں، اور `Error::msg` سیمنٹک غلطی بنانے کے لیے دستیاب ہے۔

`Result<T>`، `Result<T, Error>` کا عرف (alias) ہے۔

## ٹائپ میپنگ

- سٹرنگز جوں کی توں میپ ہوتی ہیں؛ اعداد، بولین (`true`/`yes` اور `false`/`no`، کیس غیر حساس)، `char` اور `FromStr` اقسام سٹرنگ کے طور پر پارس ہوتی ہیں
- `Option<T>`:خالی قدر `None` کے مطابق ہے، غیر خالی قدر `Some` کے مطابق ہے
- فہرستیں، ٹپلز، میپنگز اور اسٹرکٹس NestedText کی فہرست اور ڈکشنری کے مطابق ہیں
- اینمز سٹرنگ یا واحد کلید والی ڈکشنری کے مطابق ہیں، یونٹ ویریئنٹس اور ڈیٹا والے ویریئنٹس کی حمایت کرتی ہیں
- `#[serde(untagged)]` اور `#[serde(borrow)]` کی حمایت کرتا ہے؛ ادھار والی ڈی سیریلائزیشن زیرو کاپی ہے

## واپس لکھنے کے قواعد

- انڈینٹیشن مقررہ 2 اسپیس ہے؛ نیو لائن یا شروع/آخر میں خالی جگہ والی سٹرنگ کو `>` ملٹی لائن بلاک کے طور پر لکھا جاتا ہے
- جو کلیدیں ایک سطر میں نہیں لکھی جا سکتیں (جن میں `: `، شروع/آخر میں خالی جگہ، نیو لائن، یا گرامر کے ابتدائی نشان سے شروع ہونا شامل ہے) انہیں `: ` ملٹی لائن کلید کے طور پر دوبارہ لکھا جاتا ہے
- خالی فہرست `[]` کے طور پر، خالی ڈکشنری `{}` کے طور پر، خالی سٹرنگ `key:` کے طور پر لکھی جاتی ہے
- `\r\n` اور خالی `\r` یکساں طور پر `\n` کے طور پر لکھے جاتے ہیں

## خرابیاں

NestedText میں اسکیما پابندی نہیں ہے، نحوی غلطیاں سطر کے حساب سے رپورٹ ہوتی ہیں۔

پیغامات سرکاری امپلیمنٹیشن سے لفظ بلفظ مطابق ہیں، مثلاً `invalid indentation.`، `duplicate key: name.`، `expected ‘:’, found ‘}’.`۔

`from_str` اور `from_value` کی قسم میں عدم مطابقت کو `Error::Msg` میں شمار کیا جاتا ہے، بغیر سطر نمبر کے۔

## کارکردگی

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) کا حقیقی ٹیسٹ: 200 نیسٹڈ ڈکشنریز، `aarch64`، `--profile bench`، ہر آپریشن کا وقت اور ہیپ الاکیشنز کی تعداد۔

| آپریشن                   | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | اقسام کی تعداد       |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| سائنٹیکس کی تصدیق        | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 بمقابلہ 13,849     |
| ویلو ٹری میں پارس کرنا   | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 بمقابلہ 13,849   |
| ڈی سیلیلائزیشن (مالکانہ) | 130 µs                   | 379 µs                                       | 2,438 بمقابلہ 17,682 |
| ڈی سیلیلائزیشن (قرضی)    | 101 µs                   | 379 µs                                       | 638 بمقابلہ 17,682   |
| سیریلائزیشن              | 40 µs                    | 289 µs                                       | 2 بمقابلہ 10,415     |

## حدود

- بائٹ ایرے کی حمایت نہیں ہے، NestedText میں بائنری قسم نہیں ہے
- ڈکشنری کی کلیدوں کو لازماً سٹرنگ میں سیریلائز کرنا ہوگا، فہرست یا ڈکشنری کو کلید بنانے پر غلطی آئے گی

مطابقت کے ٹیسٹ سرکاری ٹیسٹ سیٹ کے 148 کیسز کا احاطہ کرتے ہیں؛ درست دستاویز کو دوبارہ لکھنے کے بعد دوبارہ پارس کرنے پر ویلیو ٹری غیر تبدیل رہتا ہے۔

غلطی کے پیغامات اور سطر نمبروں کا لفظ بلفظ موازنہ `nt_syntax` ٹیسٹ میں دیکھیں۔
