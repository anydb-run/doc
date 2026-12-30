# ordkey

Biblioteca de codificación de chaves de tupela biyectiva e ordenada, orientada a motores de almacenamento, capas de índice e metadatos de obxectos; compatible con `no_std` e Rust puramente seguro, e acelera mediante [fearless_simd](https://crates.io/crates/fearless_simd) o escaneo de bytes cero e a inversión a nivel de bit.

Garante inxección, ausencia de prefixos e isomorfismo estritamente ordenado; calquera concatenación de tupelas pode decodificarse de maneira única e reversible, sen delimitadores heurísticos nin conxecturas por truncamento.

## Características

- Mapeo totalmente ordenado de valores de ancho fixo: abrangue enteiros sen signo, enteiros con signo con inversión do bit de signo, flotantes IEEE-754 totalmente ordenados e valores booleanos; tamén ofrece variantes estritamente decrecentes mediante inversión a nivel de bit
- Codificación de bytes de lonxitude variable sen escape de ceros: en orde crecente, `0x00` escápase como `0x00 0xFF` e a secuencia remata con `0x00 0x00`; as entradas habituais sen bytes cero só incrementan o gasto en 2 bytes, mentres que en orde decrecente se emprega o complemento exacto a nivel de bit
- Límite superior de prefixo exacto: `prefix_end` e `bytes_prefix_bounds` calculan o límite superior mínimo e mutuamente excluínte; as entradas compostas integramente por `0xFF` devolven explicitamente `None` para evitar desbordamentos silenciosos
- Decodificación estritamente conforme: `KeyCursor` e o decodificador de bytes rexeitan truncamentos, escapes inválidos, valores booleanos inválidos e bytes residuais ao final
- Implementación sen ningún `unsafe`, compatible con entornos `no_std` con `alloc`

## Exemplo de uso

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Codificar unha tupela de versión dun obxecto composto: (etiqueta de dominio, número de cubo, clave do obxecto, marca temporal decrecente).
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

  // Calcular o intervalo de prefixo exacto e semiaberto, compatible coa eliminación de delimitadores e o salto durante o escaneo.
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

## Descrición da interface

- `KeyEncoder`: codificador encadeado de tupelas, compatible con variantes crecentes e decrecentes de tipos básicos, así como coa escritura de cadeas de bytes terminadas e prefixos non terminados
- `KeySink`: abstracción da saída do codificador; a implementación predeterminada usa `Vec<u8>`
- `KeyCursor`: decodificador secuencial sen copias; `finish` comprueba estritamente que non queden bytes residuais ao final
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes` e `decode_bytes_desc`: funcións independentes para codificar e decodificar campos de bytes
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key` e `bytes_prefix_bounds`: funcións para calcular límites superiores exactos de prefixos semiabertos, incrementar no lugar, obter o sucesor directo e determinar intervalos
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr` e `decode_*_desc_arr`: funcións de codificación e decodificación sen asignación para arrays fixos almacenados na pila
- `first_byte`, `first_zero`, `last_non_byte` e `invert_copy`: funcións auxiliares para o escaneo vectorizado de bytes e a inversión a nivel de bit
- `Error`: enumeración de erros de codificación e decodificación que implementa `Display` e `core::error::Error`
