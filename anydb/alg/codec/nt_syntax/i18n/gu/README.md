# nt_syntax

[NestedText](https://nestedtext.org) નું વિશ્લેષણ કરતી વખતે, લેક્સિકલ વિભાજન, ઇન્ડેન્ટેશન ચકાસણી અને મૂલ્ય-વૃક્ષ નિર્માણને અનેક સ્કેનમાં વિભાજિત કરવાથી હીપ પર અનેક વખત આલોકન અને નકલ થાય છે.

`nt_syntax` એક જ પાસ સ્કેનમાં સિન્ટેક્સ ચકાસણી, ઝીરો-કોપી વેલ્યુ ટ્રી પાર્સિંગ, લાઇન-લેવલ સ્ટ્રીમિંગ સ્કેન અને આંતરરાષ્ટ્રીયકરણ સબસેટ એક્સટ્રેક્શન પૂર્ણ કરે છે.

સિંગલ-લાઇન કી અને વેલ્યુ બંને ઇનપુટ સ્લાઇસને સીધા બોરો કરે છે.

ઉપરના સ્તરના [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) અને [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) તમામ આ સિન્ટેક્સ સ્તર પર આધારિત છે.

## વાપરવું

ડેમો કોડ માટે [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs) જુઓ.

ચલાવવાનો આદેશ:`cargo run -p nt_syntax --example parse`

```rust
//! NestedText ને માન્ય કરો અને પાર્સ કરો, લાઇન નંબર સાથે i18n સબસેટ ટ્રી કાઢો

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("બિન-ખાલી દસ્તાવેજ");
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

## ઇન્ટરફેસ

### check

`pub fn check(src: &str) -> Result<()>`

એક જ પાસમાં સિન્ટેક્સ ચકાસે છે, અને વધુમાં લાઇનમાં સીધું CR નકારે છે, જેથી લાઇન-વાઇઝ રાઇટ-બેકમાં ખોટી ગોઠવણી અટકે.

સિન્ટેક્સ ભૂલ સબસેટ મર્યાદાની ભૂલ કરતાં પ્રાધાન્ય ધરાવે છે; ઇનપુટ અમાન્ય હોય ત્યારે તેને ખોટી રીતે સીધા CR મર્યાદા તરીકે નહીં ગણવામાં આવે.

### validate

`pub fn validate(src: &str) -> Result<()>`

ફક્ત દસ્તાવેજનું સિન્ટેક્સ ચકાસે છે, કન્ટેનર બનાવતું નથી, અને મલ્ટી-લાઇન શબ્દમાળાઓ જોડતું નથી.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

દસ્તાવેજને `Value` તરીકે પાર્સ કરે છે; ખાલી દસ્તાવેજ અથવા ફક્ત ટિપ્પણીઓ અને ખાલી લાઇનો ધરાવતું ઇનપુટ `None` પરત કરે છે.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

આંતરરાષ્ટ્રીયકરણ સબસેટ ટ્રી પાર્સ કરે છે, અને 1 થી શરૂ થતા લાઇન નંબર સાથે `Entry` ની યાદી પરત કરે છે.

રૂટ ડિક્શનરી, નેસ્ટેડ ડિક્શનરી, સિંગલ-લાઇન અથવા મલ્ટી-લાઇન શબ્દમાળાઓ અને ફક્ત શબ્દમાળાઓની યાદીને સપોર્ટ કરે છે.

સબસેટની બહારની રચનાઓ (ટોપ-લેવલ બિન-ડિક્શનરી, ઇનલાઇન કલેક્શન, મલ્ટી-લાઇન કી, લિસ્ટ નેસ્ટિંગ, લાઇનમાં સીધું CR) પહેલા સિન્ટેક્સ ચકાસણી પૂરી કરશે.

ત્યારબાદ `SyntaxError::Unsupported` ની જાણ કરે છે.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

પહેલા `check` ચલાવે છે, પછી અનુવાદ કરી શકાય તેવા વેલ્યુ સેગમેન્ટ સ્કેન કરે છે, અને બાઇટ રેન્જ, ઇન્ડેન્ટેશન, લાઇન સ્ટ્રક્ચર અને ટેક્સ્ટ પરત કરે છે; ખાલી વેલ્યુ કોઈ એન્ટ્રી ઉત્પન્ન કરતું નથી.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

ઝીરો-કોપી સાથે સિંગલ-લાઇન `[...]` અથવા `{...}` ઇનલાઇન કલેક્શનને `Value` તરીકે પાર્સ કરે છે.

### line_iter અને Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

સ્ટ્રીમિંગ રીતે બિન-ખાલી અને બિન-ટિપ્પણી `Line` ઉત્પન્ન કરે છે:

- `line_no`:લાઇન નંબર
- `start` / `end` / `after`:વર્તમાન લાઇનની શરૂઆત/અંતનું ઓફસેટ અને આગલી લાઇનના શરૂઆતના બાઇટ ઓફસેટ
- `depth` / `rest`:ઇન્ડેન્ટ સ્પેસની સંખ્યા અને ઇન્ડેન્ટ દૂર કરેલો મુખ્ય ટેક્સ્ટ

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

`empty_str`, `as_str`, `as_list`, `as_dict` અને `into_owned` મેથડ્સ પ્રદાન કરે છે.

### Entry અને Node

`Entry<'a>` ડિક્શનરી કી `key`, લાઇન નંબર `line_no` અને વેલ્યુ નોડ `node` નો રેકોર્ડ રાખે છે.

`Node<'a>` એ `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` અને `Dict(Vec<Entry<'a>>)` ને અલગ પાડે છે.

### Item અને Kind

`Item<'a>` બાઇટ રેન્જ `span`, ઇન્ડેન્ટ સ્પેસની સંખ્યા `indent`, લાઇન સ્ટ્રક્ચર `kind` અને ટેક્સ્ટ `text` સાચવે છે.

`Kind<'a>` એ `Block` (`>` મલ્ટી-લાઇન બ્લોક), `List` (`-` લિસ્ટ આઇટમ) અને `Dict(&'a str)` (કોલન સાથેનું ડિક્શનરી લેબલ) ને અલગ પાડે છે.

### render_inline、render_block અને push_indent

રાઇટ-બેક પ્રિમિટિવ્સ:

- `render_inline(out, indent, tag, text)`:સિંગલ-લાઇન ટેગ અને વેલ્યુ લખે છે; જ્યારે `text` માં ન્યૂલાઇન હોય અથવા લિસ્ટ આઇટમ `key: val` જેવી હોય ત્યારે તેને `>` બ્લોકમાં ફેરવે છે
- `render_block(out, indent, text)`:મલ્ટી-લાઇન `>` બ્લોક તરીકે લખે છે, અને `\r\n` અને `\r` ને `\n` માં એકરૂપ કરે છે
- `push_indent(out, indent)`:આગળના ઇન્ડેન્ટ સ્પેસને બેચમાં લખે છે

### SyntaxError અને Result

`SyntaxError` ને સિન્ટેક્સ ભૂલ `Line { line_no, msg }` અને સબસેટ મર્યાદા `Unsupported { line_no, msg }` માં વિભાજિત કરવામાં આવે છે.

`line`, `unsupported`, `is_unsupported` અને `dup_key` મેથડ્સ પ્રદાન કરે છે.

`Result<T>` એ `Result<T, SyntaxError>` નો એલિયાસ છે.

## સિમેન્ટિક્સ

- સ્ટેટ મશીન એક જ પાસ ટ્રાવર્સમાં લાઇન વર્ગીકરણ, ઇન્ડેન્ટેશન ચકાસણી, ડુપ્લિકેટ કી તપાસ અને ટ્રી બિલ્ડિંગ પૂર્ણ કરે છે; `validate` એ જ સ્ટેટ મશીનમાંથી પસાર થાય છે પરંતુ કન્ટેનર ફાળવતું નથી
- સિંગલ-લાઇન કી અને સિંગલ-લાઇન વેલ્યુ ઇનપુટ સ્લાઇસને બોરો કરે છે; ફક્ત મલ્ટી-લાઇન `>` બ્લોકને જોડતી વખતે શબ્દમાળા ફાળવે છે
- અધિકૃત NestedText ટેસ્ટ સેટના 148 કેસ બધા પાસ થયા; 66 UTF-8 કેસમાં ટેક્સ્ટ અને લાઇન નંબરની એક-એક કરીને સરખામણી કરવામાં આવી, જ્યારે અન્ય 2 બિન-UTF-8 કેસ ડીકોડિંગ સ્તરે નકારવામાં આવ્યા
- નેસ્ટિંગ ઊંડાઈની મર્યાદા 256 છે; મર્યાદા વટાવે ત્યારે ભૂલ પરત કરે છે, અને કૉલ કરતા થ્રેડનો સ્ટેક ઓવરફ્લો થતો નથી
- ખાલી લાઇનો અને ટિપ્પણીઓ દૂર કર્યા પછી, સમાન ઇન્ડેન્ટ ધરાવતી નજીકની `>` લાઇનો એક વેલ્યુમાં જોડાય છે; `scan` નું `span` આખા મલ્ટી-લાઇન બ્લોકને આવરી લે છે
- વિસ્તરણ તરીકે `- <key>: <value>` લિસ્ટ ઇનલાઇન મેપિંગને સપોર્ટ કરે છે (કી ફક્ત ASCII અક્ષરો, અંકો અને `_`/`-`/`.` સુધી મર્યાદિત છે); `parse_tree` અને `scan` આ લખાણશૈલી નકારે છે
