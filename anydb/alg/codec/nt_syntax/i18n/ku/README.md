# nt_syntax

Dema [NestedText](https://nestedtext.org) tê parsekirin, dabeşkirina leksîkî, verastkirina indentasyonê û avakirina dara nirxan li ser çend gera skanê têne belavkirin, ev yek dibe sedema gelek veqetandin û kopîkirinên li ser heapê.

`nt_syntax` di yek gera skanê de verastkirina sentaksê, parsekirina dara nirxan a bê kopîkirin, skana herikbar a asta rêzê û derxistina jêrgava navneteweyîkirinê temam dike.

Kilît û nirxên yek-rêzî rasterast ji perçeya têketinê deyn têne girtin.

Her yek ji [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) û [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) yên qata jorîn, hemû li ser vê qata sîntaksê ava bûne.

## Bikaranîn

Ji bo koda nîşandanê, binêre [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Fermana xebitandinê: `cargo run -p nt_syntax --example parse`

```rust
//! NestedText verast bike û parse bike, dara jêrgava i18n bi hejmarên rêzê derxe

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("belgeya ne-vala");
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

## Navber

### check

`pub fn check(src: &str) -> Result<()>`

Bi yek gera sentaksê verast dike, û herwiha CR-ya tazî ya di nav rêzê de red dike da ku di nivîsîna vegerê ya rêz-bi-rêz de şaşbûna lihevanînê pêşî bigire.

Çewtiyên sentaksê li pêş xeletiyên sînordariya jêrgavê ne; dema têketin ne li gorî rêzê be, wekî sînordariya CR-ya tazî bi xeletî nayê ragihandin.

### validate

`pub fn validate(src: &str) -> Result<()>`

Tenê sentaksa belgeyê verast dike; ne konteyner ava dike û ne jî rêzikên çend-rêzî li hev tîne.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Belgeyê wekî `Value` parse dike; têketina belgeya vala an jî tenê şîrove û rêzên vala tê de, `None` vedigerîne.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Dara jêrgava navneteweyîkirinê parse dike û lîsteya `Entry` ya bi hejmarên rêzê yên ji 1 dest pê dikin vedigerîne.

Piştgirî dide ferhenga kok, ferhengên çikandî, rêzikên yek-rêzî an çend-rêzî, û lîsteyên tenê rêzikan.

Nivîsînên derveyî jêrgavê (ne-ferhenga asta jorîn, komikên di nav rêzê de, kilîtên çend-rêzî, lîsteyên çikandî, CR-ya tazî di nav rêzê de) pêşî verastkirina sentaksê bi tevahî derbas dikin.

Piştre `SyntaxError::Unsupported` radigihîne.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Pêşî `check` pêk tîne, paşê beşên nirxên wergerbar skan dike û navbera baytan, indentasyon, struktura rêzê û nivîsê vedigerîne; ji bo nirxên vala tiştek nayê hilberandin.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Bê kopîkirin rêza yekane `[...]` an `{...}` a komika di nav rêzê de wekî `Value` parse dike.

### line_iter û Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Bi awayekî herikbar `Line`ên ne-vala û ne-şîrove derdixe:

- `line_no`: hejmara rêzê
- `start` / `end` / `after`: offseta destpêk û dawiya rêza niha û offseta baytê ya destpêka rêza paşîn
- `depth` / `rest`: hejmara valahiyên indentasyonê û metna bê indentasyon

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Metodên `empty_str`, `as_str`, `as_list`, `as_dict` û `into_owned` pêşkêş dike.

### Entry û Node

`Entry<'a>` kilîta ferhenga `key`, hejmara rêzê `line_no` û girêka nirxê `node` tomar dike.

`Node<'a>` cudakirina `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` û `Dict(Vec<Entry<'a>>)` dike.

### Item û Kind

`Item<'a>` navbera baytan `span`, hejmara valahiyên indentasyonê `indent`, struktura rêzê `kind` û nivîsê `text` tomar dike.

`Kind<'a>` `Block` (`>` bloka çend-rêzî), `List` (`-` hêmana lîsteyê) û `Dict(&'a str)` (etîketa ferhengê ya bi du xalan) cuda dike.

### render_inline、render_block û push_indent

Primîtîfên nivîsîna vegerê:

- `render_inline(out, indent, tag, text)`: etîketa yek-rêzî û nirxê dinivîse; dema `text` xeta nû an hêmana lîsteyê bi şêweya `key: val` dihewîne, wê vediguherîne bloka `>`.
- `render_block(out, indent, text)`: wekî bloka `>` a çend-rêzî dinivîse, `\r\n` û `\r` wekî `\n` yekdeng dike.
- `push_indent(out, indent)`: bi komî valahiyên indentasyona pêşiyê dinivîse.

### SyntaxError û Result

`SyntaxError` dabeşî çewtiya sentaksê `Line { line_no, msg }` û sînordariya jêrgavê `Unsupported { line_no, msg }` dibe.

Metodên `line`, `unsupported`, `is_unsupported` û `dup_key` pêşkêş dike.

`Result<T>` navê din ê `Result<T, SyntaxError>` e.

## Semantîk

- Makîneya rewşê di yek gera gerê de dabeşkirina rêzan, verastkirina indentasyonê, kontrolkirina kilîtên dubare û avakirina darê temam dike; `validate` di heman makîneya rewşê re derbas dibe lê konteyneran veqetîn nake.
- Kilîtên yek-rêzî û nirxên yek-rêzî ji perçeya têketinê deyn têne girtin; tenê dema bloka `>` a çend-rêzî tê yekkirin rêzik tê veqetandin.
- 148 rewşên testa fermî ya NestedText hemû derbas bûn; 66 rewşên UTF-8 yeko-yeko li gorî nivîs û hejmarên rêzê hatin berawirdkirin, û 2 rewşên din ên ne-UTF-8 li qata dekodê hatin redkirin.
- Sînorê jorîn ê kûrahiya çikandinê 256 e; dema derbas bike xeletî vedigerîne û staka têla gazîkirinê serkêşî nake.
- Piştî rakirina rêzên vala û şîroveyan, rêzên `>` yên cîran ên bi heman indentasyonê di yek nirxê de têne yekkirin; `span` a `scan` tevahiya bloka çend-rêzî digire.
- `- <key>: <value>` nexşeya nav-rêzî ya lîsteyê bi berfirehî piştgirî dike (kilît bi tîpên ASCII, reqeman û `_`/`-`/`.` sînordar e); `parse_tree` û `scan` vê nivîsînê red dikin.
