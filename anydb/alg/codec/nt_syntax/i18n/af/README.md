# nt_syntax

Wanneer [NestedText](https://nestedtext.org) ontleed word, veroorsaak dit veelvuldige hooptoewysings en kopieë om leksikale segmentering, indentasievalidasie en waardeboomkonstruksie in meerdere skanderings te verdeel.

`nt_syntax` voltooi sintaksisvalidasie, nul-kopie waardeboomontleding, lynvlak stromende skandering en onttrekking van die internasionaliseringsubset in een enkele skandering.

Enkelry-sleutels en -waardes leen albei direk uit die invoer-slice.

Die boonste lae [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) en [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) is almal op hierdie sintaksislae gebaseer.

## Gebruik

Sien [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) vir voorbeeldkode.

Voer die opdrag uit: `cargo run -p nt_syntax --example parse`

```rust
//! Valideer en ontleed NestedText, en onttrek 'n i18n-subsetboom met reëlnommers

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("nie-leë dokument");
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

## Koppelvlak

### check

`pub fn check(src: &str) -> Result<()>`

Valideer die sintaksis in een enkele deurgang, en verwerp bowendien kaal CR in 'n lyn om te voorkom dat lyngeoriënteerde terugskrywing verkeerd belyn word.

Sintaksisfoute het voorrang bo subsetbeperkingsfoute; wanneer die invoer nie aan die reëls voldoen nie, sal dit nie verkeerdelik as 'n kaal-CR-beperking gerapporteer word nie.

### validate

`pub fn validate(src: &str) -> Result<()>`

Valideer slegs die dokumentsintaksis; bou nie houers nie en voeg ook nie meerlynstringe saam nie.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Ontleed die dokument na `Value`; 'n leë dokument of invoer wat slegs kommentaar en leë lyne bevat, gee `None` terug.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Ontleed die internasionaliseringsubsetboom en gee 'n lys van `Entry` met 1-gebaseerde reëlnommers terug.

Ondersteun 'n wortelwoordeboek, geneste woordeboeke, enkel- of meerlynstringe en suiwer stringlyste.

Skryfwyse buite die subset (nie-woordeboek op die hoogste vlak, inlynversamelings, meerlynsleutels, geneste lyste, kaal CR in 'n lyn) laat eers die sintaksisvalidasie volledig afloop.

Daarna word `SyntaxError::Unsupported` gerapporteer.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Voer eers `check` uit, skandeer dan vertaalbare waardesegmente en gee die bytespan, indentasie, lynstruktuur en teks terug; leë waardes lewer geen inskrywings op nie.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Ontleed 'n enkelry-inlynversameling `[...]` of `{...}` na `Value` sonder om te kopieer.

### line_iter en Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Lewer stromend `Line`-items wat nie leeg is nie en nie 'n kommentaar is nie:

- `line_no`: reëlnommer
- `start` / `end` / `after`: begin- en eindverskuiwing van die huidige lyn en die beginbyteverskuiwing van die volgende lyn
- `depth` / `rest`: aantal indentasiespasies en die teks met indentasie verwyder

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Bied die metodes `empty_str`, `as_str`, `as_list`, `as_dict` en `into_owned`.

### Entry en Node

`Entry<'a>` teken die woordeboeksleutel `key`, reëlnommer `line_no` en waardeknoop `node` aan.

`Node<'a>` onderskei `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` en `Dict(Vec<Entry<'a>>)`.

### Item en Kind

`Item<'a>` stoor die bytespan `span`, die aantal indentasiespasies `indent`, die lynstruktuur `kind` en die teks `text`.

`Kind<'a>` onderskei `Block` (`>` meerlynblok), `List` (`-` lysitem) en `Dict(&'a str)` (woordeboeketiket met dubbelpunt).

### render_inline, render_block en push_indent

Terugskryfprimitiewe:

- `render_inline(out, indent, tag, text)`: skryf 'n enkelry-etiket en -waarde uit; wanneer `text` 'n nuwe reël bevat of 'n lysitem soos `key: val` daar uitsien, word dit na 'n `>`-blok omgeskakel
- `render_block(out, indent, text)`: skryf as 'n meerlyn-`>`-blok uit en normaliseer `\r\n` en `\r` na `\n`
- `push_indent(out, indent)`: skryf voorafgaande indentasiespasies in grootmaat

### SyntaxError en Result

`SyntaxError` word verdeel in sintaksisfout `Line { line_no, msg }` en subsetbeperking `Unsupported { line_no, msg }`.

Bied die metodes `line`, `unsupported`, `is_unsupported` en `dup_key`.

`Result<T>` is 'n alias vir `Result<T, SyntaxError>`.

## Semantiek

- Die toestandmasjien voltooi lynklassifikasie, indentasievalidasie, duplikaatsleutelkontrole en boombou in een enkele deurgang; `validate` gebruik dieselfde toestandmasjien maar ken nie houers toe nie
- Enkelry-sleutels en enkelry-waardes leen uit die invoer-slice; stringe word slegs toegeken wanneer meerlyn-`>`-blokke saamgevoeg word
- Al 148 toetsgevalle in die amptelike NestedText-toetsstel slaag; 66 UTF-8-gevalle word item vir item op teks en reëlnommer vergelyk, en nog 2 nie-UTF-8-gevalle word by die deklaag verwerp
- Die maksimum genestelde diepte is 256; wanneer dit oorskry word, word 'n fout teruggegee en die draadstapel van die oproeper sal nie oorstroom nie
- Nadat leë lyne en kommentaar verwyder is, word aangrensende `>`-lyne met dieselfde indentasie tot een waarde saamgevoeg; die `span` van `scan` dek die hele meerlynblok
- Uitbreiding ondersteun inlyn-lysassosiasies van die vorm `- <key>: <value>` (sleutels beperk tot ASCII-letters, syfers en `_`/`-`/`.`); `parse_tree` en `scan` verwerp hierdie skryfwyse
