# nt_syntax

Þegar [NestedText](https://nestedtext.org) er þáttuð leiðir það til margra hrúgúthlutana og afritana að skipta tákngreiningu, inndráttsstaðfestingu og byggingu gildistrés í margar skannanir.

`nt_syntax` lýkur málfræðistaðfestingu, núllafritaðri þáttun gildistrés, streymandi skönnun á línustigi og útdrætti á i18n-undirmengi í einni skönnunarumferð.

Lyklar og gildi á einni línu fá bæði beint lán úr inntakssneiðinni.

[`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) og [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt), sem eru á efra stigi, byggja öll á þessu málfræðilaginu.

## Notkun

Sjá kóðadæmi í [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Keyrsluskipun:`cargo run -p nt_syntax --example parse`

```rust
//! Staðfesta og þátta NestedText og draga út i18n-undirmengistré með línunúmerum

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("skjal má ekki vera tómt");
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

## Viðmót

### check

`pub fn check(src: &str) -> Result<()>`

Staðfestir málfræði í einni umferð og hafnar auk þess berum CR í línum til að koma í veg fyrir skekkju í skrifum til baka á línustigi.

Málfræðivillur ganga fyrir villum vegna undirmengistakmarkana; ógilt inntak verður ekki ranglega tilkynnt sem takmörkun á berum CR.

### validate

`pub fn validate(src: &str) -> Result<()>`

Staðfestir aðeins málfræði skjals, byggir engin ílát og setur ekki saman fjöllínustrengi.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Þáttar skjalið í `Value`; tómt skjal eða inntak sem aðeins inniheldur athugasemdir og auðar línur skila `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Þáttar i18n-undirmengistré og skilar lista af `Entry` með línunúmerum sem byrja á 1.

Styður rótarorðabók, innfelldar orðabækur, ein- eða fjöllínustrengi og lista sem eingöngu innihalda strengi.

Fyrir rithátt utan undirmengis (efsta stig sem er ekki orðabók, innfelld söfn í línu, fjöllínulyklar, innfelling lista, bert CR í línu) er málfræðistaðfestingin keyrð til enda fyrst.

Eftir það er `SyntaxError::Unsupported` tilkynnt.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Keyrir fyrst `check`, skannar síðan þýðanlega gildishluta og skilar bætasviði, inndrætti, línubyggingu og texta; tóm gildi búa ekki til færslur.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Þáttar innfelld söfn á einni línu `[...]` eða `{...}` í `Value` án afritunar.

### line_iter og Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Streymir út `Line` sem eru hvorki tómar né athugasemdir:

- `line_no`:línunúmer
- `start` / `end` / `after`:frávik upphafs og enda núverandi línu og bætafrávik upphafs næstu línu
- `depth` / `rest`:fjöldi inndráttsbila og texti án inndrátts

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Býður upp á aðferðirnar `empty_str`, `as_str`, `as_list`, `as_dict` og `into_owned`.

### Entry og Node

`Entry<'a>` skráir orðabókarlykil `key`, línunúmer `line_no` og gildishnút `node`.

`Node<'a>` greinir á milli `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` og `Dict(Vec<Entry<'a>>)`.

### Item og Kind

`Item<'a>` geymir bætasvið `span`, fjölda inndráttsbila `indent`, línubyggingu `kind` og texta `text`.

`Kind<'a>` greinir á milli `Block` (`>` fjöllínublokkar), `List` (`-` listaatriði) og `Dict(&'a str)` (orðabókarmerki með tvípunkti).

### render_inline, render_block og push_indent

Frumstæðar aðgerðir fyrir skrif til baka:

- `render_inline(out, indent, tag, text)`:skrifar merki og gildi á einni línu; þegar `text` inniheldur línuskil eða listaatriði á forminu `key: val` er honum breytt í `>` blokk
- `render_block(out, indent, text)`:skrifar út sem fjöllínublokk með `>` og sameinar `\r\n` og `\r` í `\n`
- `push_indent(out, indent)`:skrifar upphafsinndráttsbila í einu

### SyntaxError og Result

`SyntaxError` skiptist í málfræðivillu `Line { line_no, msg }` og undirmengistakmörkun `Unsupported { line_no, msg }`.

Býður upp á aðferðirnar `line`, `unsupported`, `is_unsupported` og `dup_key`.

`Result<T>` er samheiti fyrir `Result<T, SyntaxError>`.

## Merking

- Stöðuvélin lýkur flokkun lína, inndráttsstaðfestingu, athugun endurtekinna lykla og byggingu trés í einni umferð; `validate` notar sömu stöðuvél en úthlutar engum ílátum
- Lyklar og gildi á einni línu fá lán úr inntakssneiðinni; aðeins er úthlutað streng þegar margra lína `>` blokkir eru sameinaðar
- Öll 148 tilvik í opinbera NestedText-prófunarsettinu standast; 66 UTF-8 tilvik eru borin saman atriði fyrir atriði að texta og línunúmerum, og 2 tilvik sem ekki eru UTF-8 eru hafnað í afkóðunarlaginu
- Hámarksdýpt innfellingar er 256; ef farið er yfir hana er skilað villu og stafli kallandi þráðar flæðir ekki yfir
- Eftir að auðum línum og athugasemdum er sleppt eru samliggjandi `>` línur með sama inndrætti sameinaðar í eitt gildi; `span` í `scan` nær yfir alla fjöllínublokkina
- Styður að auki innfellda listavörpun `- <key>: <value>` (lyklar takmarkaðir við ASCII bókstafi, tölur og `_`/`-`/`.`); `parse_tree` og `scan` hafna þessum rithætti
