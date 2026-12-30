# nt_syntax

Al analizar [NestedText](https://nestedtext.org), la segmentación léxica, la validación de sangrado y la construcción del árbol de valores divididas en múltiples pasadas de escaneo generan varias asignaciones de pila y copias.

`nt_syntax` completa la validación sintáctica, el análisis del árbol de valores sin copia, el escaneo en streaming a nivel de línea y la extracción del subconjunto de internacionalización en una sola pasada.

Tanto las llaves como los valores de línea única se toman directamente por referencia de la entrada.

Las capas superiores [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) e [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) se basan todas en esta capa de sintaxis.

## Uso

El código de demostración está en [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Comando de ejecución: `cargo run -p nt_syntax --example parse`

```rust
//! Valida y analiza NestedText, extrayendo el árbol del subconjunto i18n con números de línea

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("documento no vacío");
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

## Interfaz

### check

`pub fn check(src: &str) -> Result<()>`

Valida la sintaxis en una pasada y rechaza además CR sueltos dentro de líneas para evitar desalineaciones al reescribir línea por línea.

Los errores sintáticos tienen prioridad sobre los mensajes de restricción del subconjunto; si la entrada no es válida, no se emitirá un falso positivo de restricción de CR suelto.

### validate

`pub fn validate(src: &str) -> Result<()>`

Solo valida la sintaxis del documento; no construye contenedores ni concatena cadenas multilínea.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Analiza el documento como `Value`; una entrada vacía o que solo contiene comentarios y líneas en blanco devuelve `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Analiza el árbol del subconjunto de internacionalización y devuelve una lista de `Entry` con números de línea que comienzan en 1.

Admite diccionarios raíz, diccionarios anidados, cadenas de línea única o multilínea y listas de cadenas puras.

Las construcciones fuera del subconjunto (no diccionario en nivel superior, colecciones en línea, llaves multilínea, listas anidadas, CR sueltos en línea) primero completan la validación sintáctica.

Luego se emite `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Ejecuta primero `check` y luego escanea los segmentos de valores traducibles; devuelve el intervalo de bytes, el sangrado, la estructura de línea y el texto; los valores vacíos no producen entradas.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Analiza sin copia colecciones en línea de una sola línea `[...]` o `{...}` como `Value`.

### line_iter y Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Produce en streaming `Line` no vacías y no comentarios:

- `line_no`: número de línea
- `start` / `end` / `after`: desplazamientos de inicio y fin de la línea actual y desplazamiento de bytes de inicio de la siguiente línea
- `depth` / `rest`: número de espacios de sangrado y texto sin sangrado

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Proporciona los métodos `empty_str`, `as_str`, `as_list`, `as_dict` e `into_owned`.

### Entry y Node

`Entry<'a>` registra la llave de diccionario `key`, el número de línea `line_no` y el nodo de valor `node`.

`Node<'a>` distingue entre `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` y `Dict(Vec<Entry<'a>>)`.

### Item y Kind

`Item<'a>` almacena el intervalo de bytes `span`, el número de espacios de sangrado `indent`, la estructura de línea `kind` y el texto `text`.

`Kind<'a>` distingue entre `Block` (bloque multilínea `>`), `List` (ítem de lista `-`) y `Dict(&'a str)` (etiqueta de diccionario con dos puntos).

### render_inline, render_block y push_indent

Primitivas de escritura:

- `render_inline(out, indent, tag, text)`: escribe una etiqueta y valor de línea única; si `text` contiene saltos de línea o ítems de lista de la forma `key: val`, se convierte en un bloque `>`
- `render_block(out, indent, text)`: escribe como bloque multilínea `>`, unificando `\r\n` y `\r` en `\n`
- `push_indent(out, indent)`: escribe en lote los espacios de sangrado iniciales

### SyntaxError y Result

`SyntaxError` se divide en error sintáctico `Line { line_no, msg }` y restricción de subconjunto `Unsupported { line_no, msg }`.

Proporciona los métodos `line`, `unsupported`, `is_unsupported` e `dup_key`.

`Result<T>` es un alias de `Result<T, SyntaxError>`.

## Semántica

- La máquina de estados completa en un solo recorrido la clasificación de líneas, la validación de sangrado, la detección de llaves duplicadas y la construcción del árbol; `validate` usa la misma máquina de estados pero no asigna contenedores
- Las llaves y valores de línea única se toman por referencia de la entrada; solo se asignan cadenas al combinar bloques multilínea `>`
- Los 148 casos del conjunto de pruebas oficial de NestedText pasan todos; los 66 casos UTF-8 se comparan ítem a ítem en texto y número de línea, y los otros 2 casos no UTF-8 se rechazan en la capa de decodificación
- El límite de profundidad de anidación es 256; al superarlo se devuelve un error y no se desborda la pila de la hilo actual
- Tras eliminar líneas en blanco y comentarios, las líneas `>` adyacentes con el mismo sangrado se combinan en un solo valor; el `span` de `scan` cubre todo el bloque multilínea
- Se admite la extensión de mapeos en línea en listas `- <key>: <value>` (llaves limitadas a letras ASCII, dígitos y `_`/`-`/`.`); `parse_tree` y `scan` rechazan esta forma
