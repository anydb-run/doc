# nt_syntax

Kiam oni analizas [NestedText](https://nestedtext.org), disigo de leksika segmentado, deŝova validigo kaj valarba konstruado en plurpaŝajn skanadojn kaŭzas plurajn amasmemorajn asignojn kaj kopiojn.

`nt_syntax` en unuopa skanado plenumas sintaksan validigon, senkopian valarban analizon, lininivelan fluigan skanadon kaj internaciigan subaran eltiron.

Unuliniaj ŝlosiloj kaj valoroj rekte pruntas la enigan slicon.

La supraj [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) kaj [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) ĉiuj baziĝas sur ĉi tiu sintaksa tavolo.

## Uzo

La demonstra kodo troviĝas en [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Rulkomando: `cargo run -p nt_syntax --example parse`

```rust
//! Validigi kaj analizi NestedText, eltiri i18n-subaron kun lininombroj

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("ne-malplena dokumento");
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

## Interfaco

### check

`pub fn check(src: &str) -> Result<()>`

Validigas la sintakson en unuopa travo kaj krome malakceptas nudan CR ene de linio, por malhelpi mislokigon ĉe linia reskribo.

Sintaksaj eraroj havas prioritaton antaŭ subaraj limigaj eraroj; kiam la enigo nekonformas, ĝi ne estos false raportita kiel nuda-CR-limigo.

### validate

`pub fn validate(src: &str) -> Result<()>`

Nur validigas la dokumentan sintakson, ne konstruas ujojn, kaj ne kunmetas plurliniajn ĉenaĵojn.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Analizas la dokumenton al `Value`; malplena dokumento aŭ enigo enhavanta nur komentojn kaj malplenajn liniojn redonas `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Analizas la internaciigan subaran arbon, redonante liston de `Entry` kun 1-bazaj lininombroj.

Subtenas radikan vortaron, nestitajn vortarojn, unu- aŭ plurliniajn ĉenaĵojn, kaj listojn de puraj ĉenaĵoj.

Skribmanieroj ekster la subaro (supronivela ne-vortaro, enliniaj kolektoj, plurliniaj ŝlosiloj, lista nestado, nuda CR ene de linio) unue trapasas la plenan sintaksan validigon.

Poste ili raportas `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Unue plenumas `check`, poste skanas tradukeblajn valorsegmentojn, redonante bajtan intervalon, deŝovon, linian strukturon kaj tekston; malplenaj valoroj ne produktas erojn.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Senkopie analizas unulinian enlinian kolekton `[...]` aŭ `{...}` al `Value`.

### line_iter kaj Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Fluige produktas ne malplenajn kaj ne komentajn `Line`:

- `line_no`: lininombro
- `start` / `end` / `after`: komenca kaj fina deŝovoj de la nuna linio, kaj komenca bajta deŝovo de la sekva linio
- `depth` / `rest`: nombro de deŝovaj spacoj kaj la teksto sen deŝovo

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Provizas la metodojn `empty_str`, `as_str`, `as_list`, `as_dict` kaj `into_owned`.

### Entry kaj Node

`Entry<'a>` registras la vortaran ŝlosilon `key`, la lininombron `line_no` kaj la valoran nodon `node`.

`Node<'a>` distingas `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` kaj `Dict(Vec<Entry<'a>>)`.

### Item kaj Kind

`Item<'a>` konservas la bajtan intervalon `span`, la nombron de deŝovaj spacoj `indent`, la linian strukturon `kind` kaj la tekston `text`.

`Kind<'a>` distingas `Block` (`>` plurlinia bloko), `List` (`-` listelemento) kaj `Dict(&'a str)` (vortara etikedo kun dupunkto).

### render_inline, render_block kaj push_indent

Reskribaj primitivoj:

- `render_inline(out, indent, tag, text)`: skribas unulinian etikedon kaj valoron; kiam `text` enhavas linifinon, aŭ kiam listelemento havas la formon `key: val`, ĝi konvertiĝas al `>` bloko
- `render_block(out, indent, text)`: skribas kiel plurlinia `>` bloko, normigante `\r\n` kaj `\r` al `\n`
- `push_indent(out, indent)`: amase skribas antaŭajn deŝovajn spacojn

### SyntaxError kaj Result

`SyntaxError` dividiĝas en sintaksan eraron `Line { line_no, msg }` kaj subaran limigon `Unsupported { line_no, msg }`.

Provizas la metodojn `line`, `unsupported`, `is_unsupported` kaj `dup_key`.

`Result<T>` estas alinomo de `Result<T, SyntaxError>`.

## Semantiko

- La stata maŝino plenumas liniklasifikadon, deŝovan validigon, duobla-ŝlosilan kontrolon kaj arban konstruadon en unuopa trairo; `validate` uzas la saman statan maŝinon sed ne asignas ujojn
- Unuliniaj ŝlosiloj kaj unuliniaj valoroj pruntas la enigan slicon; ĉenaĵoj estas asignitaj nur ĉe kunfando de plurliniaj `>` blokoj
- Ĉiuj 148 testkazoj de la oficiala NestedText-testaro pasas; 66 UTF-8-kazoj estas ero-post-ero komparitaj laŭ teksto kaj lininombroj, dum la aliaj 2 ne-UTF-8-kazoj estas malakceptitaj ĉe la malkoda tavolo
- La supra limo de nestoprofundo estas 256; superinte ĝin oni redonas eraron, sen superfluigi la stakon de la vokanta fadeno
- Post forigo de malplenaj linioj kaj komentoj, apudaj `>` linioj kun sama deŝovo unuiĝas en unu valoron; la `span` de `scan` kovras la tutan plurlinian blokon
- Etende subtenas `- <key>: <value>` enlinian listan mapadon (ŝlosiloj limigitaj al ASCII-literoj, ciferoj kaj `_`/`-`/`.`); `parse_tree` kaj `scan` malakceptas tiun skribmanieron
