# serde_nt

[NestedText](https://nestedtext.org) тохиргооны файл болон хүн гараар зэрэгцэх текстэнд зориулагдсан.

[serde](https://serde.rs) экосистемтэй холбохдоо эхлээд дундын модыг байгуулж дараа нь хөрвүүлэх нь хучурын тохиргоо болон хуулбарын ачааллыг нэмэгдүүлдэг.

`serde_nt` нь [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) дээр тулгуурлан урсгал хэлбэрийн сериалчлал, десериалчлалыг хангана.

Десериализац нь тэг хуулбартай зээл `&str` болон `Cow<str>`-ийг дэмждэг, нугас утгуудыг мөрөөр тоо, хоёр утга, тэмдэг, enum рүү хөрвүүлдэг.

## Хэрэглээ

Жишээ кодыг [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs)-д харна уу.

Ажиглуулах тул: `cargo run -p serde_nt --example conf`

```rust
//! NestedText-ийг бүтэц рүү десериализац, дараа нь текст рүү сериализац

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

## Интерфейс

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Нэг хэлхээний урсгаар NestedText мөрийг `T` рүү десериализац, дундын мод үүсгэхгүй, шууд `&str` эсвэл `Cow<'_, str>` зээлж болно.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Зэрэгцсэн `nt_syntax::Value` утга модноос `T` рүү десериализац.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Нэг хэлхээний урсгаар NestedText текст рүү сериализац, дундын `Value` мод тохиргоогүй, гаралтын эцэст мөр нэмэгдэнэ.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T`-ийг эрхтэй `nt_syntax::Value<'static>` рүү сериализац.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

`nt_syntax::Value` утга модыг текст рүү буцаах бичих, зохион байгуулалтын дүрэм `to_string`-той ижил.

### Error ба Result

`Error` нь `Syntax(nt_syntax::SyntaxError)` болон `Msg(String)` агуулна, `Error::msg` гадаргуйн алдаа үүсгэхийг хангана.

`Result<T>` нь `Result<T, Error>`-ийн нэр болон.

## Төрлийн зураглал

- Мөр нь өөрчлөгдөхгүй; тоо, хоёр утга (`true`/`yes` болон `false`/`no`, хэмжээний ялгалгүй), `char` болон `FromStr` тийпүүд мөрөөр бичигдэнэ
- `Option<T>`: хоосон утга `None`, хоосон биш утга `Some`
- Жагсаалт, хос, зөөлтийн дүрэм, бүтэц нь NestedText жагсаалт болон тоолуурын дүрэмтэй ижил
- Enum нь мөр эсвэл нэг түлхүүрийн тоолуурын дүрэмтэй ижил, нэгэн хувилбар болон мэдээлэлтэй хувилбарыг дэмждэг
- `#[serde(untagged)]` болон `#[serde(borrow)]`-ийг дэмждэг; зээлсэн десериализац нь тэг хуулбартай

## Буцааж бичих дүрэм

- Ноголсон нь 2 заагтай; мөр нэмэлт эсвэл эх эцсийн зайтай мөр нь `>` олон мөр хэсэг болж бичигдэнэ
- Нэг мөрөнд бичиж болохгүй түлхүүр (`: `, эх эцсийн зай, мөр нэмэлт, эсвэл синтаксисын тэмдэгээр эхлэх) нь `: ` олон мөр түлхүүр болж хувирна
- Хоосон жагсаалт `[]`, хоосон тоолуурын дүрэм `{}`, хоосон мөр `key:` болж бичигдэнэ
- `\r\n` болон цэвэр `\r` нийтлэг `\n` болж бичигдэнэ

## Алдаа

NestedText-д загварын хязгаарлалт байхгүй, синтаксисын алдааг мөрлөөр илгээх бэлнэ.

Мэдээллийн өнгөнүүд албан ёсны хэрэгжүүлэлттэй үг бүрээр ижил, жишээ нь `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`。

`from_str` болон `from_value`-ийн тийп таарахгүй нь `Error::Msg` болгон ангилагдана, мөрний дугааргүй.

## Гүйцэтгэл

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench)-ийн бодит хэмжилт: 200 ширхэг доторчлолтой цүнх, `aarch64`, `--profile bench`, ажиллагаа бүрийн зарцуулсан хугацаа болон хэвтээ сангийн хуваарилалтын тоо.

| Үйлдэл                   | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Хуваарилах тоо  |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Синтакс хяналт           | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| Утгын мод руу зааглах    | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| Де-сериализац（эзэмшил） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| Де-сериализац（зээлэл）  | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| Сериализац               | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## Хязгаарлалт

- Байтын цувааг дэмжэхгүй, NestedText-д хоёртын тийп байхгүй
- Тоолуурын дүрмийн түлхүүр нь мөрөөр сериализацлагдах ёстой, жагсаалт эсвэл тоолуурын дүрмийг түлхүүр болгон ашиглах нь алдаа үүсгэнэ

Нийцлийн туршилт албан ёсны туршилтын цуглуулгийн 148 тохиолдлыг хамарна, хууль ёсны баримт бичгийг буцааж бичиж дахин зэрэгцэхэд утга мод өөрчлөгдөхгүй.

Алдааны мэдээлэл болон мөрний дугаарын үг бүрээр харьцуулалтыг `nt_syntax` туршилт дээр үзэж болно.
