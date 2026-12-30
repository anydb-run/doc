# nt_syntax

Приликом парсирања [NestedText](https://nestedtext.org), када се раздвајање лексема, провера увлачења и изградња стабла вредности разложе на више пролаза скенирања, то доноси вишеструке алокације на хипу и копирања.

`nt_syntax` у једном пролазу скенирања обавља синтаксну проверу, парсирање стабла вредности без копирања, линијско стриминг скенирање и извлачење i18n подскупа.

Једнолинијски кључеви и вредности директно позајмљују исечак улаза.

Виши слоjevi [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) i [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) zasnovani su na ovom sintaksičkom sloju.

## Коришћење

Primer koda pogledajte u [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Команда за покретање: `cargo run -p nt_syntax --example parse`

```rust
//! Провера и парсирање NestedText-а, извлачење i18n подстабла са бројевима редова

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("непразан документ");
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

## Интерфејс

### check

`pub fn check(src: &str) -> Result<()>`

Проверава синтаксу у једном пролазу и додатно одбија голе CR знакове унутар реда, спречавајући поремећај поравнања при повратном исписивању редова.

Синтаксне грешке имају приоритет над грешкама ограничења подскупа, тако да неисправан улаз неће бити погрешно пријављен као ограничење голог CR.

### validate

`pub fn validate(src: &str) -> Result<()>`

Само проверава синтаксу документа, не гради контејнере и не спаја вишередне низове.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Парсира документ у `Value`; празан документ или улаз који садржи само коментаре и празне редове враћа `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Парсира стабло i18n подскупа и враћа листу `Entry` са бројевима редова који почињу од 1.

Подржава коренски речник, угнежђене речнике, једнолинијске или вишередне низове и листе чистих низова.

Записи изван подскупа (корен који није речник, унутарредне колекције, вишередни кључеви, угнежђене листе, голи CR знакови унутар реда) прво пролазе кроз комплетну синтаксну проверу.

Након тога се пријављује `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Прво извршава `check`, затим скенира преводиве сегменте вредности и враћа бајтовски опсег, увлачење, структуру реда и текст; празне вредности не производе ставке.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Без копирања парсира једнолинијску унутарредну колекцију `[...]` или `{...}` у `Value`.

### line_iter и Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Стримингом производи непразне `Line` објекте који нису коментари:

- `line_no`: број реда
- `start` / `end` / `after`: почетни и завршни помак текућег реда и почетни бајтовски помак следећег реда
- `depth` / `rest`: број размака увлачења и текст без увлачења

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Пружа методе `empty_str`, `as_str`, `as_list`, `as_dict` и `into_owned`.

### Entry и Node

`Entry<'a>` чува кључ речника `key`, број реда `line_no` и чвор вредности `node`.

`Node<'a>` разликује `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` и `Dict(Vec<Entry<'a>>)`.

### Item и Kind

`Item<'a>` чува бајтовски опсег `span`, број размака увлачења `indent`, структуру реда `kind` и текст `text`.

`Kind<'a>` разликује `Block` (`>` вишередни блок), `List` (`-` ставку листе) и `Dict(&'a str)` (ознаку речника са двотачком).

### render_inline, render_block и push_indent

Примитиви за исписивање:

- `render_inline(out, indent, tag, text)`: исписује једнолинијску ознаку и вредност; када `text` садржи прелом реда или ставку листе облика `key: val`, претвара се у `>` блок
- `render_block(out, indent, text)`: исписује као вишередни `>` блок, уједначавајући `\r\n` и `\r` у `\n`
- `push_indent(out, indent)`: укупно уписује почетне размаке увлачења

### SyntaxError и Result

`SyntaxError` се дели на синтаксну грешку `Line { line_no, msg }` и ограничење подскупа `Unsupported { line_no, msg }`.

Пружа методе `line`, `unsupported`, `is_unsupported` и `dup_key`.

`Result<T>` је алијас за `Result<T, SyntaxError>`.

## Семантика

- Машина стања у једном пролазу обавља класификацију редова, проверу увлачења, проверу дупликата кључева и изградњу стабла; `validate` користи исту машину стања, али не алокира контејнере
- Једнолинијски кључеви и једнолинијске вредности позајмљују исечак улаза, а низ се алокира само при спајању вишередних `>` блокова
- Сви 148 случајева званичног NestedText тест скупа пролазе; 66 UTF-8 случајева се појединачно пореде по тексту поруке и броју реда, док се још 2 случаја која нису UTF-8 одбијају на нивоу декодирања
- Горња граница дубине угнежђивања је 256; када се прекорачи, враћа се грешка и не долази до преливања стека позивајуће нити
- Након уклањања празних редова и коментара, суседни `>` редови истог увлачења спајају се у једну вредност; `span` у `scan` покрива цео вишередни блок
- Проширење подржава унутарредно мапирање листе `- <key>: <value>` (кључеви ограничени на ASCII слова, цифре и `_`/`-`/`.`); `parse_tree` и `scan` одбијају тај запис
