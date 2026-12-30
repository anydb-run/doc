# serde_nt

[NestedText](https://nestedtext.org) airson faidhlichean rèiteachaidh agus teacsa air a dheasachadh le làimh.

Nuair a nithear eadar-ghluasad le [serde](https://serde.rs), bidh togail craoibhe eadar-mheadhanaich an toiseach agus an uair sin a thionndadh a’ meudachadh cosgais riarachadh cruaiche agus lethbhreacadh.

Tha `serde_nt` stèidhichte air [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) a' toirt seachad dì-shreathachadh is sreathachadh sruthach.

Bidh dì-shreathachadh a’ toirt taic do bheir air iasad gun lethbhreac de `&str` agus `Cow<str>`; thèid luachan duille a mhapadh bho shreangan gu àireamhan, booleans, caractaran agus enum.

## Cleachdadh

Faic [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs) airson a' chòd demo.

Àithne ruith: `cargo run -p serde_nt --example conf`

```rust
//! Dì-shreathaich NestedText gu struct, an uair sin sreathaich air ais gu teacsa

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

## Eadar-aghaidh

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Dì-shreathaichidh e teacsa NestedText gu `T` ann an aon chuairt sruthach, gun chraobh eadar-mheadhanach a thogail, agus faodaidh e `&str` no `Cow<'_, str>` a thoirt air iasad gu dìreach.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Dì-shreathaichidh e gu `T` bho chraoibh luach `nt_syntax::Value` a chaidh a pharsadh mu thràth.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Sreathaichidh e gu teacsa NestedText ann an aon chuairt sruthach, gun chraobh `Value` eadar-mheadhanach a riarachadh, le loidhne-bhriseadh aig deireadh an toraidh.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Sreathaichidh e `T` gu `nt_syntax::Value<'static>` le seilbh iomlan.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Sgrìobhaidh e craobh luach `nt_syntax::Value` air ais gu teacsa, leis na h-aon riaghailtean crutha is `to_string`.

### Error agus Result

Tha `Error` a’ gabhail a-steach `Syntax(nt_syntax::SyntaxError)` agus `Msg(String)`, agus tha `Error::msg` ann airson mearachd semantach a chruthachadh.

Tha `Result<T>` na alias de `Result<T, Error>`.

## Mapadh sheòrsa

- Thèid sreangan a mhapadh mar a tha iad; thèid àireamhan, booleans (`true`/`yes` agus `false`/`no`, gun aire do litrichean mòra is beaga), `char` agus seòrsachan `FromStr` am parsadh bho shreang.
- `Option<T>`: tha luach falamh a’ freagairt do `None`, agus luach neo-fhalamh do `Some`.
- Tha liostaichean, tuillean, mapaichean agus structs a’ freagairt do liostaichean is faclairean NestedText.
- Tha enums a’ freagairt do shreang no do fhaclair aon-uchair, le taic do chaochlaidhean aonadach agus caochlaidhean le dàta.
- A’ toirt taic do `#[serde(untagged)]` agus `#[serde(borrow)]`; tha dì-shreathachadh le iasad gun lethbhreac.

## Riaghailtean sgrìobhaidh air ais

- Tha an t-inneadh stèidhichte air 2 bheàrn; thèid sreangan anns a bheil loidhne-bhriseadh no beàrnan aig na cinn a sgrìobhadh mar bhloca ioma-loidhne `>`.
- Thèid iuchraichean nach gabh a sgrìobhadh air aon loidhne (le `: `, beàrnan aig gach ceann, loidhne-bhriseadh, no a’ tòiseachadh le comharra stiùiridh syntax) ath-sgrìobhadh mar iuchraichean ioma-loidhne `: `.
- Sgrìobhar liosta fhalamh mar `[]`, faclair falamh mar `{}`, agus sreang fhalamh mar `key:`.
- Thèid `\r\n` agus `\r` lom a sgrìobhadh gu cunbhalach mar `\n`.

## Mearachdan

Chan eil cuingealachadh sgeama aig NestedText; thèid mearachdan syntax aithris a rèir loidhne.

Tha na teachdairean co-ionann gu litir ri litir ris a’ bhuileachadh oifigeil, mar `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Thèid mì-fhreagairt sheòrsa eadar `from_str` agus `from_value` a chur fo `Error::Msg`, gun àireamh loidhne.

## Coileanadh

Deuchainn fìor le [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 de dh'faclairean nestailte, `aarch64`, `--profile bench`, ùine gach obrachaidh agus àireamh de ghintean heap.

| Obra                          | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Àireamh sgeulachan |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Dearbhadh sintaks             | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849        |
| Pàrsadh gu crann luach        | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849      |
| Dhe-serialachadh（a' cumail） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682    |
| Dhe-serialachadh（a' fàgail） | 101 µs                   | 379 µs                                       | 638 vs 17,682      |
| Serialachadh                  | 40 µs                    | 289 µs                                       | 2 vs 10,415        |

## Cuibhreachaidhean

- Chan eil taic ann do eagar byte; chan eil seòrsa bìnearach aig NestedText.
- Feumaidh iuchraichean faclair a bhith air an sreathachadh mar shreangan; ma thèid liosta no faclair a chleachdadh mar iuchair, bheir e mearachd.

Tha deuchainnean co-chòrdail a’ còmhdach 148 cùis de dheuchainn oifigeil; an dèidh sgrìobhadh air ais agus ath-pharsadh, bidh craobh luach sgrìobhainnean dligheach a’ fuireach mar a bha i.

Chì thu coimeas litir-ri-litir de theachdairean mearachd agus àireamhan loidhne ann an deuchainnean `nt_syntax`.
