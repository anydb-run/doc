# ultra_loglog

Biblioteca de estimación de cardinalidade UltraLogLog compatible con `no_std` e `alloc`, que implementa a codificación de rexistros de 8 bits e o estimador FGRA de forma pechada propostos por Otmar Ertl en VLDB 2024.

Emprega [fearless_simd](https://crates.io/crates/fearless_simd) para acelerar mediante vectorización a fusión de rexistros, [libm](https://crates.io/crates/libm) para cálculos matemáticos sen biblioteca estándar e [ihash](https://crates.io/crates/ihash) para un hash de bytes por defecto.

## Avaliación do rendemento

Os resultados medidos das probas de referencia executadas nunha compilación de publicación para Apple Silicon son os seguintes.

Rendemento de fusión (comparación entre a implementación vectorizada e a de referencia escalar):

- `p=10` (rexistros de 1024 bytes): vectorizado `91.5 ns` (`11.19 GB/s`), escalar `941.9 ns`, aceleración `10.30x`
- `p=12` (rexistros de 4096 bytes): vectorizado `370.9 ns` (`11.04 GB/s`), escalar `4150.9 ns`, aceleración `11.19x`
- `p=14` (rexistros de 16384 bytes): vectorizado `1488.4 ns` (`11.01 GB/s`), escalar `26190.1 ns`, aceleración `17.60x`

Rendemento de inserción individual e en lote con despregamento de catro vías (1 millón de hashes aleatorios de 64 bits):

- `p=10`: individual `1.75 ns/op` (`570.5 M/s`), en lote `1.59 ns/op` (`630.5 M/s`)
- `p=12`: individual `2.32 ns/op` (`431.2 M/s`), en lote `2.16 ns/op` (`463.4 M/s`)
- `p=14`: individual `3.79 ns/op` (`263.6 M/s`), en lote `3.44 ns/op` (`290.7 M/s`)

Avaliación da precisión (cardinalidade `100000`, 256 probas independentes):

- `p=10` (memoria de 1024 bytes): desviación media `-0.034%`, erro estándar relativo medido `2.304%`, valor teórico `2.444%`, valor teórico de HyperLogLog coa mesma memoria `3.250%`
- `p=12` (memoria de 4096 bytes): desviación media `-0.162%`, erro estándar relativo medido `1.200%`, valor teórico `1.222%`, valor teórico de HyperLogLog coa mesma memoria `1.625%`

## Características

- O rango dos parámetros de precisión está limitado a `4..=20`; se se excede ou a precisión non coincide, devólvese explicitamente un erro
- Os rexistros dun byte codifícanse mediante `(k << 2) | h`, onde `0` indica unha posición baleira, os 6 bits superiores rexistran a orde principal e os 2 bits inferiores rexistran os bits históricos secundarios
- A inserción e a fusión comparten o mesmo conxunto de regras de transferencia de rexistros, que satisfán as leis de conmutatividade, asociatividade e idempotencia
- O núcleo de fusión está implementado mediante instrucións vectoriais sen desviacións e é equivalente, byte a byte, á implementación de referencia escalar
- Inclúe un formato de serialización con número máxico, versión, campos reservados e comprobación da validez dos rexistros, que permite estimar directamente mediante vistas de préstamo sen copia
- Implementación en Rust puramente segura, sen ningún `unsafe`

## Exemplo de uso

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Escribir conxuntos de claves con intersección en dous bosquedos independentes.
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

  // Empregar a fusión vectorizada de rexistros.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serializar e comprobar e ler mediante unha vista de préstamo sen copia.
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

## Descrición das interfaces

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: constantes de límites de precisión e lonxitude do cabeceiro de serialización
- `UltraLogLog`: bosquedo de estimación de cardinalidade variable que ofrece `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: vista de só lectura sen copia baseada en bytes serializados que ofrece `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: función in situ para fusionar bytes de rexistros mediante instrucións vectoriais
- `merge_bytes_scalar` e `merge_reg_scalar`: funcións de fusión de referencia escalar para comprobar a equivalencia e realizar avaliacions comparativas
- `Error`: enumeración de erros devoltos ante fallos na validación de parámetros, na fusión ou na deserialización; implementa `Display` e `core::error::Error`
