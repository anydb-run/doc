# serde_nt

[NestedText](https://nestedtext.org) do chomhaid chumraíochta agus téacs a chuirtear in eagar de láimh.

Agus tú ag comhtháthú le héiceachóras [serde](https://serde.rs), cuireann tógáil crann idirmheánach ar dtús agus an tiontú ina dhiaidh sin le forchostas leithdháilte carn agus cóipeála.

Soláthraíonn `serde_nt` frithshlabhraíú agus slabhraíú sruthaithe bunaithe ar [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

Tacaíonn an díshraithiú le hiasacht gan chóipeáil de `&str` agus `Cow<str>`; mapáiltear luachanna duille de réir teaghráin go huimhreacha, luachanna Boole, carachtair agus enums.

## Úsáid

Feictear an cód léirithe in [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Rith an t-ordú: `cargo run -p serde_nt --example conf`

```rust
//! Díshraithiú NestedText ina struct, ansin sraithiú ar ais go téacs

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

## Comhéagán

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Díshraithíonn sé téacs NestedText go `T` go sruthaithe in aon phas amháin, gan crann idirmheánach a thógáil; is féidir `&str` nó `Cow<'_, str>` a fháil ar iasacht go díreach.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Díshraith ó chrann luachanna `nt_syntax::Value` atá parsáilte go `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Sraithíonn sé go sruthaithe in aon phas amháin go téacs NestedText, gan crann `Value` idirmheánach a leithdháileadh; tá líne nua ag deireadh an aschuir.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Sraithíonn sé `T` ina `nt_syntax::Value<'static>` faoi úinéireacht.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Scríobhann sé crann luachanna `nt_syntax::Value` ar ais go téacs; tá na rialacha leagan amach mar an gcéanna le `to_string`.

### Earráid agus Toradh

Tá `Syntax(nt_syntax::SyntaxError)` agus `Msg(String)` in `Error`, agus soláthraíonn `Error::msg` bealach chun earráidí séimeantacha a chruthú.

Is ailias é `Result<T>` ar `Result<T, Error>`.

## Mapáil típeanna

- Mapáiltear teaghráin mar atá siad; déantar uimhreacha, luachanna Boole (`true`/`yes` agus `false`/`no`, gan aird ar chás), `char` agus cineálacha `FromStr` a pharsáil de réir teaghráin
- `Option<T>`: freagraíonn luach folamh do `None`, agus luach neamhfholamh do `Some`
- Freagraíonn liostaí, tuplaí, mapaí agus structs do liostaí agus foclóirí NestedText
- Freagraíonn enums do theaghráin nó d'fhoclóirí aon-eochrach; tacaíonn siad le leaganacha aonaid agus le leaganacha a iompraíonn sonraí
- Tacaíonn sé le `#[serde(untagged)]` agus `#[serde(borrow)]`; díshraithiú iasachta gan chóipeáil

## Rialacha scríobha ar ais

- Tá an eangú socraithe ag 2 spás; scríobhtar teaghráin ina bhfuil líne nua nó spás bán ag an tús nó ag an deireadh mar bhloc il-líne `>`
- Athscríobhtar eochracha nach féidir a scríobh ar aon líne (ina bhfuil `: `, spás bán ag an tús nó ag an deireadh, líne nua, nó a thosaíonn le réamhthreoir chomhréire) mar eochair il-líne `: `
- Scríobhtar liosta folamh mar `[]`, foclóir folamh mar `{}`, agus teaghrán folamh mar `key:`
- Scríobhtar `\r\n` agus `\r` lom mar `\n` go haonfhoirmeach

## Earráid

Níl aon srianta scéime ag NestedText; tuairiscítear earráidí comhréire de réir líne.

Tá na teachtaireachtaí focal ar fhocal mar an gcéanna leis an gcur i bhfeidhm oifigiúil, m.sh. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Aicmítear míréití idir cineálacha i `from_str` agus `from_value` mar `Error::Msg`, gan uimhir líne.

## Feidhmiú

Torthaí tástála le [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 dhictear neadaithe, `aarch64`, `--profile bench`, am gach oibríochta agus líon leithní staca.

| Oibríocht                 | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Líon na leithdháiltí |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Bailíochtú comhréire      | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849          |
| Parsáil go crann luacha   | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849        |
| Díshraithiú (sealbhaithe) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682      |
| Díshraithiú (iasachta)    | 101 µs                   | 379 µs                                       | 638 vs 17,682        |
| Sraithiú                  | 40 µs                    | 289 µs                                       | 2 vs 10,415          |

## Srianta

- Ní thacaíonn sé le heagair bhearta; níl aon chineál dénártha ag NestedText
- Caithfidh eochracha foclóra sraithiú go teaghráin; tabharfaidh úsáid liostaí nó foclóirí mar eochracha earráid

Clúdaíonn tástálacha comhsheasmhachta 148 cás i sraith thástálacha oifigiúil; tar éis doiciméid bhailí a scríobh ar ais agus a pharsáil arís, fanann an crann luachanna gan athrú.

Tá comparáid focal ar fhocal ar theachtaireachtaí earráide agus ar uimhreacha líne le feiceáil i dtástálacha `nt_syntax`.
