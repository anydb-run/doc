# ordkey

Biblioteca de codificación de claves de tuplas biyectiva y que preserva el orden, orientada a motores de almacenamiento, capas de índice y metadatos de objetos; compatible con `no_std` y Rust puramente seguro, y acelera el escaneo de bytes cero y la inversión de bits mediante [fearless_simd](https://crates.io/crates/fearless_simd).

Cumple inyectividad, ausencia de prefijos e isomorfismo estrictamente ordenado: cualquier concatenación de tuplas puede decodificarse de forma única y reversible, sin delimitadores heurísticos ni conjeturas por truncamiento.

## Características

- Mapeo totalmente ordenado de valores de ancho fijo: cubre enteros sin signo, enteros con signo con inversión del bit de signo, flotantes IEEE-754 totalmente ordenados y valores booleanos; además admite variantes estrictamente decrecientes mediante inversión de bits
- Codificación de bytes de longitud variable sin escape de ceros: en orden ascendente, `0x00` se escapa como `0x00 0xFF` y se termina con `0x00 0x00`; las entradas habituales sin bytes cero solo añaden 2 bytes de sobrecarga, mientras que en orden descendente se emplea su complemento bit a bit exacto
- Límite superior de prefijo exacto: `prefix_end` y `bytes_prefix_bounds` calculan el límite superior mínimo y mutuamente excluyente; las entradas compuestas exclusivamente por `0xFF` devuelven explícitamente `None` para evitar desbordamientos silenciosos
- Decodificación estrictamente normativa: `KeyCursor` y el decodificador de bytes rechazan el truncamiento, los escapes inválidos, los valores booleanos no válidos y los bytes basura al final
- Implementación sin `unsafe`, ejecutable en entornos `no_std` con `alloc`

## Ejemplo de uso

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Codificar una tupla de metadatos de versión de objeto compuesto: (etiqueta de dominio, número de cubeta, clave del objeto, marca de tiempo decreciente).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Calcular el intervalo de prefijo exacto y semiabierto para permitir un barrido por saltos con colapso de delimitadores.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Descripción de la interfaz

- `KeyEncoder`: codificador de tuplas encadenable que admite variantes ascendentes y descendentes para tipos básicos, así como la escritura de cadenas de bytes terminadas y prefijos no terminados
- `KeySink`: abstracción para la salida del codificador; la implementación predeterminada utiliza `Vec<u8>`
- `KeyCursor`: decodificador secuencial sin copias; `finish` valida estrictamente que no queden bytes residuales al final
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes` y `decode_bytes_desc`: funciones independientes para codificar y decodificar campos de bytes
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key` y `bytes_prefix_bounds`: funciones para calcular límites superiores de prefijos semiabiertos exactos, avanzar in situ, obtener el sucesor inmediato y determinar intervalos
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr` y `decode_*_desc_arr`: funciones de codificación y decodificación sin asignación para arreglos de tamaño fijo en la pila
- `first_byte`, `first_zero`, `last_non_byte` e `invert_copy`: funciones auxiliares para el escaneo vectorizado de bytes y la inversión de bits
- `Error`: enumeración de errores de codificación y decodificación que implementa `Display` y `core::error::Error`
