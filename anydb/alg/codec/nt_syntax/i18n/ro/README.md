# nt_syntax

Când se parsează [NestedText](https://nestedtext.org), împărțirea tokenizării, validării indentării și construirii arborelui de valori în mai multe treceri de scanare aduce multiple alocări și copieri pe heap.

`nt_syntax` realizează validarea sintaxei, parsarea zero-copy a arborelui de valori, scanarea în flux la nivel de linie și extragerea subsetului de internaționalizare într-o singură trecere de scanare.

Cheile și valorile pe o singură linie împrumută direct slice-ul de intrare.

Straturile superioare [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) și [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) se bazează toate pe acest strat sintactic.

## Utilizare

Codul de exemplu este disponibil în [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Comandă de rulare: `cargo run -p nt_syntax --example parse`

```rust
//! Validează și parsează NestedText, extrage arborele subsetului i18n cu numere de linie

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("document nevid");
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

## Interfață

### check

`pub fn check(src: &str) -> Result<()>`

Validează sintaxa într-o singură trecere și respinge suplimentar CR brut în interiorul liniei, pentru a preveni decalajul la scrierea înapoi orientată pe linii.

Erorile de sintaxă au prioritate față de erorile de restricție a subsetului; când intrarea nu este conformă, nu se raportează eronat ca restricție de CR brut.

### validate

`pub fn validate(src: &str) -> Result<()>`

Validează doar sintaxa documentului, fără a construi containere și fără a concatena șiruri pe mai multe linii.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Parsează documentul ca `Value`; un document gol sau o intrare care conține doar comentarii și linii goale returnează `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Parsează arborele subsetului de internaționalizare și returnează o listă de `Entry` cu numere de linie începând de la 1.

Suportă dicționar rădăcină, dicționare imbricate, șiruri pe o singură linie sau pe mai multe linii și liste de șiruri pure.

Construcțiile în afara subsetului (nivel superior non-dicționar, colecții inline, chei pe mai multe linii, liste imbricate, CR brut în linie) parcurg mai întâi validarea sintaxei.

Apoi raportează `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Execută mai întâi `check`, apoi scanează segmentele de valori traductibile, returnând intervalul de octeți, indentarea, structura liniei și textul; valorile goale nu produc intrări.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Parsează zero-copy colecții inline `[...]` sau `{...}` pe o singură linie ca `Value`.

### line_iter și Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Produce în flux `Line` nevid și care nu este comentariu:

- `line_no`: număr de linie
- `start` / `end` / `after`: offsetul de început și sfârșit al liniei curente și offsetul de început în octeți al liniei următoare
- `depth` / `rest`: numărul de spații de indentare și corpul fără indentare

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Oferă metodele `empty_str`, `as_str`, `as_list`, `as_dict` și `into_owned`.

### Entry și Node

`Entry<'a>` înregistrează cheia de dicționar `key`, numărul de linie `line_no` și nodul de valoare `node`.

`Node<'a>` distinge `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` și `Dict(Vec<Entry<'a>>)`.

### Item și Kind

`Item<'a>` păstrează intervalul de octeți `span`, numărul de spații de indentare `indent`, structura liniei `kind` și textul `text`.

`Kind<'a>` distinge `Block` (bloc `>` pe mai multe linii), `List` (element de listă `-`) și `Dict(&'a str)` (etichetă de dicționar cu două puncte).

### render_inline, render_block și push_indent

Primitive de scriere înapoi:

- `render_inline(out, indent, tag, text)`: scrie eticheta și valoarea pe o singură linie; când `text` conține newline sau un element de listă de forma `key: val`, se transformă în bloc `>`
- `render_block(out, indent, text)`: scrie ca bloc `>` pe mai multe linii, unificând `\r\n` și `\r` în `\n`
- `push_indent(out, indent)`: scrie în bloc spațiile de indentare inițiale

### SyntaxError și Result

`SyntaxError` se împarte în eroare de sintaxă `Line { line_no, msg }` și restricție de subset `Unsupported { line_no, msg }`.

Oferă metodele `line`, `unsupported`, `is_unsupported` și `dup_key`.

`Result<T>` este alias pentru `Result<T, SyntaxError>`.

## Semantică

- Mașina de stări realizează clasificarea liniilor, validarea indentării, verificarea cheilor duplicate și construirea arborelui într-o singură parcurgere; `validate` folosește aceeași mașină de stări, dar nu alocă containere
- Cheile și valorile pe o singură linie împrumută slice-ul de intrare, alocând șiruri doar la combinarea blocurilor `>` pe mai multe linii
- Toate cele 148 de cazuri din setul oficial de teste NestedText trec; 66 de cazuri UTF-8 sunt comparate element cu element pentru text și număr de linie, iar alte 2 cazuri non-UTF-8 sunt respinse la nivelul de decodare
- Limita de adâncime de imbricare este 256; la depășire se returnează o eroare, fără a depăși stiva firului apelant.
- După eliminarea liniilor goale și a comentariilor, liniile `>` adiacente cu aceeași indentare se combină într-o singură valoare; `span` din `scan` acoperă întregul bloc pe mai multe linii
- Extinde suportul pentru maparea inline în listă `- <key>: <value>` (cheile sunt limitate la litere ASCII, cifre și `_`/`-`/`.`); `parse_tree` și `scan` resping această construcție
