# serde_nt

[NestedText](https://nestedtext.org) ji bo pelên mîhengê û nivîsa ku bi destan tê guhertin e.

Dema ku bi ekosîstema [serde](https://serde.rs) re tê girêdan, çêkirina dara navber û paşê veguhertin dê lêçûnên veqetandina heap û kopîkirinê zêde bike.

`serde_nt` li ser bingeha [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) deserialîzasyon û serialîzasyona herikbar pêşkêş dike.

Deserialîzasyon piştgirî dide deynkirina bêkopî ya `&str` û `Cow<str>`, nirxên pelçiqandî li gorî rêzê wek hejmar, boolean, karakter û enum têne nexşandin.

## Bikarhnan

Ji bo koda nîşander binêre [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Fermana xebitandinê:`cargo run -p serde_nt --example conf`

```rust
//! NestedText wek strukturê deserialîze bike, paşê dîsa wek nivîsê serialîze bike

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

## Navber

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Bi yek derbasê strêam, nivîsa NestedText wek `T` deserialîze dike, dara navber çênake, dikare rasterast `&str` an `Cow<'_, str>` deyn bike.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Ji dara nirxê `nt_syntax::Value` ya ku hatî parse kirin, wek `T` deserialîze dike.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Bi yek derbasê strêam wek nivîsa NestedText serialîze dike, dara navber a `Value` veqetîne, dawiya derketinê xêzek nû heye.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

`T` wek `nt_syntax::Value<'static>` ya xwedî mafê xwe serialîze dike.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Dara nirxê `nt_syntax::Value` dîsa wek nivîsê dinivîse, qaîdeyên formatê bi `to_string` re yek in.

### Error û Result

`Error` `Syntax(nt_syntax::SyntaxError)` û `Msg(String)` dihewîne, `Error::msg` ji bo çêkirina xeletiyên semantîk pêşkêş dike.

`Result<T>` aliasa `Result<T, Error>` e.

## Nûkirina Cureyî

- Rêz wek xwe tê nexşandin; hejmar, boolean (`true`/`yes` û `false`/`no`, bêyî cudakirina mezin û piçûk), `char` û cureyên `FromStr` li gorî rêzê têne parse kirin
- `Option<T>`:nirxa vala `None` e, nirxa ne-vala `Some` e
- Lîste, tuple, nexşe û struktur bi lîste û ferhenga NestedText re têkildar in
- Enum bi rêz an ferhenga yek-kelîf re têkildar e, piştgirî dide varyantên yekîneyê û varyantên bi daneyê
- Piştgirî dide `#[serde(untagged)]` û `#[serde(borrow)]`; deserialîzasyona deynkirinê bêkopî ye

## Qaîdên dî-nivîsandin

- Indentasyon 2 valahî sabît e; rêzên ku xêza nû an valahiya destpêk/dawiyê dihewînin wek bloka pirr-xêz a `>` têne nivîsandin
- Kelîfên ku nikarin di yek xêzê de bêne nivîsandin (ên ku `: `, valahiya destpêk/dawiyê, xêza nû dihewînin, an bi nîşana rêzimanî dest pê dikin) wek kelîfa pirr-xêz a `: ` têne guhertin
- Lîsteya vala wek `[]` tê nivîsandin, ferhenga vala wek `{}`, rêza vala wek `key:` tê nivîsandin
- `\r\n` û `\r` ya tazî bi yekcarî wek `\n` têne nivîsandin

## Hêşîn

NestedText sînorên şêwazê tune, xeletiyên rêzimanî li gorî xêzê têne ragihandin.

Nivîs bi pêkanîna fermî re peyva bi peyva yek e, wek `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Nerazîbûna cureyê `from_str` û `from_value` wek `Error::Msg` tê hesibandin, bêjimara xêzê nagire.

## Karîgerî

Pîvandina rastîn a [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 ferhengên veqetandî, `aarch64`, `--profile bench`, dema her operasyonê û hejmara veqetandinên heapê.

| Tevger                        | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Hejmara destnîşankirinên bîranê |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Sînavkirina sînavê            | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849                     |
| Parçê danîna daristana nirxan | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849                   |
| Dezseriyelîzasyona (xwedî)    | 130 µs                   | 379 µs                                       | 2,438 vs 17,682                 |
| Dezseriyelîzasyona (bavîr)    | 101 µs                   | 379 µs                                       | 638 vs 17,682                   |
| Seriyelezasyon                | 40 µs                    | 289 µs                                       | 2 vs 10,415                     |

## Sînor

- Arraya baytan nayê piştgirîkirin, NestedText cureyê binary tune
- Kelîfên ferhenga divê wek rêz bêne serialîzekirin, bikaranîna lîste an ferhengê wek kelîf dê xeletiyê bide

Testa lihevhatinê 148 rewşên testa fermî dihewîne, belgeyên derbasdar piştî nivîsandina paşve û parsekirina dîsa dara nirxê neguhertî diparêzin.

Berhevdana peyva bi peyva ya nivîsa xeletiyê û hejmara xêzê li testa `nt_syntax` tê dîtin.
