# nt_syntax

En analitzar [NestedText](https://nestedtext.org), dividir la tokenització lèxica, la validació de la indentació i la construcció de l'arbre de valors en diverses passades d'escaneig comporta múltiples allocacions i còpies al heap.

nt_syntax completa en una sola passada d'escaneig la validació sintàctica, l'anàlisi de l'arbre de valors sense còpia, l'escaneig de flux per línies i l'extracció del subconjunt d'internacionalització.

Les claus i els valors d'una sola línia manllevan directament la slice d'entrada.

Les capes superiors [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) i [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) es basen totes en aquesta capa de sintaxi.

## Ús

El codi de demostració es troba a [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Ordre d'execució: `cargo run -p nt_syntax --example parse`

```rust
//! Valida i analitza NestedText, i extreu l'arbre del subconjunt i18n amb números de línia

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("document no buit");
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

## Interfície

### check

`pub fn check(src: &str) -> Result<()>`

Valida la sintaxi en una sola passada i, a més, rebutja els CR nus dins d'una línia per evitar desalineacions en escriure les línies de tornada.

Els errors de sintaxi tenen prioritat sobre els errors de restricció del subconjunt; si l'entrada no és conforme, no es notifica per error com a restricció de CR nus.

### validate

`pub fn validate(src: &str) -> Result<()>`

Només valida la sintaxi del document, no construeix contenidors ni concatena cadenes de diverses línies.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Analitza el document com a `Value`; un document buit o una entrada que només contingui comentaris i línies buides retorna `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Analitza l'arbre del subconjunt d'internacionalització i retorna una llista de `Entry` amb números de línia començant per 1.

Admet diccionaris arrel, diccionaris imbricats, cadenes d'una o diverses línies i llistes de cadenes pures.

Les construccions que queden fora del subconjunt (nivell superior no diccionari, col·leccions en línia, claus de diverses línies, llistes imbricades, CR nus dins d'una línia) primer passen tota la validació sintàctica.

Després es notifica `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Executa primer `check` i després escaneja els segments de valors traduïbles; retorna l'interval de bytes, la indentació, l'estructura de línia i el text; els valors buits no produeixen entrades.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Analitza sense còpia una col·lecció en línia `[...]` o `{...}` d'una sola línia com a `Value`.

### line_iter i Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Produeix en flux `Line` no buides i que no són comentaris:

- `line_no`: número de línia
- `start` / `end` / `after`: desplaçament d'inici i fi de la línia actual i desplaçament de byte d'inici de la línia següent
- `depth` / `rest`: nombre d'espais d'indentació i cos sense indentació

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Proporciona els mètodes `empty_str`, `as_str`, `as_list`, `as_dict` i `into_owned`.

### Entry i Node

`Entry<'a>` registra la clau de diccionari `key`, el número de línia `line_no` i el node de valor `node`.

`Node<'a>` distingeix `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` i `Dict(Vec<Entry<'a>>)`.

### Item i Kind

`Item<'a>` desa l'interval de bytes `span`, el nombre d'espais d'indentació `indent`, l'estructura de línia `kind` i el text `text`.

`Kind<'a>` distingeix `Block` (bloc de diverses línies `>`), `List` (element de llista `-`) i `Dict(&'a str)` (etiqueta de diccionari amb dos punts).

### render_inline, render_block i push_indent

Primitives d'escriptura de tornada:

- `render_inline(out, indent, tag, text)`: escriu una etiqueta i un valor d'una sola línia; quan `text` conté un salt de línia o un element de llista amb la forma `key: val`, es converteix en un bloc `>`
- `render_block(out, indent, text)`: escriu com a bloc `>` de diverses línies i unifica `\r\n` i `\r` en `\n`
- `push_indent(out, indent)`: escriu en bloc els espais d'indentació inicials

### SyntaxError i Result

`SyntaxError` es divideix en errors de sintaxi `Line { line_no, msg }` i restriccions del subconjunt `Unsupported { line_no, msg }`.

Proporciona els mètodes `line`, `unsupported`, `is_unsupported` i `dup_key`.

`Result<T>` és un àlies de `Result<T, SyntaxError>`.

## Semàntica

- La màquina d'estats completa en una sola passada la classificació de línies, la validació de la indentació, la comprovació de claus duplicades i la construcció de l'arbre; `validate` recorre la mateixa màquina d'estats però no assigna contenidors
- Les claus i els valors d'una sola línia manllevan la slice d'entrada, i només s'assignen cadenes en fusionar blocs `>` de diverses línies
- Els 148 casos de la suite de proves oficial de NestedText passen tots; els 66 casos UTF-8 es comparen element per element pel que fa al text i al número de línia, i els altres 2 casos no UTF-8 es rebutgen a la capa de descodificació
- El límit de profunditat d'imbricació és 256, en superar-lo es retorna un error i no es desborda la pila del fil d'execució que fa la crida
- Després de treure les línies buides i els comentaris, les línies `>` adjacents amb la mateixa indentació es fusionen en un sol valor; el `span` de `scan` cobreix tot el bloc de diverses línies
- S'amplia el suport per a mapes en línia dins de llistes `- <key>: <value>` (les claus es limiten a lletres ASCII, dígits i `_`/`-`/`.`); `parse_tree` i `scan` rebutgen aquesta construcció
