# nt_syntax

Kur analizohet [NestedText](https://nestedtext.org), ndarja leksikore, verifikimi i indentimit dhe ndërtimi i pemës së vlerave në disa kalime skanimi sjellin shumë alokime në heap dhe kopjime.

`nt_syntax` në një kalim të vetëm skanimi kryen verifikimin e sintaksës, analizën e pemës së vlerave pa kopjim, skanimin në rrjedhë në nivel rreshti dhe nxjerrjen e nënbashkësisë për ndërkombëtarizim.

Çelësat dhe vlerat njërreshtësh huazohen drejtpërdrejt nga prerja e hyrjes.

Komponentët e shtresës së lartë [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) dhe [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) bazohen të gjitha mbi këtë shtresë sintaksore.

## Përdorimi

Kodi demonstrativ ndodhet te [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Komanda për ekzekutim: `cargo run -p nt_syntax --example parse`

```rust
//! Verifiko dhe analizo NestedText, nxirr pemën e nënbashkësisë i18n me numra rreshtash

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("Dokument jo bosh");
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

## Ndërfaqja

### check

`pub fn check(src: &str) -> Result<()>`

Verifikon sintaksën në një kalim të vetëm dhe refuzon gjithashtu CR të zhveshur brenda rreshtit, për të parandaluar zhvendosjen gjatë shkrimit të rreshtave.

Gabimet sintaksore kanë përparësi ndaj raportimit të kufizimit të nëngrupit; kur hyrja nuk përputhet me rregullat, nuk raportohet gabimisht si kufizim i CR të zhveshur.

### validate

`pub fn validate(src: &str) -> Result<()>`

Verifikon vetëm sintaksën e dokumentit, nuk ndërton kontejnerë dhe nuk bashkon vargje shumërreshtëshe.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Analizon dokumentin në `Value`; dokumenti bosh ose hyrja që përmban vetëm komente dhe rreshta bosh kthen `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Analizon pemën e nëngrupit të internacionalizimit dhe kthen një listë `Entry` me numra rreshtash që nisin nga 1.

Mbështet fjalor rrënjë, fjalorë të ndërfutur, vargje njërreshtëshe ose shumërreshtëshe dhe lista me vetëm vargje.

Formulat jashtë nëngrupit (niveli i sipërm jo fjalor, koleksione brenda rreshtit, çelësa shumërreshtë, lista të ndërfutura, CR i zhveshur brenda rreshtit) fillimisht kalojnë verifikimin e plotë të sintaksës.

Më pas raportohet `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Së pari ekzekuton `check`, pastaj skanon segmentet e vlerave të përkthyeshme dhe kthen intervalin e bajteve, indentimin, strukturën e rreshtit dhe tekstin; vlerat bosh nuk prodhojnë elemente.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Analizon pa kopjim koleksionet brenda rreshtit `[...]` ose `{...}` në `Value`.

### line_iter dhe Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Prodhon në rrjedhë `Line` jo bosh dhe jo koment:

- `line_no`: numri i rreshtit
- `start` / `end` / `after`: offset-i i fillimit dhe i fundit të rreshtit aktual dhe offset-i i bajtit të fillimit të rreshtit pasardhës
- `depth` / `rest`: numri i hapësirave të indentimit dhe teksti pa indentim

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Ofron metodat `empty_str`, `as_str`, `as_list`, `as_dict` dhe `into_owned`.

### Entry dhe Node

`Entry<'a>` regjistron çelësin e fjalorit `key`, numrin e rreshtit `line_no` dhe nyjen e vlerës `node`.

`Node<'a>` dallon `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` dhe `Dict(Vec<Entry<'a>>)`.

### Item dhe Kind

`Item<'a>` ruan intervalin e bajteve `span`, numrin e hapësirave të indentimit `indent`, strukturën e rreshtit `kind` dhe tekstin `text`.

`Kind<'a>` dallon `Block` (`>` bllok shumërreshtësh), `List` (`-` element liste) dhe `Dict(&'a str)` (etiketë fjalori me dy pika).

### render_inline, render_block dhe push_indent

Primitivët e shkrimit prapa:

- `render_inline(out, indent, tag, text)`: shkruan etiketën dhe vlerën njërreshtëshe; kur `text` përmban ndërresë ose elementi i listës ka formën `key: val`, kthehet në bllok `>`.
- `render_block(out, indent, text)`: shkruan si bllok shumërreshtësh `>`, duke unifikuar `\r\n` dhe `\r` në `\n`.
- `push_indent(out, indent)`: shkruan në grup hapësirat e indentimit në fillim

### SyntaxError dhe Result

`SyntaxError` ndahet në gabim sintakse `Line { line_no, msg }` dhe kufizim nëngrupi `Unsupported { line_no, msg }`.

Ofron metodat `line`, `unsupported`, `is_unsupported` dhe `dup_key`.

`Result<T>` është alias i `Result<T, SyntaxError>`.

## Semantika

- Makina me gjendje kryen në një kalim të vetëm klasifikimin e rreshtave, verifikimin e indentimit, kontrollin e çelësave të përsëritur dhe ndërtimin e pemës; `validate` kalon në të njëjtën makinë me gjendje por nuk alokon kontejnerë
- Çelësat dhe vlerat njërreshtësh huazohen nga prerja e hyrjes; vargjet alokohen vetëm kur bashkohen blloqet shumërreshtëshe `>`.
- Të 148 rastet e grupit zyrtar të testeve NestedText kalojnë të gjitha; 66 rastet UTF-8 krahasohen një nga një për mesazhin dhe numrin e rreshtit, ndërsa 2 raste jo-UTF-8 refuzohen në shtresën e dekodimit.
- Kufiri i thellësisë së ndërfutjes është 256; kur tejkalohet, kthehet gabim dhe nuk ndodh tejmbushje e stakut të thread-it thirrës.
- Pasi hiqen rreshtat bosh dhe komentet, rreshtat `>` fqinjë me të njëjtin indentim bashkohen në një vlerë të vetme; `span` i `scan` mbulon të gjithë bllokun shumërreshtësh.
- Mbështetje e zgjeruar për mapimin inline të listës `- <key>: <value>` (çelësat kufizohen në shkronja ASCII, numra dhe `_`/`-`/`.`); `parse_tree` dhe `scan` e refuzojnë këtë formë.
