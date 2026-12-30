# nt_syntax

Ao analizar [NestedText](https://nestedtext.org), a segmentación léxica, a validación de sangrado e a construción da árbore de valores divididas en múltiples pasadas de escaneo provocan varias asignacións en montón e copias.

`nt_syntax` completa a validación sintáctica, a análise da árbore de valores sen copia, o escaneo en fluxo a nivel de liña e a extracción do subconxunto de internacionalización nun único percorrido de escaneo.

As chaves e valores dunha soa liña empréstanse directamente da fatía de entrada.

As capas superiores [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) e [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) baséanse nesta capa de sintaxe.

## Uso

O código de exemplo pódese ver en [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Comando de execución: `cargo run -p nt_syntax --example parse`

```rust
//! Validar e analizar NestedText, extraer a árbore do subconxunto i18n con números de liña

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("documento non baleiro");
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

## Interface

### check

`pub fn check(src: &str) -> Result<()>`

Valida a sintaxe nun único percorrido e rexeita ademais os CR nus nas liñas para evitar desprazamentos na escritura de volta por liñas.

Os erros de sintaxe téñense en conta antes que as restricións do subconxunto; cando a entrada non é válida, non se produce un falso positivo pola restrición de CR nus.

### validate

`pub fn validate(src: &str) -> Result<()>`

Só valida a sintaxe do documento, sen construír contedores nin concatenar cadeas de varias liñas.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Analiza o documento como `Value`; unha entrada baleira ou que só contén comentarios e liñas baleiras devolve `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Analiza a árbore do subconxunto de internacionalización e devolve unha lista de `Entry` con números de liña que comezan en 1.

Admite dicionarios raíz, dicionarios anidados, cadeas dunha ou varias liñas e listas de cadeas puras.

As construcións fóra do subconxunto (non-dicionario de nivel superior, conxuntos en liña, chaves de varias liñas, listas anidadas, CR nus nas liñas) completan primeiro a validación de sintaxe.

A continuación, emítese `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Executa primeiro `check` e despois escanea os treitos de valores traducibles, devolvendo intervalos de bytes, sangrado, estrutura de liña e texto; os valores baleiros non xeran entradas.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Analiza sen copia conxuntos en liña dunha liña `[...]` ou `{...}` como `Value`.

### line_iter e Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Xera en fluxo `Line` non baleiras e non comentarios:

- `line_no`: número de liña
- `start` / `end` / `after`: desprazamentos de comezo e fin da liña actual e desprazamento en bytes do inicio da liña seguinte
- `depth` / `rest`: número de espazos de sangrado e texto corporal sen sangrado

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Dispón dos métodos `empty_str`, `as_str`, `as_list`, `as_dict` e `into_owned`.

### Entry e Node

`Entry<'a>` rexistra a chave do dicionario `key`, o número de liña `line_no` e o nodo de valor `node`.

`Node<'a>` distingue `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` e `Dict(Vec<Entry<'a>>)`.

### Item e Kind

`Item<'a>` garda o intervalo de bytes `span`, o número de espazos de sangrado `indent`, a estrutura de liña `kind` e o texto `text`.

`Kind<'a>` distingue `Block` (bloques de varias liñas `>`), `List` (elementos de lista `-`) e `Dict(&'a str)` (etiquetas de dicionario con dous puntos).

### render_inline, render_block e push_indent

Primitivas de escritura de volta:

- `render_inline(out, indent, tag, text)`: escribe a etiqueta e o valor dunha liña; cando `text` contén saltos de liña ou elementos de lista da forma `key: val`, convértese nun bloco `>`
- `render_block(out, indent, text)`: escribe como bloco de varias liñas `>`, unificando `\r\n` e `\r` en `\n`
- `push_indent(out, indent)`: escribe por lote os espazos de sangrado inicial

### SyntaxError e Result

`SyntaxError` divídese en erros de sintaxe `Line { line_no, msg }` e restricións do subconxunto `Unsupported { line_no, msg }`.

Dispón dos métodos `line`, `unsupported`, `is_unsupported` e `dup_key`.

`Result<T>` é un aliño de `Result<T, SyntaxError>`.

## Semántica

- A máquina de estados completa a clasificación de liñas, a validación de sangrado, a comprobación de chaves duplicadas e a construción da árbore nun único percorrido; `validate` usa a mesma máquina de estados pero non asigna contedores
- As chaves e valores dunha soa liña empréstanse da fatía de entrada; só se asignan cadeas ao combinar bloques de varias liñas `>`
- Os 148 casos do conxunto de probas oficial de NestedText superan todos; 66 casos UTF-8 compáranse liña a liña en texto e números de liña, mentres que 2 casos non UTF-8 rexeitáronse no nivel de decodificación
- O límite de profundidade de anidamento é 256; ao superalo devólvese un erro, sen desbordar a pila do fío chamador
- Eliminadas as liñas baleiras e os comentarios, as liñas adxacentes `>` co mesmo sangrado combínanse nun único valor; o `span` de `scan` cobre o bloque de varias liñas completo
- Admítese como extensión a correspondencia en liña dentro de listas `- <key>: <value>` (chaves limitadas a letras ASCII, díxitos e `_`/`-`/`.`); `parse_tree` e `scan` rexeitan esta notación
