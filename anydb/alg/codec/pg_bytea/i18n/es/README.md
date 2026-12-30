# Codificación y decodificación de texto para campos binarios

Lee el texto hexadecimal y el texto con escapes de estilo antiguo de los campos binarios de PostgreSQL. Para las entradas normales, se reutiliza directamente el slice original; para las entradas con escapes, se reutiliza el búfer del llamador. Al enviar valores del protocolo binario, se pueden pasar directamente los bytes originales.

## Uso

```rust
use pg_bytea::{decode, encode};

fn main() {
  let mut scratch = Vec::new();
  let text = encode(&[0, 92, 255]);
  assert_eq!(text, r"\x005cff");
  assert_eq!(decode(text.as_bytes(), &mut scratch).unwrap(), [0, 92, 255]);
  assert_eq!(decode(br"cat\000", &mut scratch).unwrap(), b"cat\0");
}
```

`write` añade a un búfer existente texto hexadecimal en minúsculas con el prefijo `\x`. `encode` devuelve una nueva cadena. Cuando no se necesite prefijo, se pueden usar `write_hex` o `encode_hex`. Para añadir a una cadena existente números hexadecimales sin prefijo, usa `append_hex`.

`decode` acepta los prefijos `\x` o `\X` y exige que cada byte corresponda a dos dígitos hexadecimales consecutivos, sin omitir espacios en blanco. Sin prefijo, dos barras invertidas representan una sola barra invertida, y los escapes octales de tres dígitos deben estar comprendidos entre `\000` y `\377`. En caso de error, se borra el contenido temporal y se conserva la capacidad.

Si se necesita conservar el resultado de forma independiente, usa `decode_owned`. Para procesar por separado números hexadecimales sin prefijo, usa `decode_hex`. Es posible que los arrays y los archivos importados ya hayan procesado los escapes externos; el llamador debe determinar primero la capa de codificación en la que se encuentra el campo.

Al generar texto hexadecimal sin prefijo en un archivo o terminal, `write_hex_to` codifica por lotes en la pila, escribiendo como máximo 512 bytes cada vez; si se produce un error de escritura, devuelve inmediatamente. Cuando el análisis solo permite escapes de uno o dos dígitos hexadecimales, usa `hex_digit` para leer un solo carácter, que puede estar en mayúsculas o minúsculas.
