# myers_dist

Biblioteca de distancia de edición bit-paralela de Myers y distancia de Levenshtein ponderada con banda de Ukkonen con soporte para `no_std`, con extracción integrada de prefijo y sufijo comunes basada en [fearless_simd](https://crates.io/crates/fearless_simd).

Los escenarios con coste unitario usan la ruta bit-paralela de Myers; los escenarios con pesos personalizados no negativos y truncación por umbral usan programación dinámica en banda no simétrica de Ukkonen, con semántica coherente con `levenshtein` y `levenshtein_less_equal` de PostgreSQL.

## Evaluación de rendimiento

Entorno de evaluación: Apple M2 Max, medido con el perfil `bench` (optimizado con enlazado completo); la validación de todas las rutas produce huellas coincidentes.

- Longitud ASCII 16: Myers 63.12 ns, programación dinámica escalar 250.68 ns (aceleración 3.97×)
- Longitud ASCII 64: Myers 277.41 ns, programación dinámica escalar 3581.13 ns (aceleración 12.91×)
- Longitud ASCII 128: Myers 857.79 ns, programación dinámica escalar 18604.90 ns (aceleración 21.69×)
- Longitud ASCII 255: Myers 2176.60 ns, programación dinámica escalar 69448.55 ns (aceleración 31.91×)
- Longitud Unicode 16: fragmento de caracteres 80.02 ns, cadena 122.71 ns, programación dinámica escalar 337.07 ns (aceleración 4.21×)
- Longitud Unicode 64: fragmento de caracteres 369.12 ns, cadena 650.58 ns, programación dinámica escalar 4393.22 ns (aceleración 11.90×)
- Longitud Unicode 128: fragmento de caracteres 1620.96 ns, cadena 1163.87 ns, programación dinámica escalar 18795.30 ns (aceleración 11.60×)
- Longitud Unicode 255: fragmento de caracteres 3309.11 ns, cadena 4949.59 ns, programación dinámica escalar 72872.69 ns (aceleración 22.02×)
- Prefijo común de 256 bytes (desajuste en la posición 240): ruta vectorial 6.69 ns, ruta escalar 95.93 ns (aceleración 14.33×)

## Características

- El prefijo y el sufijo comunes se eliminan primero mediante SIMD; las cadenas UTF-8 convergen en límites de carácter, reduciendo la longitud del cómputo central
- El coste unitario usa el algoritmo bit-paralelo de Myers: entradas cortas toman la ruta de palabra única, entradas medianas usan bloques de varias palabras en la pila, y entradas muy largas recurren a asignación en memoria apilada cuando `alloc` está habilitado
- Admite pesos de inserción, eliminación y sustitución arbitrarios no negativos y truncación por umbral, restringiendo el ancho de banda según la desviación diagonal real y manejando correctamente costes nulos y pesos asimétricos
- Implementación en Rust completamente segura, sin `unsafe`; con `alloc` deshabilitado, puede ejecutarse sin asignaciones dentro de la capacidad de la pila

## Ejemplo de uso

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Distancia de edición de bytes con coste unitario (Myers bit-paralelo).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Longitud del prefijo y sufijo comunes mediante SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Distancia de edición Unicode para cadenas UTF-8.
  let d_uni = try_edit_str("prefijo_prueba_αβγ_sufijo", "prefijo_prueba_αδβε_sufijo").expect("válido");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Distancia de Levenshtein ponderada alineada con la semántica de PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Rechaza pesos negativos.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Descripción de la interfaz

- `Cost`: estructura de pesos de operaciones no negativos, con campos `ins`, `del`, `sub` y constantes/métodos `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: enumeración de errores que cubre `NegativeCost`, `InputTooLong`, `Overflow`, implementando `Display` y `core::error::Error`
- `edit_bytes`: distancia de edición de fragmento de bytes con coste unitario (requiere habilitar la característica `alloc`)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: distancia de edición de coste unitario que puede devolver errores, con soporte para llamadas `no_std` sin asignaciones
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: distancia de edición ponderada exacta con pesos arbitrarios no negativos
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: distancia de edición ponderada con truncación por umbral, devuelve `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: calcula la longitud del prefijo y sufijo de bytes comunes más largos mediante instrucciones vectoriales
