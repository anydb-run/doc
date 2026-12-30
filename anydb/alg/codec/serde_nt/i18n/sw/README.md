# serde_nt

[NestedText](https://nestedtext.org) inalenga faili za usanidi na maandishi yanayohaririwa na binadamu.

Wakati wa kuunganisha na mfumo wa [serde](https://serde.rs), kuunda mti wa kati kwanza kisha kubadilisha huongeza gharama za ugawaji wa heap na kunakili.

`serde_nt` inatoa deserialization na serialization za mtiririko kwa kutegemea [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

Deserialization inaunga mkono ukopaji bila kunakili wa `&str` na `Cow<str>`; thamani za majani hupangwa kutoka kwenye kamba kuwa nambari, boolean, herufi na enum.

## Matumizi

Kodi ya mfano iko katika [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Amri ya kuendesha:`cargo run -p serde_nt --example conf`

```rust
//! Deserialize NestedText kuwa muundo, kisha serialize kurudi kuwa maandishi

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

## Kiolesura

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Hufanya deserialization ya maandishi ya NestedText kuwa `T` kwa mtiririko wa kupita mara moja, bila kujenga mti wa kati; inaweza kukopa moja kwa moja `&str` au `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Hufanya deserialization kutoka kwenye mti wa thamani `nt_syntax::Value` uliokwisha kuchanganuliwa kuwa `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Hufanya serialization kwa mtiririko wa kupita mara moja kuwa maandishi ya NestedText, bila kugawa mti wa kati wa `Value`; matokeo huwa na mstari mpya mwishoni.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Hufanya serialization ya `T` kuwa `nt_syntax::Value<'static>` inayomiliki.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Huandika mti wa thamani `nt_syntax::Value` kurudi kuwa maandishi; kanuni za mpangilio ni sawa na za `to_string`.

### Error na Result

`Error` ina `Syntax(nt_syntax::SyntaxError)` na `Msg(String)`; hutoa `Error::msg` kwa kuunda hitilafu ya kisemantiki.

`Result<T>` ni jina lingine la `Result<T, Error>`.

## Uchoraji wa aina

- Kamba hupangwa kama ilivyo; nambari, boolean (`true`/`yes` na `false`/`no`, bila kujali herufi kubwa au ndogo), `char` na aina za `FromStr` huchanganuliwa kutoka kwenye kamba
- `Option<T>`:thamani tupu hulingana na `None`, thamani isiyo tupu hulingana na `Some`
- Orodha, tuple, ramani na muundo hulingana na orodha na kamusi za NestedText
- Enum hulingana na kamba au kamusi ya ufunguo mmoja; inaunga mkono toleo la kitengo na toleo lenye data
- Inaunga mkono `#[serde(untagged)]` na `#[serde(borrow)]`; deserialization ya kukopa ni bila kunakili

## Sheria za kuandika nyuma

- Ujongezaji wa nafasi ni nafasi 2 zisizobadilika; kamba zilizo na mstari mpya au nafasi mwanzoni/mwishoni huandikwa kama bloku ya mistari mingi ya `>`
- Funguo zisizoweza kuandikwa kwa mstari mmoja (zilizo na `: `, nafasi mwanzoni/mwishoni, mstari mpya, au kuanza na alama elekezi ya sintaksia) huandikwa upya kama funguo ya mistari mingi ya `: `
- Orodha tupu huandikwa `[]`, kamusi tupu huandikwa `{}`, kamba tupu huandikwa `key:`
- `\r\n` na `\r` pekee huandikwa kwa umoja kama `\n`

## Makosa

NestedText haina vizuizi vya schema; hitilafu za sintaksia huripotiwa kwa mstari.

Maandishi yanafanana neno kwa neno na utekelezaji rasmi, kama `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Kutolingana kwa aina katika `from_str` na `from_value` huwekwa kama `Error::Msg`, bila nambari ya mstari.

## Utendaji

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) jaribio la uhalisia: dikshinari 200 zilizofungamanishwa, `aarch64`, `--profile bench`, muda wa operesheni kila moja na idadi ya ugawaji wa heap.

| Operesheni                         | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Idadi ya ugawaji wa kumbukumbu |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Uthibitishaji wa sintaksia         | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 dhidi ya 13,849              |
| Kuchanganua kuwa mti wa thamani    | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 dhidi ya 13,849            |
| Kufanya deserialization（umiliki） | 130 µs                   | 379 µs                                       | 2,438 dhidi ya 17,682          |
| Kufanya deserialization（ukopaji） | 101 µs                   | 379 µs                                       | 638 dhidi ya 17,682            |
| Kufanya serialization              | 40 µs                    | 289 µs                                       | 2 dhidi ya 10,415              |

## Vikwazo

- Haiungi mkono safu za baiti; NestedText haina aina ya binary
- Funguo za kamusi lazima zifanyiwe serialization kuwa kamba; kutumia orodha au kamusi kama ufunguo kutasababisha hitilafu

Majaribio ya uthabiti yanashughulikia visa 148 vya seti rasmi ya majaribio; hati halali zikandikwa kurudi na kuchanganuliwa tena hudumisha mti wa thamani bila kubadilika.

Ulinganisho wa neno kwa neno wa maandishi ya hitilafu na nambari za mstari upo kwenye majaribio ya `nt_syntax`.
