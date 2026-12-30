# xor_filter

Filtro Binary Fuse estático, para a capa de filtrado de partición SST do LSM.

Na escritura, as claves cónsanase a `u64` para construir a táboa; na lectura só se responde «non existe» ou «podería existir», sen falsos negativos. Os fingerprints de 8 bits con 1 millón de claves custan uns 9 bits/clave, cunha taxa de falsos positivos de ~0,4 % e 3 accesos á memoria por consulta.

Non depende de `std`, só usa `alloc`. O filtro non se auto-descrive: o descriptor, o número de claves e o array de fingerprints constitúen todo o contido; a muxe, a cabeceira, a orde de bytes e a suma de comprobación compétenlle á folla SST exterior. A parte de lectura pode usar por referencia os fingerprints dun bloque de caché, sen decodificar o filtro completo.

## Rendemento

1 millón de claves, 100 000 consultas, Apple M2 Max, compilación release. A táboa de velocidade exprésase en throughput, en millóns de operacións por segundo, canto maior mellor; a táboa de memoria segue sendo canto menor mellor. A ruta de pre-hash recibe o `u64` xa calculado pola capa superior; a ruta de chave ihash comeza a hash desde a clave orixinal.

<!-- BENCH:BEGIN -->

![Comparación de rendemento](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementación | Construción M keys/s | Acerto M query/s | Sen acerto M query/s |
| --- | ---: | ---: | ---: |
| xor_filter (pre-hash) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (vista de caché) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementación | bits/clave | Taxa de falsos positivos | Memoria |
| --- | ---: | ---: | ---: |
| xor_filter (pre-hash) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Comparación da aceleración vectorial entre plataformas

Medicións realizadas con `cargo +nightly bench -p xor_filter --bench simd` nun Apple M2 Max (262144 claves, 100 000 consultas; todos os resultados das vías vectoriais e escalares son idénticos):

- `FastLocalBloom` acerto: escalar 197.35 M query/s, vectorial 368.69 M query/s, por lotes 405.07 M query/s
- `FastLocalBloom` fallo: escalar 72.76 M query/s, vectorial 379.43 M query/s, por lotes 429.46 M query/s
- `Ribbon` 7 bits acerto: escalar 22.09 M query/s, vectorial 93.79 M query/s, por lotes 110.89 M query/s
- `Ribbon` 7 bits fallo: escalar 22.57 M query/s, vectorial 93.92 M query/s, por lotes 112.53 M query/s
- `Ribbon` 8 bits acerto: escalar 26.56 M query/s, vectorial 175.78 M query/s, por lotes 247.82 M query/s
- `Ribbon` 8 bits fallo: escalar 26.70 M query/s, vectorial 175.50 M query/s, por lotes 253.93 M query/s
- `Bf8` sondeamento por lotes: acerto 1046.87 M query/s, fallo 982.24 M query/s

«Pre-hash» indica que a entrada xa é o `u64` de `ihash::hash64`; o filtro só fai unha rotación de bits segundo a semente, sen calcular o hash completo. Ao comparar con `xorf` e `xorfilter-rs`, mírese esta fila: os tres só miden o filtro en si. «Ihash key» inclúe o custo do hash de cada clave e representa o tempo de punta a punta desde os bytes da clave orixinal ata o filtro.

A ruta de consulta fai exactamente 3 lecturas de fingerprint, 3 XOR e 1 comparación por clave, sen ramas. A consulta en lote de 4 vías dispón as 12 lecturas de forma entrelazada; nas particións pequenas que caben en L1, resulta ~10 % máis rápida que a consulta individual.

Na construción, o array de fingerprints inicalízase a cero; as celdas non asignadas manteñen 0, aforando unha pasada de recheo do array completo. Os reintentos por fallo de construción limitánsen a 1000; en cada intento só se reinician o array de contadores, os marcadores de ocupación de celdas e o array de fingerprints, sen reallocar.

Na construción de particións: 4K de claves → ~11 bits/clave; 32K → ~9,75 bits/clave; 64K → ~9,5 bits/clave; 1M → ~9,0 bits/clave; o throughput de consulta entre 4K e 64K é case constante. En almacenamento continuo pódense usar 64K de claves; en celdas de 4 KiB, 32K de claves, cunha xanela de sondeo de 3 KiB que atravesa como máximo 2 celdas; 64K sempre atravesa 2 celdas.

Os obxectos de comparación son [xorf 0.13](https://crates.io/crates/xorf) e [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 e `xorfilter-rs` usan o mesmo nome de biblioteca; `fusefilter` 0.1.0 non compila no nightly actual, polo que ambos quedan excluídos das probas automáticas.

`./bench.sh` executa Criterion, le `target/criterion`, xera o SVG e substitúe as táboas e imaxes de arriba. Se a subida falla, consérvase o ficheiro local `i18n/zh/bench.svg`.

## Uso

```rust
use xor_filter::{Bf8, Bf8Ref};

fn main() -> Result<(), xor_filter::Error> {
  let keys: [&[u8]; 4] = [b"alpha", b"beta", b"gamma", b"delta"];
  let filter = Bf8::from_keys(&keys)?;

  assert!(filter.contains_key(b"beta"));
  assert!(!filter.contains_key(b"epsilon"));

  // A cached block rebuilds a view from its descriptor and fingerprint bytes.
  let desc = filter.desc();
  let cached = Bf8Ref::from_parts(
    filter.len() as u32,
    desc.seed,
    desc.seg_len,
    desc.seg_count_len,
    filter.fingerprint_li(),
  )?;
  assert!(cached.contains_key(b"beta"));

  // Batch queries amortize the three memory accesses of each lookup.
  let mut present = vec![false; 2];
  let probes: [&[u8]; 2] = [b"alpha", b"epsilon"];
  filter.contains_keys(&probes, &mut present);
  assert_eq!(present, [true, false]);

  println!(
    "filter uses {} bytes for {} hashes",
    filter.bytes(),
    filter.len()
  );
  Ok(())
}
```

A mesma clave debe usar o mesmo hash tanto na escritura como na consulta. A interface de claves fíxase en `ihash::hash64`. Se a capa superior xa calculou ese hash, emprégase a interface de pre-hash para reutilizalo e evitar un segundo hash.

## Interface

### Construción

- `Bf8::from_keys(&keys)`: acepta claves orixinais; internamente aplica `ihash::hash64`, ordena e elimina duplicados.
- `Bf8::try_from_hashes(&hash_li)`: acepta hashes en calquera orde; internamente ordena e elimina duplicados, axeitado cando a capa superior xa ten os hashes calculados.
- `Bf8::from_sorted_hashes(&hashes)`: require estritamente crecente; aforra a ordenación e a copia, axeitado para hashes xa ordenados na fase de construción SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: reconstrúe un filtro owned a partir do descriptor e dos fingerprints posuídos polo chamador. O chamador debe comprobar antes o crc32 exterior e a lonxitude.
- `Scratch::with_capacity(key_n)` reserva espazo provisional reutilizable. `from_keys_with`, `try_from_hashes_with` e `from_sorted_hashes_with` reutilizan ese mesmo espazo provisional para evitar reallocar o array de peeling por partición. O espazo provisional non se serializa; os arrays de construción puros custan ~26 B/clave e co buffer de hash ~34 B/clave.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (ou `with_key_count_and_bits`): constructor dun filtro de Bloom por bloques, alineado a 64 bytes, dirixido a construción en fluxo nunha única pasada; chamar `push_hash` posiciona os bits directamente sen almacenar un array completo de hashes, `finish()` devolve `None` cun input baleiro, e pódese usar `byte_len_for_keys` para estimar con antelación o número de bytes a asignar.

### Consulta

- `contains(hash)`: consulta un `u64` xa hasheado; non se volta a hashar.
- `contains_key(key)`: consulta a clave orixinal; internamente aplícase `ihash::hash64`.
- `contains_keys(keys, out)`: consulta en lote claves orixinais; cada clave só se hasha unha vez, en 4 vías entrelazadas.
- `contains_batch(hashes, out)`: consulta en lote valores de pre-hash; os resultados escríbense en `out`.
- `contains_batch_vec(hashes)`: consulta en lote valores de pre-hash; devolve un `Vec<bool>` de novo.

As interfaces de lote só procesan o prefixo común de `keys` e `out`; as entradas excedentes manteñen o seu valor orixinal.

### Préstamo e reconstrución

- `as_ref()`: usa o filtro por referencia sen copia.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: reconstrúe unha vista a partir do descriptor e da sección de fingerprints nun bloque de caché; só se valida o layout e a lonxitude.
- `Filter::from_parts` recibe un `Vec`; `Ref::from_parts` recibe unha sección; o primeiro posúe os fingerprints, o segundo fai referencia a eles.
- `desc()` devolve `Desc`; `fingerprint_li()` devolve o array de fingerprints orixinal.

`Bf8`, `Bf16`, `Bf32` e `Bf64` son aliños de catro anchuras de fingerprint. Por defecto úsase `Bf8`; para unha taxa de falsos positivos inferior, `Bf16`, ~18 bits/clave, taxa de ~0,0015 %.

### Sondeo por celdas

O array de fingerprints dun SST pode gardarse en celdas 4 KiB non contiguas. Neste caso non se constrúe un `Ref`; sobese a dereito con `Desc`:

- `Desc::probe::<T>(hash)` devolve `Probe { fingerprint, index_li }`; os tres índices caen en tres segmentacións consecutivas, cunha xanela de `3 * seg_len`.
- A capa de almacenamento usa `index * size_of::<T>()` para converter a desprazamento en bytes e, dividindo por `slot_bytes`, obtén o número de celda e o desprazamento dentro da celda. Só se cargan as celdas que cubren a xanela (32K: xeralmente 1 ou 2; 64K: como máximo 3); despois de verificar o crc da celda, léense os tres fingerprints e aplícase o XOR.
- `Desc::fingerprint_len()` devolve o total de fingerprints, para verificar o alcance de cubrimiento das celdas.

En Bf8, unha partición de 32K de claves ten `seg_len` = 1024, xanela de 3 KiB, como máximo 2 celdas de 4 KiB; unha partición de 64K ten xanela de 6 KiB e sempre atravesa 2 celdas (en Bf16, xanela de 12 KiB, 3 celdas).

### Metadatos

- `len()`: número de hashes inseridos.
- `is_empty()`: se o filtro está baleiro.
- `bits_per_key()`: bits de fingerprint por clave.
- `bytes()`: número de bytes do array de fingerprints, sen contar a cabeceira exterior e a suma de comprobación.

## Formato exposto

O filtro non escribe cabeceira nin muxe. A folla SST exterior é a que xestiona o tipo, o número de partición, a lonxitude e o crc32; así, o mesmo conxunto de fingerprints pode colarse nunha páxina SST, nunha caché ou nun mmap, sen ter que decodificalo de novo.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: número de hashes inseridos
- Array de fingerprints: `seg_count_len + 2 * seg_len` elementos, de anchura 8, 16, 32 ou 64 bits
- Orde de bytes e integridade: defínena a capa exterior; a escritura e a lectura deben coincidir.

A lonxitude do array de fingerprints determínase de forma única polo descriptor. `seg_len` é unha potencia de 2 non inferior a 4, con un máximo de 1048576; `seg_count_len` é un múltiplo enteiro de `seg_len`.

Nun filtro baleiro, `n` é 0 e o array de fingerprints está baleiro, pero aínda se poden realizar consultas.

## Fallos de construción e corrompemento

A construción de Binary Fuse pode fallar con entradas extremas; devolve `Error::BuildFailed` e non fai panic. Se falla a construción dunha partición, divídese ao medio e reconstrúese; se aínda falla, esa partición non ten filtro e a ruta de lectura consulta directamente as páxinas de datos. Non se reemite a Bloom.

O corrompemento do contido dos fingerprints non se pode detectar só coa validación do layout. A parte de lectura debe comprobar primeiro o crc32 exterior e despois chamar a `Ref::from_parts`; saltar a validación pode xulgar unha clave existente como inexistente. Unha incoherencia de layout devolve `Error::InvalidLayout` ou `Error::LengthMismatch`.

A implementación depende de [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) e [ihash](https://crates.io/crates/ihash), todos compatibles con `no_std`. Cando se activa a característica `std`, `FastLocalBloom`, `FastBloom` e `Ribbon` activan automaticamente a aceleración vectorial entre plataformas a través de `fearless_simd`; cando non se activa, cae na implementación escalar.
