# serde_nt

[NestedText](https://nestedtext.org) is bestemmend vir konfigurasiebestande en teks wat handmatig geredigeer word.

By die koppel aan die [serde](https://serde.rs) -ekosisteem, veroorsaak die eerbou van 'n tussenboom en die daaropvolgende omsetting ekstra stapelallokasie- en kopie-oormate.

`serde_nt` bied stroomgebaseerde deserialisering en serialisering op grond van [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

Ontserialisering ondersteun nul-kopie lening van `&str` en `Cow<str>`, met blaaivalues wat as strings na getalle, booleens, karakters en enums gekaart word.

## Gebruik

Sien die voorbeeldkode in [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Draaibefehl: `cargo run -p serde_nt --example conf`

```rust
//! Ontserialiseer NestedText na 'n struktuur en serialiseer dit dan terug na teks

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

## Koppelvlakke

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Eenpas stroomontserialisering van NestedText-teks na `T`, sonder om 'n tussenboom te bou; `&str` of `Cow<'_, str>` kan direk geleen word.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Ontserialiseer van 'n reeds ontleede `nt_syntax::Value` -waardeboom na `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Eenpas stroomserialisering na NestedText-teks, sonder om 'n tussen-`Value`-boom toe te ken; die uitgang eindig met 'n nuutreg.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serialiseer `T` na 'n `nt_syntax::Value<'static>` met volle eienaarskap.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Skryf 'n `nt_syntax::Value` -waardeboom terug na teks; opmaakreëls stem ooreen met `to_string`.

### Error en Result

`Error` bevat `Syntax(nt_syntax::SyntaxError)` en `Msg(String)`, en bied `Error::msg` om semantiese foute te konstrueer.

`Result<T>` is 'n bynaam vir `Result<T, Error>`.

## Tipe-kartering

- Strings word ongewysig gekoppel; getalle, booleens (`true`/`yes` en `false`/`no`, nie-gevoelig vir hoofletter), `char` en `FromStr`-tipes word as strings ontleed
- `Option<T>`: leë waardes kom ooreen met `None`, nie-leë waardes kom ooreen met `Some`
- Lyste, tuples, kaarte en strukture kom ooreen met NestedText-lyste en dictionaries
- Enums kom ooreen met strings of eenkoppige dictionaries, met ondersteuning vir eenheidsvariantes en datavariante
- Ondersteun `#[serde(untagged)]` en `#[serde(borrow)]`; geleende ontserialisering is nul-kopie

## Terugsryf-reëls

- Insinking is vas by 2 spasies; strings met nuutregte of voor- en agtergeplaasde spasie word as `>` meerregelsblokke geskryf
- Sleutels wat nie in een lyn geskryf kan word nie (bevat `: `, voor- of agtergeplaasde spasie, nuutregte, of begin met 'n sintaksbegintoeken) word as `: ` meerregelsleutels herskryf
- Leë lyste word `[]` geskryf, leë dictionaries word `{}` geskryf, en leë strings word `key:` geskryf
- `\r\n` en kaal `\r` word eenvormig as `\n` geskryf

## Foute

NestedText het geen skemasbeperkinge nie; sintaksfoute word per lyn gemeld.

Foutboodskappe stem woord-voor-woord ooreen met die amptelike implementasie, bv. `invalid indentation.`, `duplicate key: name.`, `expected ':', found '}'.`

Tiepe-ontkoppeling in `from_str` en `from_value` word aan `Error::Msg` toegeskryf, sonder lynnommers.

## Werkverrigting

Werklike toetsing met [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 geneste woordeboeke, `aarch64`, `--profile bench`, tyd per operasie en aantal hooptoewysings.

| Operasie                          | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Toewysingsaantal |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Sintaksvalidasie                  | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849      |
| Ontleed na waardetoo              | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849    |
| Gede-serialisering（eienaarskap） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682  |
| Gede-serialisering（geleen）      | 101 µs                   | 379 µs                                       | 638 vs 17,682    |
| Serialisering                     | 40 µs                    | 289 µs                                       | 2 vs 10,415      |

## Beperkings

- Byte-arrays word nie ondersteun nie; NestedText het geen binêre tipe nie
- Dictionary-sleutels moet as strings gerialiseer word; lyste of dictionaries as sleutels veroorsaak 'n fout

Konsistensietoetse dek 148 gevalle in die amptelike toetsset; geldige dokumente bly in die waardeboom ongewysig nadat hulle teruggeskryf en herontleed is.

Word-voor-woord vergelyking van foutboodskappe en lynnommers verskyn in die `nt_syntax` -toetse.
