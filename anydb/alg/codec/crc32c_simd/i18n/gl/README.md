# crc32c_simd

Biblioteca de verificación Castagnoli con aceleración por hardware, que admite cálculo incremental en fluxo sen asignacións e un retroceso seguro baseado en táboas en entornos sen biblioteca estándar.

## Características principais

- Camiño rápido mediante instrucións de hardware: en aarch64 empréganse tres instrucións CRC en paralelo e a compactación de táboas de desprazamento en tempo de compilación; en x86_64 empréganse tres instrucións SSE4.2 combinadas cunha detección de características en tempo de execución para a distribución automática.
- Retroceso seguro en tempo de compilación: nos obxectivos que non admiten aceleración por hardware ou que teñen desactivadas as funcionalidades de std, retrocede automaticamente a unha implementación de oito vías baseada en táboas de consulta de fatías xerada en tempo de compilación.
- Interfaz de fluxo sen asignacións: ofrece a verificación única crc32c, a continuación incremental crc32c_append e o Crc32cHasher, unha máquina de estados reutilizable.

## Exemplo de uso

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Cálculo único dun vector de proba estándar
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // O resultado da continuación por segmentos coincide co do hashador de fluxo
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
