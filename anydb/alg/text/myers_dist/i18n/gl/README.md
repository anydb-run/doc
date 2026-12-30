# myers_dist

Biblioteca de distancia de edición paralela a nivel de bits de Myers e distancia de Levenshtein ponderada en franxa de Ukkonen compatible con `no_std`, con separación de prefixos e sufixos compartidos baseada en [fearless_simd](https://crates.io/crates/fearless_simd).

Nos escenarios de custo unitario emprégase a ruta paralela a nivel de bits de Myers; nos escenarios con pesos personalizados non negativos e truncamento por limiar, emprégase a programación dinámica asimétrica en franxa de Ukkonen, mantendo a semántica de `levenshtein` e `levenshtein_less_equal` de PostgreSQL.

## Avaliación de rendemento

O entorno de avaliación é un Apple M2 Max; as medicións foron realizadas con medicións reais usando o perfil de `bench` (optimizacións activadas ao habilitar a ligazón completa) e todos os trazos de verificación coinciden.

- Lonxitude ASCII 16: Myers 63.12 ns, programación dinámica escalar 250.68 ns (aceleración de 3.97 veces)
- Lonxitude ASCII 64: Myers 277.41 ns, programación dinámica escalar 3581.13 ns (aceleración de 12.91 veces)
- Lonxitude ASCII 128: Myers 857.79 ns, programación dinámica escalar 18604.90 ns (aceleración de 21.69 veces)
- Lonxitude ASCII 255: Myers 2176.60 ns, programación dinámica escalar 69448.55 ns (aceleración de 31.91 veces)
- Lonxitude Unicode 16: segmentación de caracteres 80.02 ns, cadeas 122.71 ns, programación dinámica escalar 337.07 ns (aceleración de 4.21 veces)
- Lonxitude Unicode 64: segmentación de caracteres 369.12 ns, cadeas 650.58 ns, programación dinámica escalar 4393.22 ns (aceleración de 11.90 veces)
- Lonxitude Unicode 128: segmentación de caracteres 1620.96 ns, cadeas 1163.87 ns, programación dinámica escalar 18795.30 ns (aceleración de 11.60 veces)
- Lonxitude Unicode 255: segmentación de caracteres 3309.11 ns, cadeas 4949.59 ns, programación dinámica escalar 72872.69 ns (aceleración de 22.02 veces)
- Prefixo compartido de 256 bytes (descoincidencia na posición 240): ruta vectorial 6.69 ns, ruta escalar 95.93 ns (aceleración de 14.33 veces)

## Características

- Os prefixos e sufixos compartidos sepáranse primeiro mediante SIMD; as cadeas UTF-8 converxen nos límites dos caracteres, reducindo a lonxitude do cálculo central.
- Para custos unitarios emprégase o algoritmo paralelo a nivel de bits de Myers: as entradas curtas seguen a ruta dunha soa palabra, as entradas medianas seguen bloques múltiples de palabras na pila e as entradas moi longas recurren á asignación en heap cando `alloc` está habilitado.
- Admite calquera peso non negativo para inserción, eliminación e substitución, así como o truncamento por limiar; limita o ancho de banda segundo o desprazamento real da diagonal e xestiona correctamente os custos nulos e os pesos asimétricos.
- Implementación totalmente segura en Rust, sen `unsafe`; mesmo desactivando `alloc`, pode executarse sen asignacións mentres a capacidade da pila sexa suficiente.

## Exemplo de uso

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Distancia de edición de bytes con custo unitario (Myers paralelo a nivel de bits).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Lonxitude do prefixo e sufixo compartidos mediante SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Distancia de edición Unicode para cadeas UTF-8.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Distancia de Levenshtein ponderada que se axusta á semántica de PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Rexeita pesos negativos.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Descrición das interfaces

- `Cost`: estrutura de pesos non negativos para as operacións, cos campos `ins`, `del` e `sub`, ademais de `UNIT`, `new`, `try_new` e `is_unit`.
- `Error`: enumeración de erros que abrangue `NegativeCost`, `InputTooLong` e `Overflow`, e que implementa `Display` e `core::error::Error`.
- `edit_bytes`: distancia de edición de fatias de bytes con custo unitario (requer que estea habilitada a característica `alloc`).
- `try_edit_bytes`, `try_edit_chars` e `try_edit_str`: distancias de edición con custo unitario que poden devolver un erro e admiten chamadas `no_std` sen asignacións.
- `try_distance_bytes`, `try_distance_chars` e `try_distance_str`: distancias de edición ponderadas exactas con calquera peso non negativo.
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal` e `try_distance_str_less_equal`: distancias de edición ponderadas con truncamento por limiar, que devolven `min(distance, max_d + 1)`.
- `common_prefix_len` e `common_suffix_len`: calculan mediante instrucións vectoriais as lonxitudes do prefixo e do sufixo compartidos máis longos.
