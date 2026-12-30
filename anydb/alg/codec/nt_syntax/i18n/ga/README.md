# nt_syntax

Agus [NestedText](https://nestedtext.org) á pharsáil, má roinntear deighilt léacsach, bailíochtú eangaithe agus tógáil chrann luacha ar phasanna iolracha, cruthaítear leithdháiltí carn agus cóipeanna iolracha.

Comhlánaíonn `nt_syntax` bailíochtú comhréire, parsáil chrann luacha gan chóipeáil, scanadh sruthaithe ar leibhéal líne agus eastóscadh fo-thacair i18n laistigh de phas amháin.

Faigheann eochracha agus luachanna aonlíne ar iasacht go díreach ó shlis ionchuir.

Tá na cinn uachtair [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) agus [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) go léir bunaithe ar an sraithe chomhréitigh seo.

## Úsáid

Féach [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) chun an cód léirithe a fheiceáil.

Ordú reatha: `cargo run -p nt_syntax --example parse`

```rust
//! Bailíochtú agus parsáil NestedText, agus eastóscadh crann fo-thacair i18n le huimhreacha líne

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("doiciméad neamhfholamh");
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

## Comhéadan

### check

`pub fn check(src: &str) -> Result<()>`

Déanann sé bailíochtú ar chomhréir i bpas amháin, agus diúltaíonn sé freisin do CR lom laistigh de líne, chun mí-ailíniú a chosc agus ábhar á scríobh ar ais de réir líne.

Tá tosaíocht ag earráidí comhréire thar earráidí srianta fo-thacair; nuair nach gcomhlíonann an t-ionchur na rialacha, ní thuairiscítear go bréagach é mar shrian CR lom.

### validate

`pub fn validate(src: &str) -> Result<()>`

Ní dhéanann sé ach comhréir an doiciméid a bhailíochtú; ní thógann sé coimeádáin agus ní chomhcheanglaíonn sé teaghráin ilíneacha.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Parsálann sé an doiciméad mar `Value`; filleann ionchur folamh nó ionchur nach bhfuil ann ach tráchtanna agus línte bána `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Parsálann sé crann an fho-thacair idirnáisiúnaithe agus filleann sé liosta de `Entry` le huimhreacha líne ag tosú ag 1.

Tacaíonn sé le fréamhfhoclóir, foclóirí neadaithe, teaghráin aonlíne nó ilíneacha, agus liostaí de theaghráin amháin.

I gcás comhréireanna lasmuigh den fho-thacar (barrleibhéal nach foclóir é, bailiúcháin inlíne, eochracha ilíneacha, liostaí neadaithe, CR lom laistigh de líne), comhlánaítear an bailíochtú comhréire ar dtús.

Ina dhiaidh sin, tuairiscítear `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Ritheann sé `check` ar dtús, ansin déanann sé scanadh ar mhíreanna luacha inaistrithe, agus filleann sé raon beart, eangú, struchtúr líne agus téacs; ní tháirgeann luachanna folmha iontrálacha.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Parsálann sé bailiúchán inlíne aonlíne `[...]` nó `{...}` go `Value` gan chóipeáil.

### line_iter agus Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Táirgeann sé go sruthaithe `Line` nach bhfuil folamh ná ina thrácht:

- `line_no`: uimhir líne
- `start` / `end` / `after`: fritháirimh thús/deireadh na líne reatha agus fritháireamh beart thús na chéad líne eile
- `depth` / `rest`: líon na spásanna eangaithe agus an téacs dí-eangaithe

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Cuireann sé na modhanna `empty_str`, `as_str`, `as_list`, `as_dict` agus `into_owned` ar fáil.

### Entry agus Node

Taifeadann `Entry<'a>` eochair an fhoclóra `key`, uimhir líne `line_no` agus nód luacha `node`.

Déanann `Node<'a>` idirdhealú idir `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` agus `Dict(Vec<Entry<'a>>)`.

### Item agus Kind

Stórálann `Item<'a>` raon beart `span`, líon na spásanna eangaithe `indent`, struchtúr líne `kind` agus téacs `text`.

Déanann `Kind<'a>` idirdhealú idir `Block` (bloc ilíneach `>`), `List` (mír liosta `-`) agus `Dict(&'a str)` (lipéad foclóra le hidirstad).

### render_inline, render_block agus push_indent

Bunphrionsabail scríobh ar ais:

- `render_inline(out, indent, tag, text)`: scríobhann sé lipéad agus luach aonlíne; nuair a bhíonn líne nua i `text` nó mír liosta i bhfoirm `key: val`, athraítear go bloc `>` é.
- `render_block(out, indent, text)`: scríobhann sé mar bhloc ilíneach `>`, agus aontaíonn sé `\r\n` agus `\r` go `\n`.
- `push_indent(out, indent)`: scríobhann sé spásanna eangaithe tosaigh ina mbaisc.

### SyntaxError agus Result

Roinntear `SyntaxError` ina earráid chomhréire `Line { line_no, msg }` agus ina shrian fo-thacair `Unsupported { line_no, msg }`.

Cuireann sé na modhanna `line`, `unsupported`, `is_unsupported` agus `dup_key` ar fáil.

Is é `Result<T>` ailias de `Result<T, SyntaxError>`.

## Séimeantaic

- Comhlánaíonn an meaisín stáit aicmiú línte, bailíochtú eangaithe, seiceáil eochracha dúblacha agus tógáil crainn in aon trasnú amháin; úsáideann `validate` an meaisín stáit céanna ach ní leithdháileann sé coimeádáin.
- Faigheann eochracha aonlíne agus luachanna aonlíne ar iasacht ó shlis ionchuir; ní leithdháiltear teaghrán ach amháin agus bloic ilíneacha `>` á gcomhcheangal.
- Éiríonn le gach ceann de 148 cás sa tsraith thástála oifigiúil NestedText; cuirtear 66 cás UTF-8 i gcomparáid mhír ar mhír ó thaobh an téacs agus na huimhreach líne, agus diúltaítear do 2 chás eile nach UTF-8 iad ag an gciseal díchódaithe.
- Is é 256 an uasteorainn ar dhoimhneacht neadaithe; filleann sé earráid nuair a sháraítear í, agus ní chuireann sé stac an tsnáithe ghlaoigh thar maoil.
- Tar éis línte bána agus tráchtanna a bhaint, comhcheanglaítear línte `>` cóngaracha a bhfuil an t-eangú céanna acu ina n-aon luach amháin; clúdaíonn `span` de chuid `scan` an bloc ilíneach iomlán.
- Tacaíonn sé mar shíneadh le mapáil inlíne liosta `- <key>: <value>` (ní cheadaítear san eochair ach litreacha ASCII, digití agus `_`/`-`/`.`); diúltaíonn `parse_tree` agus `scan` don chomhréir seo.
