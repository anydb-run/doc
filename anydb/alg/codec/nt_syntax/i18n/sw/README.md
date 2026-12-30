# nt_syntax

Kuchanganua [NestedText](https://nestedtext.org) kwa kugawanya uchambuzi wa kileksia, uthibitishaji wa indent na ujenzi wa mti wa thamani katika skani nyingi husababisha ugawaji wa heap na kunakili mara nyingi.

`nt_syntax` hukamilisha uthibitishaji wa sarufi, uchanganuzi wa mti wa thamani bila kunakili, skani ya mtiririko ya ngazi ya mstari na uchimbaji wa seti ndogo ya i18n ndani ya skani moja.

Funguo na thamani za mstari mmoja hukopa moja kwa moja kipande cha ingizo.

Vipengele vya juu [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) na [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) vyote vinajenga kwenye tabaka hili la sintaksisi.

## Matumizi

Kwa msimbo wa mfano, angalia [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Amri ya kuendesha: `cargo run -p nt_syntax --example parse`

```rust
//! Huthibitisha na kuchanganua NestedText, na kuchimba mti mdogo wa i18n wenye nambari za mistari

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("hati isiyo tupu");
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

## Kiolesura

### check

`pub fn check(src: &str) -> Result<()>`

Huthibitisha sarufi kwa skani moja, na pia hukataa CR tupu ndani ya mstari, ili kuzuia upotoshaji wa uandikaji wa mistari.

Hitilafu za sarufi huchukua kipaumbele juu ya hitilafu za kikomo cha seti ndogo; ingizo lisilo sahihi halitaripotiwi kimakosa kama kikomo cha CR tupu.

### validate

`pub fn validate(src: &str) -> Result<()>`

Huthibitisha sarufi ya hati pekee, haitengi chombo, na haiunganishi mifuatano ya herufi ya mistari mingi.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Huchanganua hati kuwa `Value`; hati tupu au ingizo lenye maoni na mistari tupu pekee hurudisha `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Huchanganua mti mdogo wa i18n na kurudisha orodha ya `Entry` yenye nambari za mistari kuanzia 1.

Inaunga mkono kamusi ya mzizi, kamusi zilizopachikwa, mifuatano ya herufi ya mstari mmoja au mingi, na orodha za mifuatano ya herufi pekee.

Maandishi yaliyo nje ya seti ndogo (kisicho kamusi kwenye ngazi ya juu, mkusanyiko wa ndani ya mstari, funguo za mistari mingi, orodha zilizopachikwa, CR tupu ndani ya mstari) hukamilisha kwanza uthibitishaji wa sarufi.

Kisha huripoti `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Hutekeleza kwanza `check`, kisha huchanganua sehemu za thamani zinazoweza kutafsiriwa, na kurudisha span ya baiti, indent, muundo wa mstari na maandishi; thamani tupu hazitoi vipengele.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Huchanganua bila kunakili mkusanyiko wa ndani ya mstari wa `[...]` au `{...}` kuwa `Value`.

### line_iter na Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Hutoa kwa mtiririko `Line` zisizo tupu na zisizo maoni:

- `line_no`：nambari ya mstari
- `start` / `end` / `after`：offset za mwanzo na mwisho wa mstari wa sasa na offset ya baiti ya mwanzo wa mstari unaofuata
- `depth` / `rest`：idadi ya nafasi za indent na maandishi yaliyoondolewa indent

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Hutoa mbinu `empty_str`, `as_str`, `as_list`, `as_dict` na `into_owned`.

### Entry na Node

`Entry<'a>` hurekodi ufunguo wa kamusi `key`, nambari ya mstari `line_no` na nodi ya thamani `node`.

`Node<'a>` hutofautisha `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` na `Dict(Vec<Entry<'a>>)`.

### Item na Kind

`Item<'a>` huhifadhi span ya baiti `span`, idadi ya nafasi za indent `indent`, muundo wa mstari `kind` na maandishi `text`.

`Kind<'a>` hutofautisha `Block` (`>` kizuizi cha mistari mingi), `List` (kipengele cha orodha `-`) na `Dict(&'a str)` (lebo ya kamusi yenye koloni).

### render_inline, render_block na push_indent

Primitive za uandikaji wa kurudi:

- `render_inline(out, indent, tag, text)`: huandika lebo na thamani za mstari mmoja; `text` ikiwa na mstari mpya au kipengele cha orodha chenye umbo `key: val` hugeuzwa kuwa kizuizi cha `>`
- `render_block(out, indent, text)`: huandika kama kizuizi cha `>` cha mistari mingi, na husawazisha `\r\n` na `\r` kuwa `\n`
- `push_indent(out, indent)`: huandika kwa kundi nafasi za indent zinazotangulia

### SyntaxError na Result

`SyntaxError` imegawanywa kuwa hitilafu ya sarufi `Line { line_no, msg }` na kikomo cha seti ndogo `Unsupported { line_no, msg }`.

Hutoa mbinu `line`, `unsupported`, `is_unsupported` na `dup_key`.

`Result<T>` ni jina mbadala la `Result<T, SyntaxError>`.

## Semantiki

- Mashine ya hali hukamilisha uainishaji wa mistari, uthibitishaji wa indent, ukaguzi wa funguo zinazorudiwa na ujenzi wa mti ndani ya upitishaji wa mzunguko mmoja; `validate` hutumia mashine hiyo hiyo ya hali lakini haitengi chombo
- Funguo za mstari mmoja na thamani za mstari mmoja hukopa kipande cha ingizo; hutenga mfuatano wa herufi tu wakati wa kuunganisha kizuizi cha `>` cha mistari mingi
- Seti rasmi ya majaribio ya NestedText yenye visa 148 yote yamefaulu; visa 66 vya UTF-8 vimelinganishwa kipengele kwa kipengele kwa maandishi na nambari za mistari, na visa vingine 2 visivyo UTF-8 vimekataliwa katika tabaka la usimbuaji
- Kikomo cha kina cha upachikaji ni 256; kinapozidi hurudisha hitilafu, na haitafurika rafu ya thread inayoiita
- Baada ya kuondoa mistari tupu na maoni, mistari ya `>` iliyo karibu yenye indent sawa huunganishwa kuwa thamani moja; `span` ya `scan` hufunika kizuizi chote cha mistari mingi
- Usaidizi uliopanuliwa kwa ramani ya ndani ya mstari kwenye orodha `- <key>: <value>` (funguo zimezuiwa kwa herufi za ASCII, tarakimu na `_`/`-`/`.`); `parse_tree` na `scan` hukataa maandishi hayo
