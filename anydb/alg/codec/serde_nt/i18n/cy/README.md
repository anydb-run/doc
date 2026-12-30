# serde_nt

[NestedText](https://nestedtext.org) ar gyfer ffeiliau ffurfweddu a thestun a olygir â llaw.

Wrth ryngwynebu â'r ecosystem [serde](https://serde.rs), mae adeiladu coeden ganolradd yn gyntaf ac yna trawsnewid yn cynyddu dyrannu ar y pentwr a chostau copïo.

`serde_nt` yn seiliedig ar [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) i ddarparu anffurfiad a ffurfiad llifol.

Mae dadgyfresoli'n cefnogi benthyca dim copi o `&str` a `Cow<str>`; mae gwerthoedd deilen yn cael eu mapio o linyn i rifau, Boole, nodau ac enumau.

## Defnyddio

Gweler y cod enghraifft yn [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Gorchymyn rhedeg: `cargo run -p serde_nt --example conf`

```rust
//! Dadgyfresoli NestedText i strwythur, yna ei gyfresoli'n ôl i destun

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

## Rhyngwyneb

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Dadgyfresola destun NestedText i `T` mewn un pas ffrydiol, heb adeiladu coeden ganolradd, a gall fenthyca `&str` neu `Cow<'_, str>` yn uniongyrchol.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Dadgyfresola o goeden werthoedd `nt_syntax::Value` sydd eisoes wedi'i pharsio i `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Cyfresola'n ffrydiol mewn un pas i destun NestedText, heb ddynamu coeden `Value` ganolradd; mae nod llinell newydd ar ddiwedd yr allbwn.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Cyfresola `T` i `nt_syntax::Value<'static>` gyda pherchnogaeth.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Ysgrifenna goeden werthoedd `nt_syntax::Value` yn ôl i destun, gyda rheolau fformatio sy'n cyd-fynd â `to_string`.

### Error a Result

Mae `Error` yn cynnwys `Syntax(nt_syntax::SyntaxError)` a `Msg(String)`, ac yn darparu `Error::msg` i adeiladu gwall semantig.

Mae `Result<T>` yn alias i `Result<T, Error>`.

## Mapio mathau

- Mapir llinynnau fel y maent; mae rhifau, Boole (`true`/`yes` a `false`/`no`, heb wahaniaethu rhwng priflythrennau a llythrennau bach), `char`, a mathau `FromStr` yn cael eu parsio fel llinynnau.
- `Option<T>`: mae gwerth gwag yn cyfateb i `None`, a gwerth nad yw'n wag yn cyfateb i `Some`
- Mae rhestrau, tiplau, mapiau a strwythurau yn cyfateb i restrau a geiriaduron NestedText.
- Mae enumau yn cyfateb i linynnau neu eiriaduron un allwedd, ac yn cefnogi amrywiadau uned ac amrywiadau â data.
- Cefnogir `#[serde(untagged)]` a `#[serde(borrow)]`; mae dadgyfresoli benthyg yn ddi-gopi.

## Rheolau ysgrifennu'n ôl

- Mae mewnoliad yn sefydlog ar 2 ofod; mae llinynnau sy'n cynnwys nod llinell newydd neu fod â bylchau ar y dechrau neu'r diwedd yn cael eu hysgrifennu fel blociau aml-linell `>`.
- Mae allweddi na ellir eu hysgrifennu ar un llinell (sy'n cynnwys `: `, bylchau ar y dechrau neu'r diwedd, nod llinell newydd, neu sy'n dechrau ag arwydd arweiniol cystrawen) yn cael eu hailysgrifennu fel allweddi aml-linell `: `.
- Mae rhestr wag yn cael ei hysgrifennu fel `[]`, geiriadur gwag fel `{}`, a llinyn gwag fel `key:`
- Mae `\r\n` a `\r` noeth yn cael eu hysgrifennu'n unffurf fel `\n`

## Gwallau

Nid oes gan NestedText gyfyngiadau sgema; adroddir gwallau cystrawen fesul llinell.

Mae'r negeseuon yn union yr un fath ag yn y gweithrediad swyddogol, e.e. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Mae anghysondeb mathau rhwng `from_str` a `from_value` yn cael ei ddosbarthu fel `Error::Msg`, heb rif llinell.

## Perfformiad

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) wedi'i bennu: 200 o ddysgeiriadau nythol, `aarch64`, `--profile bench`, amser fesul gweithrediad a nifer yr dyraniadau heap.

| Gweithred                  | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Cyfrif adrannu  |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Gwirio gwyddor             | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849     |
| Dehongio i deudran gwerth  | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849   |
| Daddehongio (feddiannol)   | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| Daddehongio (bwrdeisiedig) | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| Dehongio                   | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## Cyfyngiadau

- Nid yw'n cefnogi araeau beit; nid oes math deuaidd gan NestedText.
- Rhaid i allweddi geiriadur gael eu cyfresoli fel llinynnau; bydd defnyddio rhestr neu eiriadur fel allwedd yn achosi gwall.

Mae profion cysondeb yn cwmpasu 148 o achosion yn y set brofion swyddogol; ar ôl ysgrifennu dogfen ddilys yn ôl a'i pharsio eto, mae'r goeden werthoedd yn parhau'n ddigyfnewid.

Gweler profion `nt_syntax` am gymharu negeseuon gwall a rhifau llinell yn fanwl.
