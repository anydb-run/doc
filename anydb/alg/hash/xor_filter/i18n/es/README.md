# xor_filter

Filtro Binary Fuse estático para la capa de filtrado de particiones SST de LSM.

Al escribir, las claves se convierten mediante hash en `u64` para construir la tabla; al leer, solo se responde “definitivamente no existe” o “podría existir”, sin falsos negativos. Con huellas de 8 bits y un millón de claves, ocupa aproximadamente 9 bits/key, con una tasa de falsos positivos de aproximadamente 0.4% y 3 accesos a memoria por consulta.

No depende de `std`, solo de `alloc`. El filtro no es autodescriptivo: el descriptor, el número de claves y la matriz de huellas lo componen en su totalidad; el número mágico, la cabecera, el orden de bytes y la suma de comprobación son responsabilidad de las ranuras de páginas SST externas. El lado de lectura puede tomar prestadas directamente las huellas del bloque en caché, sin necesidad de decodificar todo el filtro.

## Rendimiento

Un millón de claves, 100 000 consultas, Apple M2 Max, compilación en modo release. La tabla de velocidad expresa el rendimiento en millones de operaciones por segundo; cuanto mayor, mejor. En la tabla de memoria, cuanto menor, mejor. La ruta de prehash recibe los `u64` ya calculados por la capa superior; la ruta ihash key calcula el hash a partir de la clave original.

<!-- BENCH:BEGIN -->

![Comparación de rendimiento](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementación | Construcción M keys/s | Aciertos M query/s | Fallos M query/s |
| --- | ---: | ---: | ---: |
| xor_filter（prehash） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（vista de caché） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementación | bits/key | Tasa de falsos positivos | Memoria |
| --- | ---: | ---: | ---: |
| xor_filter（prehash） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Comparación de la aceleración vectorial multiplataforma

Prueba real en Apple M2 Max con `cargo +nightly bench -p xor_filter --bench simd` (262144 claves, 100000 consultas; los resultados de todas las rutas vectoriales y escalares son completamente idénticos):

- `FastLocalBloom` acierto: escalar 197.35 M consultas/s, vectorial 368.69 M consultas/s, por lotes 405.07 M consultas/s
- `FastLocalBloom` fallo: escalar 72.76 M consultas/s, vectorial 379.43 M consultas/s, por lotes 429.46 M consultas/s
- `Ribbon` 7 bits acierto: escalar 22.09 M consultas/s, vectorial 93.79 M consultas/s, por lotes 110.89 M consultas/s
- `Ribbon` 7 bits fallo: escalar 22.57 M consultas/s, vectorial 93.92 M consultas/s, por lotes 112.53 M consultas/s
- `Ribbon` 8 bits acierto: escalar 26.56 M consultas/s, vectorial 175.78 M consultas/s, por lotes 247.82 M consultas/s
- `Ribbon` 8 bits fallo: escalar 26.70 M consultas/s, vectorial 175.50 M consultas/s, por lotes 253.93 M consultas/s
- `Bf8` detección por lotes: acierto 1046.87 M consultas/s, fallo 982.24 M consultas/s

“Prehash” significa que la entrada ya es un `u64` de `ihash::hash64`; el filtro solo realiza una rotación de bits según seed y no vuelve a calcular el hash completo. Al compararlo con `xorf` y `xorfilter-rs`, hay que fijarse en esta fila: los tres solo miden el filtro en sí. “ihash key” incluye el coste de calcular el hash de cada clave y representa el tiempo total desde que los bytes de la clave original entran en el filtro.

La ruta de consulta realiza siempre 3 lecturas de huellas, 3 operaciones XOR y una comparación por clave, sin ramificaciones. Las consultas por lotes de 4 vías intercalan las 12 lecturas; cuando las particiones pequeñas están en L1, son aproximadamente un 10% más rápidas que las consultas individuales.

Durante la construcción, la matriz de huellas se inicializa a cero y las ranuras no asignadas permanecen en 0, lo que evita rellenar toda la matriz una vez más. Si la construcción falla, se reintenta como máximo 1000 veces; en cada intento solo se reinician la matriz de contadores, las marcas de ocupación de ranuras y la matriz de huellas, sin volver a asignar memoria.

Al construir particiones, 4K claves ocupan aproximadamente 11 bits/key, 32K claves unos 9.75 bits/key, 64K claves unos 9.5 bits/key y 1M claves unos 9.0 bits/key; el rendimiento de las consultas apenas cambia entre 4K y 64K. Para almacenamiento contiguo, se pueden usar 64K claves; para almacenamiento en ranuras de 4 KiB, conviene usar 32K claves. La ventana de sondeo de 3 KiB abarca como máximo 2 ranuras, mientras que con 64K siempre abarca 2.

Los objetos de comparación son [xorf 0.13](https://crates.io/crates/xorf) y [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 y `xorfilter-rs` usan el mismo nombre de biblioteca, y `fusefilter` 0.1.0 no se puede compilar con la versión nightly actual, por lo que ninguno de los dos se incluyó en las pruebas comparativas automáticas.

`./bench.sh` ejecuta Criterion, lee `target/criterion`, genera SVG y sustituye las tablas y las imágenes de arriba. Si falla la subida, conserva el archivo local `i18n/zh/bench.svg`.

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

Una misma clave debe utilizar la misma función hash al escribir y al consultar. La interfaz de claves siempre usa `ihash::hash64`. Si la capa superior ya ha calculado este hash, se debe reutilizar mediante la interfaz de prehash para evitar calcularlo una segunda vez.

## Interfaz

### Construcción

- `Bf8::from_keys(&keys)`: acepta claves originales e internamente calcula su hash con `ihash::hash64`, las ordena y elimina duplicados.
- `Bf8::try_from_hashes(&hash_li)`: acepta hashes en cualquier orden, los ordena y elimina duplicados internamente; resulta adecuado cuando la capa superior ya ha calculado los hashes.
- `Bf8::from_sorted_hashes(&hashes)`: exige un orden estrictamente creciente, evita ordenar y copiar, y resulta adecuado para hashes ya ordenados durante la fase de construcción del SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: reconstruye un filtro owned a partir del descriptor y las huellas propiedad del llamador. Este debe validar primero el crc32 y la longitud de la capa externa.
- `Scratch::with_capacity(key_n)` reserva espacio de trabajo reutilizable. `from_keys_with`, `try_from_hashes_with` y `from_sorted_hashes_with` reutilizan el mismo espacio de trabajo y evitan asignar repetidamente las matrices de peeling para cada partición. El espacio de trabajo no se serializa; las matrices usadas solo para la construcción ocupan unos 26 B/key, o unos 34 B/key incluido el búfer de hashes.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (o `with_key_count_and_bits`): constructor de filtros de Bloom en bloques alineados a 64 bytes, orientado a construcciones de una sola pasada y en flujo; `push_hash` establece los bits directamente sin almacenar en caché el conjunto completo de hashes, y `finish()` devuelve `None` cuando no hay entradas. Se puede usar `byte_len_for_keys` para estimar por adelantado los bytes que se asignarán.

### Consulta

- `contains(hash)`: consulta un `u64` al que ya se le ha calculado el hash y no vuelve a calcularlo.
- `contains_key(key)`: consulta una clave original y calcula su hash internamente con `ihash::hash64`.
- `contains_keys(keys, out)`: consulta claves originales por lotes, calcula el hash de cada clave una sola vez y usa un entrelazado de 4 vías.
- `contains_batch(hashes, out)`: consulta valores prehasheados por lotes y escribe los resultados en `out`.
- `contains_batch_vec(hashes)`: consulta valores prehasheados por lotes y devuelve un `Vec<bool>` recién asignado.

Las interfaces por lotes solo procesan el prefijo común de `keys` y `out`; las entradas sobrantes conservan su valor original.

### Préstamos y reconstrucción

- `as_ref()`: toma prestado el filtro sin copias.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: reconstruye una vista a partir del descriptor y del slice de huellas del bloque en caché; solo valida el diseño y la longitud.
- `Filter::from_parts` recibe un `Vec`, mientras que `Ref::from_parts` recibe un slice; el primero es propietario de las huellas y el segundo las toma prestadas.
- `desc()` devuelve `Desc` y `fingerprint_li()` devuelve la matriz de huellas original.

`Bf8`, `Bf16`, `Bf32` y `Bf64` son alias para los cuatro anchos de huella. De forma predeterminada se usa `Bf8`; cuando se necesita una tasa de falsos positivos menor, se usa `Bf16`, con unos 18 bits/key y una tasa de falsos positivos de aproximadamente 0.0015%.

### Sondeo por ranuras

La matriz de huellas de un SST puede almacenarse en ranuras raw de 4 KiB no contiguas. En ese caso, no se construye un `Ref`, sino que se sondea directamente con `Desc`:

- `Desc::probe::<T>(hash)` devuelve `Probe { fingerprint, index_li }`; los tres índices se encuentran en tres segmentos consecutivos y la ventana es `3 * seg_len`.
- La capa de almacenamiento usa `index * size_of::<T>()` para calcular el desplazamiento en bytes y lo divide por `slot_bytes` para obtener el número de ranura y el desplazamiento dentro de ella. Solo carga las ranuras que cubren la ventana (con 32K, normalmente de 1 a 2; con 64K, como máximo 3) y, tras validar el crc de las ranuras, lee las tres huellas y aplica XOR.
- `Desc::fingerprint_len()` devuelve el número total de huellas, que se usa para validar la cobertura de las ranuras.

Con Bf8, una partición de 32K claves tiene un `seg_len` de 1024 y una ventana de 3 KiB, que abarca como máximo 2 ranuras de 4 KiB; una partición de 64K claves tiene una ventana de 6 KiB y siempre abarca 2 ranuras (con Bf16, la ventana es de 12 KiB y abarca 3 ranuras).

### Metadatos

- `len()`: número de hashes insertados.
- `is_empty()`: indica si el filtro está vacío.
- `bits_per_key()`: número de bits de huella ocupados por clave.
- `bytes()`: número de bytes de la matriz de huellas, sin incluir la cabecera ni la suma de comprobación externas.

## Formato expuesto

El filtro no escribe cabecera ni número mágico. Las ranuras de páginas SST externas gestionan kind, el número de partición, la longitud y crc32, por lo que las mismas huellas pueden colocarse en una página SST, en caché o en mmap sin volver a decodificarlas.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: número de hashes insertados
- Matriz de huellas: `seg_count_len + 2 * seg_len` elementos, con un ancho de 8, 16, 32 o 64 bits
- Orden de bytes e integridad: los determina la capa externa; la escritura y la lectura deben coincidir

La longitud de la matriz de huellas queda determinada unívocamente por el descriptor. `seg_len` es una potencia de 2 no menor que 4, con un máximo de 1048576; `seg_count_len` es un múltiplo entero de `seg_len`.

En un filtro vacío, `n` es 0 y la matriz de huellas está vacía, pero aún se pueden realizar consultas.

## Fallos de construcción y daños

La construcción de Binary Fuse puede fallar con entradas extremas y devuelve `Error::BuildFailed`, sin provocar un pánico. Si falla la construcción de una partición, esta se divide por la mitad y se reconstruye; si vuelve a fallar, no se crea un filtro para esa partición y la ruta de lectura consulta directamente la página de datos. No se recurre a Bloom.

La validación del diseño no permite detectar daños en el contenido de las huellas. El lado de lectura debe validar primero el crc32 externo y después llamar a `Ref::from_parts`; omitir la validación puede hacer que claves existentes se clasifiquen erróneamente como inexistentes. Un diseño incoherente devuelve `Error::InvalidLayout` o `Error::LengthMismatch`.

La implementación depende de [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) e [ihash](https://crates.io/crates/ihash), todos compatibles con `no_std`. Cuando se activa la característica `std`, `FastLocalBloom`, `FastBloom` y `Ribbon` habilitan automáticamente la aceleración vectorial multiplataforma mediante `fearless_simd`; si no se activa, vuelven a la implementación escalar.
