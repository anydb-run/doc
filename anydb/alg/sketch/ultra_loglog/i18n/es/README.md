# ultra_loglog

Librería de estimación de cardinalidad UltraLogLog que admite `no_std` y `alloc`, e implementa la codificación de registros de 8 bits y el estimador FGRA de forma cerrada propuestos por Otmar Ertl en VLDB 2024.

Utiliza [fearless_simd](https://crates.io/crates/fearless_simd) para acelerar la fusión de registros mediante vectorización, [libm](https://crates.io/crates/libm) para cálculos matemáticos sin biblioteca estándar y [ihash](https://crates.io/crates/ihash) para la función de hash de bytes predeterminada.

## Evaluación de rendimiento

Los siguientes resultados se obtuvieron ejecutando las pruebas de referencia en una compilación de optimización para Apple Silicon.

Ancho de banda de fusión (comparación entre implementación vectorizada y de referencia escalar):

- `p=10` (registro de 1024 bytes): vectorizado `91.5 ns` (`11.19 GB/s`), escalar `941.9 ns`, aceleración `10.30x`
- `p=12` (registro de 4096 bytes): vectorizado `370.9 ns` (`11.04 GB/s`), escalar `4150.9 ns`, aceleración `11.19x`
- `p=14` (registro de 16384 bytes): vectorizado `1488.4 ns` (`11.01 GB/s`), escalar `26190.1 ns`, aceleración `17.60x`

Ancho de banda de inserción individual y por lotes (desenrollado en cuatro vías) (1 000 000 hashes aleatorios de 64 bits):

- `p=10`: individual `1.75 ns/op` (`570.5 M/s`), por lotes `1.59 ns/op` (`630.5 M/s`)
- `p=12`: individual `2.32 ns/op` (`431.2 M/s`), por lotes `2.16 ns/op` (`463.4 M/s`)
- `p=14`: individual `3.79 ns/op` (`263.6 M/s`), por lotes `3.44 ns/op` (`290.7 M/s`)

Evaluación de precisión (cardinalidad `100000`, 256 ensayos independientes):

- `p=10` (memoria de 1024 bytes): desviación media `-0.034%`, error relativo estándar medido `2.304%`, valor teórico `2.444%`, valor teórico de HyperLogLog con la misma memoria `3.250%`
- `p=12` (memoria de 4096 bytes): desviación media `-0.162%`, error relativo estándar medido `1.200%`, valor teórico `1.222%`, valor teórico de HyperLogLog con la misma memoria `1.625%`

## Características

- El rango del parámetro de precisión se limita a `4..=20`; se devuelve un error explícito si está fuera de rango o la precisión no coincide
- Los registros de un solo byte se codifican como `(k << 2) | h`, donde `0` indica una posición vacía, los 6 bits superiores registran el rango principal y los 2 bits inferiores registran los bits de historial secundario
- La inserción y la fusión comparten las mismas reglas de transición de registros, que satisfacen la conmutatividad, la asociatividad y la idempotencia
- El núcleo de fusión se implementa con instrucciones vectoriales sin ramas y es equivalente byte a byte a la implementación escalar de referencia
- Formato de serialización integrado con verificación de número mágico, versión, campos reservados y validez de registros; admite vistas de préstamo sin copia para estimación directa
- Implementación en Rust completamente segura, sin `unsafe`

## Demostración de uso

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Escribir conjuntos de claves con intersección en dos esbozos independientes.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Usar fusión vectorizada de registros.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serializar y validar/leer mediante una vista de préstamo sin copia.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Descripción de la interfaz

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: constantes de límites de precisión y longitud de la cabecera de serialización
- `UltraLogLog`: esbozo mutable de estimación de cardinalidad que ofrece `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: vista de solo lectura sin copia basada en bytes serializados; ofrece `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: función de fusión in situ de bytes de registros basada en instrucciones vectoriales
- `merge_bytes_scalar`, `merge_reg_scalar`: funciones de fusión escalar de referencia para validación de equivalencia y pruebas de comparación
- `Error`: enumeración de errores devuelta ante fallos de validación de parámetros, fusión y deserialización; implementa `Display` y `core::error::Error`
