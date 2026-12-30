# serde_nt

[NestedText](https://nestedtext.org) કન્ફિગરેશન ફાઇલો અને માનવ-સંપાદિત ટેક્સ્ટ માટે。

[serde](https://serde.rs) ઇકોસિસ્ટમ સાથે જોડાણ કરતી વખતે, પહેલા મધ્યવર્તી વૃક્ષ બનાવીને પછી રૂપાંતર કરવાથી હીપ ફાળવણી અને કોપી ઓવરહેડ વધે છે。

`serde_nt` એ [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) પર આધારિત સ્ટ્રીમિંગ ડીસિરિયલાઇઝેશન અને સિરિયલાઇઝેશન પ્રદાન કરે છે.

ડિસેરિયલાઇઝેશન ઝીરો-કોપી બોરોઇંગ `&str` અને `Cow<str>` ને સપોર્ટ કરે છે, લીફ મૂલ્યોને સ્ટ્રિંગ તરીકે સંખ્યાઓ, બુલિયન, અક્ષરો અને એનમમાં મેપ કરે છે。

## વપરાશ

ડેમો કોડ માટે [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) જુઓ.

ચલાવવાનો આદેશ: `cargo run -p serde_nt --example conf`

```rust
//! NestedText ને સ્ટ્રક્ચરમાં ડિસેરિયલાઇઝ કરો, પછી ટેક્સ્ટમાં પાછું સિરિયલાઇઝ કરો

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

## ઇન્ટરફેસ

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

એક પાસમાં સ્ટ્રીમિંગ રીતે NestedText ટેક્સ્ટને `T` માં ડિસેરિયલાઇઝ કરે છે, મધ્યવર્તી વૃક્ષ બનાવતું નથી, સીધું `&str` અથવા `Cow<'_, str>` બોરો કરી શકે છે。

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

પાર્સ કરેલ `nt_syntax::Value` મૂલ્ય વૃક્ષમાંથી `T` માં ડિસેરિયલાઇઝ કરે છે。

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

એક પાસમાં સ્ટ્રીમિંગ રીતે NestedText ટેક્સ્ટમાં સિરિયલાઇઝ કરે છે, મધ્યવર્તી `Value` વૃક્ષ ફાળવતું નથી, આઉટપુટના અંતે ન્યૂલાઇન હોય છે。

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T` ને માલિકી ધરાવતા `nt_syntax::Value<'static>` માં સિરિયલાઇઝ કરે છે。

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

`nt_syntax::Value` મૂલ્ય વૃક્ષને ટેક્સ્ટમાં પાછું લખે છે, ફોર્મેટિંગ નિયમો `to_string` સાથે સુસંગત છે。

### Error અને Result

`Error` માં `Syntax(nt_syntax::SyntaxError)` અને `Msg(String)` છે, અને સિમેન્ટિક એરર બનાવવા માટે `Error::msg` પ્રદાન કરે છે。

`Result<T>` એ `Result<T, Error>` નું ઉપનામ છે。

## ટાઇપ મેપિંગ

- સ્ટ્રિંગ જેમ છે તેમ મેપ થાય છે; સંખ્યાઓ, બુલિયન (`true`/`yes` અને `false`/`no`, કેસ-અસંવેદનશીલ), `char` અને `FromStr` પ્રકારો સ્ટ્રિંગ તરીકે પાર્સ થાય છે
- `Option<T>`: ખાલી મૂલ્ય `None` ને અનુરૂપ, બિન-ખાલી મૂલ્ય `Some` ને અનુરૂપ
- લિસ્ટ, ટ્યુપલ, મેપિંગ અને સ્ટ્રક્ચર NestedText લિસ્ટ અને ડિક્શનરીને અનુરૂપ છે
- એનમ સ્ટ્રિંગ અથવા એક-કી ડિક્શનરીને અનુરૂપ છે, યુનિટ વેરિઅન્ટ અને ડેટા સાથેના વેરિઅન્ટને સપોર્ટ કરે છે
- `#[serde(untagged)]` અને `#[serde(borrow)]` ને સપોર્ટ કરે છે; બોરોઇંગ ડિસેરિયલાઇઝેશન ઝીરો-કોપી છે

## લેખન પાછું લખવાના નિયમો

- ઇન્ડેન્ટેશન નિશ્ચિત 2 સ્પેસ; ન્યૂલાઇન અથવા આગળ-પાછળની ખાલી જગ્યા ધરાવતા સ્ટ્રિંગને `>` મલ્ટીલાઇન બ્લોક તરીકે લખવામાં આવે છે
- એક લાઇનમાં લખી ન શકાય તેવી કી (`: ` ધરાવે, આગળ-પાછળની ખાલી જગ્યા ધરાવે, ન્યૂલાઇન ધરાવે, અથવા સિન્ટેક્સ પ્રારંભિક ચિહ્નથી શરૂ થાય) ને `: ` મલ્ટીલાઇન કી તરીકે ફરીથી લખવામાં આવે છે
- ખાલી લિસ્ટ `[]` તરીકે લખાય છે, ખાલી ડિક્શનરી `{}` તરીકે લખાય છે, ખાલી સ્ટ્રિંગ `key:` તરીકે લખાય છે
- `\r\n` અને સાદું `\r` એકરૂપે `\n` તરીકે લખાય છે

## ભૂલો

NestedText માં સ્કીમા અવરોધ નથી, સિન્ટેક્સ ભૂલો લાઇન પ્રમાણે જાણ કરે છે。

સંદેશાઓ સત્તાવાર અમલીકરણ સાથે શબ્દશઃ સુસંગત છે, જેમ કે `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`。

`from_str` અને `from_value` ના પ્રકાર મેળ ન ખાય તેને `Error::Msg` તરીકે વર્ગીકૃત કરવામાં આવે છે, લાઇન નંબર વગર。

## કાર્યક્ષમતા

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) વાસ્તવિક પરીક્ષણ: 200 નેસ્ટેડ ડિક્શનરીઓ, `aarch64`, `--profile bench`, દરેક ઓપરેશનનો સમય અને હીપ એલોકેશનની સંખ્યા.

| ક્રિયા                     | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | એલોકેશન સંખ્યા  |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| સિંટેક્સ ચકાસણી            | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| મૂલ્ય વૃક્ષ તરીકે વિશ્લેષણ | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| ડિસીરિયાલાઇઝેશન（મલિકતા）  | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| ડિસીરિયાલાઇઝેશન（ઉધાર）    | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| સિરિયાલાઇઝેશન              | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## મર્યાદાઓ

- બાઇટ એરે સપોર્ટ નથી, NestedText માં બાઇનરી પ્રકાર નથી
- ડિક્શનરી કી સ્ટ્રિંગ તરીકે સિરિયલાઇઝ થવી જોઈએ, લિસ્ટ અથવા ડિક્શનરીને કી તરીકે વાપરવાથી ભૂલ આવશે

સુસંગતતા પરીક્ષણ સત્તાવાર પરીક્ષણ સેટના 148 કેસને આવરી લે છે, માન્ય દસ્તાવેજ પાછો લખ્યા પછી ફરી પાર્સ કરવાથી મૂલ્ય વૃક્ષ અપરિવર્તિત રહે છે。

ભૂલ સંદેશાઓ અને લાઇન નંબરોની શબ્દશઃ સરખામણી `nt_syntax` પરીક્ષણોમાં જુઓ。
