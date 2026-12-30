# serde_nt

[NestedText](https://nestedtext.org) konfiguratsiya fayllari va qoʻlda tahrirlanadigan matnlar uchun.

[serde](https://serde.rs) ekotizimiga ulanishda avval oraliq daraxt qurib, keyin oʻzgartirish heap allokatsiyalari va nusxalash xarajatlarini oshiradi.

`serde_nt` [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) asosida oqimli deserializatsiya va serializatsiyani ta'minlaydi.

Deserializatsiya nol nusxalash bilan `&str` va `Cow<str>` ni qarzga olishni qoʻllab-quvvatlaydi; barg qiymatlari satr sifatida raqamlar, mantiqiy qiymatlar, belgilar va enumeratsiyalarga moslanadi.

## Foydalanish

Namuna kodni [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) da ko'ring.

Ishga tushirish buyrugʻi: `cargo run -p serde_nt --example conf`

```rust
//! NestedText’ni strukturaga deserializatsiya qilib, so‘ng matnga qayta serializatsiya qiladi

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

## Interfeys

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

NestedText matnini bir marta oqimli ravishda `T` ga deserializatsiya qiladi, oraliq daraxt qurmaydi va toʻgʻridan-toʻgʻri `&str` yoki `Cow<'_, str>` ni qarzga olishi mumkin.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Allaqachon tahlil qilingan `nt_syntax::Value` qiymat daraxtidan `T` ga deserializatsiya qiladi.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Bir marta oqimli ravishda NestedText matniga serializatsiya qiladi, oraliq `Value` daraxtini allokatsiya qilmaydi va chiqish oxirida yangi qator belgisi boʻladi.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T` ni egalik qiluvchi `nt_syntax::Value<'static>` ga serializatsiya qiladi.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

`nt_syntax::Value` qiymat daraxtini matnga qayta yozadi; formatlash qoidalari `to_string` bilan bir xil.

### Error va Result

`Error` `Syntax(nt_syntax::SyntaxError)` va `Msg(String)` ni oʻz ichiga oladi; `Error::msg` semantik xatolarni yaratishni taqdim etadi.

`Result<T>` `Result<T, Error>` uchun taxallus.

## Tur xaritalash

- Satrlar oʻzgarishsiz moslanadi; raqamlar, mantiqiy qiymatlar (`true`/`yes` va `false`/`no`, katta-kichik harfga sezgir emas), `char` va `FromStr` turlari satr sifatida tahlil qilinadi
- `Option<T>`: boʻsh qiymat `None` ga, boʻsh boʻlmagan qiymat `Some` ga mos keladi
- Roʻyxatlar, kortejlar, xaritalar va strukturalar NestedText roʻyxatlari va lugʻatlariga mos keladi
- Enumeratsiyalar satr yoki bitta kalitli lugʻatga mos keladi; birlik variantlari va maʼlumotli variantlarni qoʻllab-quvvatlaydi
- `#[serde(untagged)]` va `#[serde(borrow)]` ni qoʻllab-quvvatlaydi; qarzga olish bilan deserializatsiya nol nusxalashda boʻladi

## Qayta yozish qoidalari

- Chekinish qatʼiy 2 boʻsh joydan iborat; yangi qator yoki bosh/oxirida boʻsh joy boʻlgan satrlar `>` koʻp qatorli blok sifatida yoziladi
- Bir qatorda yozib boʻlmaydigan kalitlar (`: `, bosh/oxiridagi boʻsh joy, yangi qator yoki sintaksis boshlovchi belgisi bilan boshlanadiganlar) `: ` koʻp qatorli kalit sifatida qayta yoziladi
- Boʻsh roʻyxat `[]`, boʻsh lugʻat `{}`, boʻsh satr `key:` shaklida yoziladi
- `\r\n` va yalangʻoch `\r` yagona `\n` shaklida yoziladi

## Xatolar

NestedText sxema cheklovlariga ega emas; sintaksis xatolari qatorlar boʻyicha xabar qilinadi.

Xabar matnlari rasmiy implementatsiya bilan soʻzma-soʻz bir xil, masalan `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

`from_str` va `from_value` da tur mos kelmasligi `Error::Msg` ga kiritiladi va qator raqami koʻrsatilmaydi.

## Unumdorlik

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) amaliy sinovi: 200 ta ichma-ich lug'at, `aarch64`, `--profile bench`, har bir operatsiya sarflaydigan vaqt va heap ajratishlar soni.

| Amal                            | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Ajratib olishlar soni |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Sintaksis tekshiruvi            | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849           |
| Qiymat daraxasiga tahlil qilish | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849         |
| Deserializatsiya (ega)          | 130 µs                   | 379 µs                                       | 2,438 vs 17,682       |
| Deserializatsiya (qarazli)      | 101 µs                   | 379 µs                                       | 638 vs 17,682         |
| Serializatsiya                  | 40 µs                    | 289 µs                                       | 2 vs 10,415           |

## Cheklovlar

- Bayt massivlari qoʻllab-quvvatlanmaydi; NestedText da ikkilik turi yoʻq
- Lugʻat kalitlari satr sifatida serializatsiya qilinishi shart; roʻyxat yoki lugʻatni kalit sifatida ishlatish xatolik beradi

Muvofiqlik testlari rasmiy test toʻplamining 148 ta holatini qamrab oladi; qonuniy hujjatlar qayta yozilgandan soʻng qayta tahlil qilinganda qiymat daraxti oʻzgarmaydi.

Xato xabarlari va qator raqamlarining soʻzma-soʻz taqqoslanishi `nt_syntax` testlarida koʻrish mumkin.
