# crc32c_simd

Biblioteca de checksums Castagnoli con aceleración por hardware, que admite cálculo incremental en streaming sin asignación de memoria y un mecanismo de respaldo seguro basado en tablas en entornos sin biblioteca estándar.

## Características principales

- Ruta rápida de instrucciones de hardware: en aarch64, utiliza tres instrucciones CRC en paralelo y una tabla de desplazamientos plegada en tiempo de compilación; en x86_64, emplea tres instrucciones SSE4.2 y una detección de características en tiempo de ejecución para el despacho automático.
- Respaldo seguro en tiempo de compilación: en objetivos que no admiten aceleración por hardware o que tienen la característica std desactivada, se retrocede automáticamente a una implementación de consulta por tabla de ocho vías generada en tiempo de compilación.
- Interfaz de streaming sin asignación: proporciona la comprobación única crc32c, la continuación incremental crc32c_append y el reutilizable Crc32cHasher basado en máquina de estados.

## Ejemplo de uso

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Cálculo único de un vector de prueba estándar
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // El resultado de la continuación segmentada coincide con el del hasher de streaming
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
