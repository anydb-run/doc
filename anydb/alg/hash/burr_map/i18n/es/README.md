# burr_map

Implementación de Bumped Ribbon Retrieval (BuRR) para mapeos de clave-valor estáticos de solo lectura, con almacenamiento de valores de cualquier anchura de bits (de 1 a 64), un uso de espacio cercano al límite teórico de la información, vistas de copia cero sin requisitos de alineación y consultas de producto punto vectorial por franjas en GF(2) basadas en `fearless_simd`.

${ ./bench.md }

## Características

- Implementación puramente `no_std` + `alloc`, sin código `unsafe`
- Utiliza un sistema lineal multinivel por franjas y un umbral de desbordamiento por contenedores (bump threshold); los elementos finales caen en una zona de retroceso ordenada y precisa, garantizando la creación correcta del conjunto de claves únicas
- Los valores escritos se truncan automáticamente según la máscara de su anchura de bits; al consultar una clave no incluida se devuelve un valor arbitrario de la misma anchura
- Formato de serialización estrictamente versionado que, durante la decodificación, valida por completo el número mágico, la versión, la anchura de bits, la disposición, los bits de relleno y la redundancia final; admite el préstamo de vistas de copia cero a partir de cualquier fragmento de bytes con alineación arbitraria
- Para las anchuras de bits comunes alineadas por bytes (8, 16, 32 y 64 bits), ofrece producto punto SIMD sin bifurcaciones y consultas por lotes entrelazadas de cuatro vías; en entornos `no_std`, recurre a un nivel de vector de referencia en tiempo de compilación

## Ejemplo de uso

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Construye un mapeo estático de solo lectura con una anchura de valor de 8 bits
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Tras la serialización, toma prestada directamente una vista de copia cero para realizar consultas
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Descripción de la interfaz

### BurrMap

- `from_pairs`: construye el mapeo a partir de pares precalculados `(hash, val)` y rechaza hashes duplicados o anchuras de bits fuera de rango
- `from_key_vals`: construye el mapeo tras aplicar `ihash::hash64` a las claves de bytes
- `get_hash` / `get_key`: consulta de una única clave
- `get_batch`: consulta por lotes de hashes; escribe el prefijo común de los fragmentos de entrada y salida
- `len` / `is_empty` / `bits`: devuelve el número de claves, si el mapeo está vacío y la anchura de bits de los valores
- `bytes` / `overhead_ratio`: devuelve el número total de bytes serializados y la proporción de espacio adicional respecto al límite teórico ideal
- `to_bytes` / `from_bytes`: codificación y decodificación de un formato binario sujeto a validación estricta
- `as_ref`: toma prestada una vista de copia cero como `BurrMapRef`

### BurrMapRef

- `from_bytes`: valida sin asignación de heap y toma prestado un fragmento de bytes, sin requisitos de alineación
- `get_hash` / `get_key` / `get_batch`: interfaz de consulta idéntica a la de `BurrMap`
- `len` / `is_empty` / `bits`: devuelve el número de claves, si el mapeo está vacío y la anchura de bits de los valores

### Error

- `DuplicateKey`: el hash de una clave de entrada está duplicado
- `InvalidBits`: la anchura de bits del valor no se encuentra en el rango `1..=64`
- `InvalidFormat`: el número mágico, la versión, los indicadores reservados, los bits de relleno o los bytes finales son inválidos
- `Truncated`: el búfer de entrada termina antes de tiempo
- `InvalidLayout`: se han violado las restricciones de la cabecera, los parámetros de las capas o la zona de retroceso

## Dependencias relacionadas

- [ihash](https://crates.io/crates/ihash): hash no criptográfico, determinista y rápido de 64 bits
- [fearless_simd](https://crates.io/crates/fearless_simd): abstracción SIMD multiplataforma sin `unsafe`
