# nt_syntax

[NestedText](https://nestedtext.org)i parsimisel toob leksikaalne tükeldamine, taanduse valideerimine ja väärtuspuu koostamine mitmes skaneerimiskäigus kaasa mitu hunniallokatsiooni ja kopeerimist.

`nt_syntax` teeb ühe skaneerimiskäigu jooksul ära süntaksi valideerimise, nullkopeeriva väärtuspuu parsimise, reatasemelise voogskaneerimise ja rahvusvahelistamise alamhulga eraldamise.

Üherealised võtmed ja väärtused laenatakse otse sisendlõigust.

Ülemise taseme moodulid [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) ja [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) põhinevad kõik sellel süntaksitasemel.

## Kasutamine

Näitekoodi leiate failist [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Käivituskäsk: `cargo run -p nt_syntax --example parse`

```rust
//! Valideeri ja parsi NestedText ning eralda reanumbritega i18n-alamhulga puu

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("mittetühi dokument");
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

## Liides

### check

`pub fn check(src: &str) -> Result<()>`

Valideerib süntaksi ühe käiguga ja keeldub lisaks rea sees olevast paljast CR-ist, et vältida rea suunalise tagasikirjutuse nihkumist.

Süntaksivead on prioriteetsemad kui alamhulga piirangu vead; mittevastava sisendi korral ei raporteerita seda ekslikult palja CR-i piiranguna.

### validate

`pub fn validate(src: &str) -> Result<()>`

Ainult valideerib dokumendi süntaksi, ei koosta konteinereid ega ühenda mitmerealisi stringe.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Parsib dokumendi `Value`-ks; tühi dokument või ainult kommentaare ja tühje ridu sisaldav sisend tagastab `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Parsib rahvusvahelistamise alamhulga puu ja tagastab 1-st algavate reanumbritega `Entry` loendi.

Toetab juurdiktsionaari, pesastatud diktsionaare, ühe- või mitmerealisi stringe ning puhtaid stringiloendeid.

Alamhulgast väljapoole jäävad vormid (ülatasandil mitte-diktsionaar, reasisene kogum, mitmerealised võtmed, loendi pesastamine, rea sees paljas CR) läbivad esmalt täieliku süntaksivalideerimise.

Seejärel raporteeritakse `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Esmalt käivitatakse `check`, seejärel skaneeritakse tõlgitavad väärtuslõigud ning tagastatakse baidivahemik, taandus, rea struktuur ja tekst; tühjad väärtused ei anna kirjet.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Parsib nullkopeerivalt üherealise `[...]` või `{...}` reasisese kogumi `Value`-ks.

### line_iter ja Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Voogesituse teel väljastatakse mittetühjad ja kommentaarivabad `Line`-id:

- `line_no`: reanumber
- `start` / `end` / `after`: praeguse rea algus- ja lõppnihe ning järgmise rea alguse baidinihe
- `depth` / `rest`: taanduse tühikute arv ja taandusest vabastatud sisu

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Pakub meetodeid `empty_str`, `as_str`, `as_list`, `as_dict` ja `into_owned`.

### Entry ja Node

`Entry<'a>` salvestab diktsionaari võtme `key`, reanumbri `line_no` ja väärtussõlme `node`.

`Node<'a>` eristab `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` ja `Dict(Vec<Entry<'a>>)`.

### Item ja Kind

`Item<'a>` hoiab baidivahemikku `span`, taanduse tühikute arvu `indent`, rea struktuuri `kind` ja teksti `text`.

`Kind<'a>` eristab `Block`-i (`>` mitmerealist plokki), `List`-i (`-` loendielementi) ja `Dict(&'a str)`-i (kooloniga diktsionaari silti).

### render_inline, render_block ja push_indent

Tagasikirjutuse primitiivid:

- `render_inline(out, indent, tag, text)`: kirjutab välja üherealise sildi ja väärtuse; kui `text` sisaldab reavahetust või loendielement on kujul `key: val`, teisendatakse see `>` plokiks
- `render_block(out, indent, text)`: kirjutab välja mitmerealise `>` plokina ning ühtlustab `\r\n` ja `\r` kujule `\n`
- `push_indent(out, indent)`: kirjutab hulgikaupa eesolevad taandustühikud

### SyntaxError ja Result

`SyntaxError` jaguneb süntaksiveaks `Line { line_no, msg }` ja alamhulga piiranguks `Unsupported { line_no, msg }`.

Pakub meetodeid `line`, `unsupported`, `is_unsupported` ja `dup_key`.

`Result<T>` on `Result<T, SyntaxError>` aliass.

## Semantika

- Olekumasin teeb ühe läbimisega rea klassifitseerimise, taanduse valideerimise, duplikaatvõtmete kontrolli ja puu koostamise; `validate` kasutab sama olekumasinat, kuid ei allokeeri konteinereid
- Üherealised võtmed ja üherealised väärtused laenatakse sisendlõigust; string allokeeritakse ainult mitmerealiste `>` plokkide ühendamisel
- Ametliku NestedTexti testikomplekti kõik 148 juhtumit läbivad; 66 UTF-8 juhtumi puhul võrreldakse ükshaaval teksti ja reanumbreid, veel 2 mitte-UTF-8 juhtumit lükatakse dekodeerimiskihis tagasi
- Pesastamise sügavuse ülempiir on 256; ületamisel tagastatakse viga, ilma et kutsuva lõime pinu ületäituks
- Pärast tühjade ridade ja kommentaaride eemaldamist ühendatakse sama taandusega külgnevad `>` read üheks väärtuseks; `scan`-i `span` katab kogu mitmerealise ploki
- Laiendusena toetatakse `- <key>: <value>` loendi reasisest vastendust (võti piirdub ASCII tähtede, numbrite ja märkidega `_`/`-`/`.`); `parse_tree` ja `scan` keelduvad sellest vormist
