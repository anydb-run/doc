# burr_map

Implementación de Bumped Ribbon Retrieval (BuRR) orientada a mapeos de clave-valor estáticos e de só lectura, compatible co almacenamento de valores de calquera anchura (de 1 a 64 bits), cun consumo de espazo próximo ao límite inferior da teoría da información, vistas de copia cero sen requisitos de alineación, e consultas de produto punto vectorial en GF(2) por franxas baseadas en `fearless_simd`.

${ ./bench.md }

## Características

- Implementación puramente `no_std` + `alloc`, sen código `unsafe`
- Emprega un sistema lineal por franxas multinivel cun limiar de desbordamento por cubetas (bump threshold); os elementos finais caen nunha zona de retroceso ordenada e precisa, garantindo a correcta construción do conxunto de claves únicas
- Os valores escritos redúcense automaticamente mediante a máscara da súa anchura; ao consultar unha clave non incluída, devólvese un valor arbitrario coa mesma anchura
- Formato de serialización estritamente versionado; na descodificación comprábanse por completo o número máxico, a versión, a anchura, a disposición, os bits de recheo e a redundancia final; admítese a vista de copia cero a partir de calquera segmento de bytes cunha alineación arbitraria
- Para as anchuras de bytes habitualmente alineadas (8, 16, 32 e 64 bits), ofrece produto punto SIMD sen ramificacións e consultas por lotes entrelazadas en catro vías; en contornas `no_std`, retrocede a un nivel de vectores de referencia en tempo de compilación

## Demonstración de uso

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Constrúe un mapeo estático e de só lectura con valores de 8 bits
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Tras serializalo, tómase directamente unha vista de copia cero para realizar consultas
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

## Descrición das interfaces

### BurrMap

- `from_pairs`: constrúe o mapeo a partir de pares prehasheados `(hash, val)` e rexeita hashes duplicados ou anchuras fóra de rango
- `from_key_vals`: constrúe o mapeo tras aplicar `ihash::hash64` ás claves en bytes
- `get_hash` / `get_key`: consulta dunha única clave
- `get_batch`: consulta por lotes de hashes; escribe o prefixo común dos segmentos de entrada e saída
- `len` / `is_empty` / `bits`: devolve o número de claves, se está baleiro e a anchura dos valores
- `bytes` / `overhead_ratio`: devolve o número total de bytes serializados e a proporción de espazo adicional respecto do límite inferior ideal
- `to_bytes` / `from_bytes`: codificación e descodificación dun formato binario cunha validación estrita
- `as_ref`: toma prestada unha vista de copia cero do tipo `BurrMapRef`

### BurrMapRef

- `from_bytes`: valida e toma prestado un segmento de bytes sen asignacións no montón, sen requisitos de alineación
- `get_hash` / `get_key` / `get_batch`: interfaces de consulta idénticas ás de `BurrMap`
- `len` / `is_empty` / `bits`: devolve o número de claves, se está baleiro e a anchura dos valores

### Error

- `DuplicateKey`: a entrada contén hashes de claves duplicados
- `InvalidBits`: a anchura do valor non está no rango `1..=64`
- `InvalidFormat`: o número máxico, a versión, os indicadores reservados, os bits de recheo ou os bytes finais son inválidos
- `Truncated`: o búfer de entrada remata antes de tempo
- `InvalidLayout`: incómprense as restricións do encabezado, dos parámetros das capas ou da zona de retroceso

## Dependencias relacionadas

- [ihash](https://crates.io/crates/ihash): hash non criptográfico determinista e rápido de 64 bits
- [fearless_simd](https://crates.io/crates/fearless_simd): abstracción SIMD multiplataforma sen `unsafe`
