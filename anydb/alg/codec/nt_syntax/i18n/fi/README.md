# nt_syntax

Kun [NestedText](https://nestedtext.org) -dokumenttia jäsennetään, leksisen pilkkomisen, sisennysten validoinnin ja arvopuun rakentamisen jakaminen useille läpikäynneille aiheuttaa useita kekomuistivarauksia ja kopioita.

`nt_syntax` suorittaa yhdellä läpikäynnillä syntaksin validoinnin, nollakopioisen arvopuun jäsennyksen, rivitason virtaavan skannauksen ja i18n-osajoukon poiminnan.

Yksiriviset avaimet ja arvot lainaavat syöteviipaleita suoraan.

Ylemmässä kerroksessa moduulit [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) ja [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) perustuvat kaikki tähän syntaksikerrokseen.

## Käyttö

Esimerkkikoodi on tiedostossa [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Suorita komento: `cargo run -p nt_syntax --example parse`

```rust
//! Validoi ja jäsennä NestedText, poimi i18n-osajoukkopuu rivinumeroineen

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("ei-tyhjä asiakirja");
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

## Rajapinta

### check

`pub fn check(src: &str) -> Result<()>`

Validoi syntaksin yhdellä läpikäynnillä ja hylkää lisäksi paljaan CR:n rivin sisällä, estäen riveittäisen takaisinkirjoituksen kohdistusvirheet.

Syntaksivirheet ovat ensisijaisia osajoukkorajoituksen virheisiin nähden; virheellistä syötettä ei raportoida virheellisesti paljaan CR:n rajoituksena.

### validate

`pub fn validate(src: &str) -> Result<()>`

Validoi vain asiakirjan syntaksin, ei rakenna kontteja eikä yhdistä monirivisiä merkkijonoja.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Jäsentää asiakirjan `Value`-arvoksi; tyhjä asiakirja tai syöte, joka sisältää vain kommentteja ja tyhjiä rivejä, palauttaa `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Jäsentää i18n-osajoukon puun ja palauttaa `Entry`-luettelon, jossa on 1-pohjaiset rivinumerot.

Tukee juurisanakirjaa, sisäkkäisiä sanakirjoja, yksirivisiä tai monirivisiä merkkijonoja sekä puhtaita merkkijonolistoja.

Osajoukon ulkopuoliset kirjoitustavat (ei-sanakirja ylätasolla, rivinsisäiset kokoelmat, moniriviset avaimet, sisäkkäiset listat, paljas CR rivin sisällä) ajavat ensin täyden syntaksivalidoinnin.

Sen jälkeen raportoidaan `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Suorittaa ensin `check`-tarkistuksen ja skannaa sitten käännettävät arvosegmentit palauttaen tavuvälit, sisennyksen, rivirakenteen ja tekstin; tyhjät arvot eivät tuota merkintöjä.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Jäsentää nollakopiona yksirivisen `[...]`- tai `{...}`-rivinsisäisen kokoelman `Value`-arvoksi.

### line_iter ja Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Tuottaa virtaavasti `Line`-alkiot, jotka eivät ole tyhjiä eivätkä kommentteja:

- `line_no`: rivinumero
- `start` / `end` / `after`: nykyisen rivin alku- ja loppusiirtymä sekä seuraavan rivin alun tavusiirtymä
- `depth` / `rest`: sisennysten välilyöntien määrä ja sisennyksen jälkeinen sisältö

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Tarjoaa `empty_str`-, `as_str`-, `as_list`-, `as_dict`- ja `into_owned`-metodit.

### Entry ja Node

`Entry<'a>` tallentaa sanakirjan avaimen `key`, rivinumeron `line_no` ja arvosolmun `node`.

`Node<'a>` erottaa `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` ja `Dict(Vec<Entry<'a>>)`.

### Item ja Kind

`Item<'a>` tallentaa tavuvälin `span`, sisennysten välilyöntien määrän `indent`, rivirakenteen `kind` ja tekstin `text`.

`Kind<'a>` erottaa `Block` (`>`-monirivinen lohko), `List` (`-`-listaelementti) ja `Dict(&'a str)` (kaksoispisteellä varustettu sanakirjan tunniste).

### render_inline, render_block ja push_indent

Takaisinkirjoituksen primitiivit:

- `render_inline(out, indent, tag, text)`: kirjoittaa yksirivisen tunnisteen ja arvon; kun `text` sisältää rivinvaihdon tai listaelementin muodossa `key: val`, se muunnetaan `>`-lohkoksi
- `render_block(out, indent, text)`: kirjoittaa monirivisenä `>`-lohkona ja yhdenmukaistaa `\r\n` ja `\r` muotoon `\n`
- `push_indent(out, indent)`: kirjoittaa eränä alussa olevat sisennysvälilyönnit

### SyntaxError ja Result

`SyntaxError` jakautuu syntaksivirheeseen `Line { line_no, msg }` ja osajoukkorajoitukseen `Unsupported { line_no, msg }`.

Tarjoaa `line`-, `unsupported`-, `is_unsupported`- ja `dup_key`-metodit.

`Result<T>` on `Result<T, SyntaxError>`-aliakset.

## Semantiikka

- Tilakone suorittaa rivien luokittelun, sisennysten validoinnin, päällekkäisten avainten tarkistuksen ja puun rakentamisen yhdellä läpikäynnillä; `validate` käyttää samaa tilakonetta mutta ei varaa kontteja
- Yksiriviset avaimet ja yksiriviset arvot lainaavat syöteviipaleita; merkkijono varataan vain monirivisiä `>`-lohkoja yhdistettäessä
- Virallisen NestedText-testisarjan kaikki 148 tapausta menevät läpi; 66 UTF-8-tapausta vertaillaan yksitellen tekstin ja rivinumeroiden osalta, ja loput 2 ei-UTF-8-tapausta hylätään dekoodauskerroksessa
- Sisäkkäisyyden enimmäissyvyys on 256, ylittyessä palautetaan virhe eikä kutsuvan säikeen pino pääse ylivuotamaan
- Kun tyhjät rivit ja kommentit poistetaan, samalla sisennyksellä olevat vierekkäiset `>`-rivit yhdistetään yhdeksi arvoksi; `scan`-funktion `span` kattaa koko monirivisen lohkon
- Laajennettu tuki `- <key>: <value>` -muotoiselle listan sisäiselle mappaukselle (avaimet rajoitettu ASCII-kirjaimiin, numeroihin sekä merkkeihin `_`/`-`/`.`); `parse_tree` ja `scan` hylkäävät tämän kirjoitustavan
