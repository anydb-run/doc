# serde_nt

[NestedText](https://nestedtext.org) está orientado a archivos de configuración y texto editado manualmente.

Cuando se integra con el ecosistema de [serde](https://serde.rs), construir primero un árbol intermedio y luego convertir aumenta los costos de asignación en el montón y de copia.

`serde_nt` ofrece deserialización y serialización por flujo basadas en [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

La deserialización admite préstamos sin copia `&str` y `Cow<str>`; los valores de hoja se mapean como cadenas a números, booleanos, caracteres yenums.

## Uso

El código de ejemplo se encuentra en [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Comando para ejecutar: `cargo run -p serde_nt --example conf`

```rust
//! Deserializa NestedText en una estructura y luego la serializa de nuevo a texto

use serde::{Deserialize, Serialize};

#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Conf {
  host: String,
  port: u16,
  debug: bool,
  tag_li: Vec<String>,
}

fn main() -> serde_nt::Result<()> {
  let text = "host: example.com\nport: 8080\ndebug: no\ntag_li:\n  - alpha\n  - beta\n";
  let conf: Conf = serde_nt::from_str(text)?;
  assert_eq!(conf.port, 8080);

  let out = serde_nt::to_string(&conf)?;
  assert_eq!(serde_nt::from_str::<Conf>(&out)?, conf);
  Ok(())
}
```

## Interfaz

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

En un único recorrido por streaming, deserializa texto NestedText en `T`, sin construir un árbol intermedio, y permite tomar prestado directamente `&str` o `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserializa en `T` a partir de un árbol de valores `nt_syntax::Value` ya parseado.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serializa en un único recorrido por streaming a texto NestedText, sin asignar un árbol `Value` intermedio; la salida termina con un salto de línea.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serializa `T` en un `nt_syntax::Value<'static>` con propiedad (ownership).

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Escribe el árbol de valores `nt_syntax::Value` de vuelta a texto; las reglas de formato coinciden con `to_string`.

### Error y Result

`Error` incluye `Syntax(nt_syntax::SyntaxError)` y `Msg(String)`, y ofrece `Error::msg` para construir errores semánticos.

`Result<T>` es un alias de `Result<T, Error>`.

## Mapeo de tipos

- Las cadenas se mapean tal cual; los números, booleanos (`true`/`yes` y `false`/`no`, sin distinguir mayúsculas/minúsculas), `char` y los tipos `FromStr` se analizan a partir de cadenas
- `Option<T>`: un valor vacío corresponde a `None`, y un valor no vacío corresponde a `Some`
- Las listas, tuplas, mapas y estructuras corresponden a listas y dictionarios de NestedText
- Losenums corresponden a una cadena o a un diccionario con una sola clave; admite variantes unitarias y variantes con datos
- Admite `#[serde(untagged)]` y `#[serde(borrow)]`; la deserialización con préstamo es sin copia

## Reglas de escritura de vuelta

- La indención es fija de 2 espacios; las cadenas que contienen saltos de línea o espacios en blanco al inicio/final se escriben como un bloque multilínea `>`
- Las claves que no pueden escribirse en una sola línea (que contienen `: `, espacios en blanco al inicio/final, saltos de línea, o comienzan con un carácter sintáctico indicador) se reescriben como claves multilínea `: `
- Una lista vacía se escribe como `[]`, un diccionario vacío como `{}`, y una cadena vacía como `key:`
- `\r\n` y `\r` sin par vulnerable se escriben como `\n`

## Errores

NestedText no tiene restricciones de esquema; los errores de sintaxis se reportan por línea.

Los mensajes coinciden palabra por palabra con la implementación oficial, por ejemplo `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

La discrepancia de tipos en `from_str` y `from_value` se clasifica como `Error::Msg`, sin número de línea.

## Rendimiento

Pruebas reales con [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 diccionarios anidados, `aarch64`, `--profile bench`, tiempo por operación y número de asignaciones en el montón.

| Operación                       | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Nº de asignaciones |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Validación de sintaxis          | 78 µs (`validate`)       | 317 µs (`loads`)                             | 5 vs 13,849        |
| Parseo a árbol de valores       | 92 µs (`parse`)          | 317 µs (`loads`)                             | 812 vs 13,849      |
| Deserialización (con propiedad) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682    |
| Deserialización (prestada)      | 101 µs                   | 379 µs                                       | 638 vs 17,682      |
| Serialización                   | 40 µs                    | 289 µs                                       | 2 vs 10,415        |

## Limitaciones

- No se admiten arrays de bytes; NestedText no tiene tipos binarios
- Las claves de diccionario deben serializarse como cadenas; usar listas o diccionarios como claves produce error

Las pruebas de concordancia cubren los 148 casos del conjunto de pruebas oficial; después de reescribir, volver a parsear un documento válido mantiene inalterado el árbol de valores.

La comparación palabra por palabra de los mensajes de error y los números de línea está en las pruebas de `nt_syntax`.
