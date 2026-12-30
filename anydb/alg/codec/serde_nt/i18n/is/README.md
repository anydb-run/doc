# serde_nt

[NestedText](https://nestedtext.org) er ætlað stilliefnum og handskrifuðum texta.

Þegar tengt er við [serde](https://serde.rs) kerfið, veldur fyrst uppbygging miðlægja gildaviðurskeytis og síðan umbreyting auknum hvölsbúnað og afritun.

`serde_nt` byggist á [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) og býður upp á streymis­endurraðun og streymis­raðun.

Frumgögnun styður zero-copy lán af `&str` og `Cow<str>`, jaðargildi eru kortuð sem strengir í tölur, boole-gildi, stafir og teljarar.

## Notkun

Sýnikódi er að finna í [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Keyrsluskipur: `cargo run -p serde_nt --example conf`

```rust
//! Frumgagnar NestedText í skilgreiningu, svo gögnar aftur í texta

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

## Viðmót

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Éin spjaldstraumatleg frumgögnun NestedText texta í `T` án miðlægja gildaviðurskeytis, getur lánast beint `&str` eða `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Frumgögnun úr greindu `nt_syntax::Value` gildaviðurskeyti í `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Éin spjaldstraumatleg gögnun í NestedText texta, án miðlægja `Value` viðurskeytis, úttak endar með nýju línu.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Gögnun `T` í eiginleitt `nt_syntax::Value<'static>`.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Skrefar `nt_syntax::Value` gildaviðurskeyti aftur í texta, skipulagsreglur eins og í `to_string`.

### Error og Result

`Error` inniheldur `Syntax(nt_syntax::SyntaxError)` og `Msg(String)` og veitir `Error::msg` til að mynda gagnvísar villur.

`Result<T>` er stýrirnafn fyrir `Result<T, Error>`.

## Tegundavörpun

- Strengir kortaðir eins og eru; tölur, boole-gildi (`true`/`yes` og `false`/`no`, án hástafabundins), `char` og `FromStr` gervistegar greindir sem strengir
- `Option<T>`: tómt gildi samsvarar `None`, ekkert tomt samsvarar `Some`
- Listar, tuplar, vísir og skilgreiningar kortast sem NestedText listar og vísir
- Teljarar kortast sem strengir eða einlykilavísir, styður einlið og gagnalykil
- Styður `#[serde(untagged)]` og `#[serde(borrow)]`; lánfrumgögnun er zero-copy

## Reglur um skrif til baka

- Innstri fastur á 2 bil; strengir með nýjum línum eða for-/efturbílum skrifuðir sem `>` mörglínublokk
- Lyklar sem ekki má skrifa í eina línu (innihalda `: `, for-/efturbíl, nýja línu, eða byrja á málgerðartákni) endurskrifaðir sem `: ` mörglína lykill
- Tomlisti skrifuð `[]`, tomvísir `{}`, tom strengir `key:`
- `\r\n` og hreint `\r` samtals skrifuð sem `\n`

## Villur

NestedText hefur enga mynstarskríðningu, málgerðarvillur tilkynntar línu fyrir línu.

Orðatök samsvara forrituninni orðaskiljanleg, t.d. `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Tegundarsamræmisvillur í `from_str` og `from_value` eru flokkaðar sem `Error::Msg`, án línumúmera.

## Afköst

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) — raunmælingar: 200 flækja­orðabækur, `aarch64`, `--profile bench`, tími fyrir hverja aðgerð og fjöldi hólfs­úthlutanir.

| Aðgerð                  | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Fjöldi minniseyðsla |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Málfræðileg frumvirkjun | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849         |
| Túlka í gildatré        | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849       |
| Afraðtala (eigin)       | 130 µs                   | 379 µs                                       | 2,438 vs 17,682     |
| Afraðtala (lán)         | 101 µs                   | 379 µs                                       | 638 vs 17,682       |
| Raðtala                 | 40 µs                    | 289 µs                                       | 2 vs 10,415         |

## Takmarkanir

- Byte arrayar ekki studdir, NestedText hefur enga tvíundgervistega
- Vísilyklar verða að gögnast sem strengir, listar eða vísir sem lyklar valda villu

Samræmismunur hringur 148 dæmi í formlegri munast, löglegrar skjalaskref og endurgreining heldur gildaviðurskeyti óskipt

Orðaskiljanleg samanburður villuskjala og línunúmera sjá í `nt_syntax` munast.
