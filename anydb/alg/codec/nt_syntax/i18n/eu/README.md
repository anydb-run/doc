# nt_syntax

[NestedText](https://nestedtext.org) analisatzean, lehenizko zatiketa, indentsazio-egiaztapena eta balioen zuhaitza eraikitzea hainbat eskanetan banatzeak memoria-kuadrantean esleipen eta kopiatze ugari eragiten ditu.

`nt_syntax`-ek eskaneatze bakarrean egiten ditu sintaxiaren baliozkotzea, zero-kopiako balio-zuhaitzaren analisia, lerro-mailako eskaneatze fluxua eta nazioartekotze azpimultzoaren erauzketa.

Lerro bakarreko gakoek eta balioek zuzenean sarrera-zatiak mailegatzen dituzte.

Goiko mailako [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) eta [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) guztiak sintaxi-geruza honetan oinarritzen dira.

## Erabilera

Adibide-kodea [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) fitxategian ikusi daiteke.

Exekutatzeko komandoa: `cargo run -p nt_syntax --example parse`

```rust
//! Baliozkotu eta analizatu NestedText, lerro-zenbakia duen i18n azpimultzo-zuhaitza ateratzeko

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("dokumentu ez-hutsa");
  assert!(matches!(value, Value::Dict(_)));
  let dict = value.as_dict().unwrap();
  assert_eq!(dict[0].1.as_str(), Some("example.com"));
  assert_eq!(dict[2].1.as_list().unwrap().len(), 2);

  let entry_li = parse_tree(src)?;
  assert_eq!(entry_li[0].key, "host");
  assert_eq!(entry_li[2].key, "tag_li");
  Ok(())
}
```

## Interfazea

### check

`pub fn check(src: &str) -> Result<()>`

Pasada bakarrean baliozkotzen du sintaxia, eta gainera lerro barneko CR soilak ukatzen ditu, lerroen berridazketan deslerrokatzea saihesteko.

Sintaxi-erroreek azpimultzo-mugen erroreen aurretik egiten dute; sarrera ez denean arauzkoa, ez da okerki CR soilaren murrizketa gisa salatuko.

### validate

`pub fn validate(src: &str) -> Result<()>`

Dokumentuaren sintaxia soilik baliozkotzen du; ez du edukiontzirik eraikitzen, ezta lerro anitzeko kateak elkartzen ere.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Dokumentua `Value` gisa analizatzen du; dokumentu hutsak edo iruzkinak eta lerro hutsak soilik dituen sarrerek `None` itzultzen dute.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Nazioartekotze azpimultzo-zuhaitza analizatzen du, 1etik hasitako lerro-zenbakia duten `Entry` zerrenda itzuliz.

Erroko hiztegiak, hiztegi habiaratuak, lerro bakarreko edo anitzeko kateak eta katez soilik osatutako zerrendak onartzen ditu.

Azpimultzoaz kanpoko formek (goiko maila hiztegi ez dena, lerro barneko bildumak, lerro anitzeko gakoak, zerrenda habiaratuak, lerro barneko CR soilak) lehenago sintaxiaren baliozkotze osoa exekutatuko dute.

Ondoren `SyntaxError::Unsupported` ematen dute.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Lehenik `check` exekutatzen du, gero itzul daitezkeen balio-zatiak eskaneatzen ditu, eta byte-tartea, indentazioa, lerro-egitura eta testua itzultzen ditu; balio hutsek ez dute elementurik sortzen.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Zero-kopiarekin lerro bakarreko `[...]` edo `{...}` lerro barneko bildumak `Value` gisa analizatzen ditu.

### line_iter eta Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Fluxu gisa `Line` ez-hutsak eta iruzkinak ez direnak sortzen ditu:

- `line_no`: lerro-zenbakia
- `start` / `end` / `after`: uneko lerroaren hasiera- eta amaiera-desplazamendua eta hurrengo lerroaren hasierako byte-desplazamendua
- `depth` / `rest`: indentazioko zuriune-kopurua eta indentazioa kendutako testua

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`, `as_str`, `as_list`, `as_dict` eta `into_owned` metodoak eskaintzen ditu.

### Entry eta Node

`Entry<'a>`-k hiztegi-gakoa `key`, lerro-zenbakia `line_no` eta balio-nodoa `node` gordetzen ditu.

`Node<'a>`-k `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` eta `Dict(Vec<Entry<'a>>)` bereizten ditu.

### Item eta Kind

`Item<'a>`-k `span` byte-tartea, `indent` indentazioko zuriune-kopurua, `kind` lerro-egitura eta `text` testua gordetzen ditu.

`Kind<'a>`-k `Block` (`>` lerro anitzeko blokea), `List` (`-` zerrenda-elementua) eta `Dict(&'a str)` (bi puntua duen hiztegi-etiketa) bereizten ditu.

### render_inline, render_block eta push_indent

Berridazteko primitiboak:

- `render_inline(out, indent, tag, text)`: lerro bakarreko etiketa eta balioa idazten ditu; `text`-ek lerro-jauzia badu edo zerrenda-elementua `key: val` itxurakoa bada, `>` bloke bihurtzen da
- `render_block(out, indent, text)`: lerro anitzeko `>` bloke gisa idazten du, eta `\r\n` eta `\r` `\n`-ra bateratzen ditu
- `push_indent(out, indent)`: aurretiko indentazioko zuriuneak multzoka idazten ditu

### SyntaxError eta Result

`SyntaxError` sintaxi-errore `Line { line_no, msg }` eta azpimultzo-murrizketa `Unsupported { line_no, msg }` artean banatzen da.

`line`, `unsupported`, `is_unsupported` eta `dup_key` metodoak eskaintzen ditu.

`Result<T>` `Result<T, SyntaxError>`-ren aliasa da.

## Semantika

- Egoera-makinak pasada bakarreko zeharkaldian egiten ditu lerroen sailkapena, indentazioaren baliozkotzea, gako bikoiztuen egiaztapena eta zuhaitzaren eraikuntza; `validate` egoera-makin beretik igarotzen da baina ez du edukiontzirik esleitzen
- Lerro bakarreko gakoek eta balioek sarrera-zatiak mailegatzen dituzte; kateak `>` lerro anitzeko blokeak batzean soilik esleitzen dira
- NestedText-en proba-multzo ofizialeko 148 kasu guztiak gainditzen dira; 66 UTF-8 kasu testua eta lerro-zenbakia banan-banan alderatuz egiaztatzen dira, eta beste 2 UTF-8 ez diren kasuak deskodetze-geruzan ukatzen dira
- Habiaratze-sakonera maximoa 256 da; gainditzean errorea itzultzen du, eta ez du dei-threadaren pila gainezkatzen
- Lerro hutsak eta iruzkinak kendu ondoren, indentazio bereko ondoko `>` lerroak balio bakarrean batzen dira; `scan`-en `span`-ek lerro anitzeko bloke osoa estaltzen du
- Gehigarri gisa `- <key>: <value>` zerrenda barneko mapaketa onartzen du (gakoak ASCII letrak, zenbakiak eta `_`/`-`/`.` soilik); `parse_tree` eta `scan`-ek idazkera hori ukatzen dute
