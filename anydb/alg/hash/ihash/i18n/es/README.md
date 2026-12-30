# ihash

Biblioteca hash no criptográfica multiplataforma basada en la función de ronda AES, con salida extensible y cifrado de flujo direccionable.

En pruebas reales en 6 máquinas `x86_64` y `aarch64`, el throughput de slices de longitud completa ocupó el primer lugar entre los 16 algoritmos evaluados, y `HashMap` ocupó el primer lugar entre los algoritmos que pasaron la verificación de calidad, y además las variantes de 32 / 64 / 128 / 256 bits superaron sin fallos las 20 suites de pruebas estadísticas de calidad de [smhasher3](https://crates.io/crates/smhasher3) (uso no criptográfico, no ofrecen garantías de resistencia a colisiones criptográficas).

Los hash genéricos no criptográficos suelen enfrentar dos tipos de decisiones de ingeniería:

- Las implementaciones que solo buscan velocidad en tablas hash no garantizan resultados consistentes entre arquitecturas.
- Las implementaciones orientadas únicamente a conjuntos de instrucciones de hardware no pueden compilarse en WebAssembly ni en entornos sin extensiones AES.

`ihash` ofrece resúmenes consistentes con prefijos de 32 / 64 / 128 / 256 bits, flujos de claves de longitud arbitraria y un estado de tabla hash de 8 bytes.

La salida es idéntica bit a bit entre `x86_64`, `x86`, `aarch64`, el respaldo de T-table escalar integrado ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) y el vector de software puro de CPU ([fearless_simd](https://docs.rs/fearless_simd)); es compatible con `#![no_std]` y la exportación mediante ABI de C.

${ ./bench/overview.md }

## Uso

El código de ejemplo completo se encuentra en [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); comando de ejecución:

```bash
cargo run -p ihash --example basic --all-features
```

```rust
use std::hash::Hasher;

#[cfg(feature = "cpu")]
use ihash::cpu;
use ihash::{
  HashMap, HashMapExt, HashSet, HashSetExt, IHasher, Stream, hash_xof, hash32, hash64, hash128,
  hash256, seed,
};

fn main() {
  let msg = b"Hello World";

  // API predeterminada sin semilla (determinista y bit-exacta en x86_64, aarch64 y CPU pura).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // La API de semilla explícita se encuentra en `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Cifrado de flujo direccionable (clave predeterminada sin semilla o flujo de claves con semilla).
  let mut buf_li = *b"fast non-cryptographic stream cipher";
  let mut enc = seed::keystream(12345);
  enc.xor_keystream(&mut buf_li);
  let mut dec = seed::keystream(12345);
  dec.xor_keystream(&mut buf_li);
  println!("stream  = {}", String::from_utf8_lossy(&buf_li));
  let mut key_stream = Stream::new(msg);
  key_stream.xor_keystream(&mut buf_li[..8]);

  // Stateful Hasher and standard-style HashMap / HashSet.
  let mut hasher = IHasher::new();
  hasher.write(msg);
  hasher.write_u64(12345);
  println!("hasher  = 0x{:016x}", hasher.finish());

  let mut map: HashMap<&str, usize> = HashMap::new();
  map.insert("ihash", 1);
  let mut set: HashSet<&str> = HashSet::new();
  set.insert("ihash");
  println!(
    "map/set = {:?} / {}",
    map.get("ihash"),
    set.contains("ihash")
  );

  // Opcional: respaldo SIMD de solo CPU (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Configuración de compilación

Se recomienda habilitar las características AES por hardware y SIMD básicas en `.cargo/config.toml` en la raíz del proyecto o espacio de trabajo:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

¿Por qué es necesario activarlo?

- Rust compila por defecto solo según la línea base mínima de instrucciones comunes; sin `+aes`, el AES por hardware debe despacharse mediante una tabla de punteros a función en tiempo de ejecución, y el compilador no puede incorporarlo en línea al bucle de sondeo de `HashMap` ni a los puntos de llamada de claves cortas `<= 128 B`.
- Tras activarlo, `0..=128 B` puede incorporarse en línea directamente como instrucciones AES nativas entre crates; con `std` habilitado, `x86_64` para `> 128 B` sigue escalando automáticamente según la detección en tiempo de ejecución a `AVX + AES`, `AVX2 + VAES` o `AVX-512F + VAES`.
- Prevalencia del hardware: los `x86_64` desde Intel Westmere (2010) y AMD Bulldozer (2011) en adelante, así como los procesadores `aarch64` de servidores y escritorio/móvil convencionales, incorporan de forma nativa AES por hardware.
- Entornos sin AES por hardware: omita `rustflags` para usar automáticamente el respaldo escalar T-table integrado; `RISC-V` y `WebAssembly` no requieren configuración adicional. Si necesita aceleración con vectores software de CPU pura, habilite la característica `cpu` y llame a `ihash::cpu`.

## Interfaz

### Interfaz predeterminada sin semilla

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; al habilitar `std`, implementa `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, implementa `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (con `std`, semilla independiente aleatoria por hilo; con `no_std`, semilla de reserva `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (disponibles al habilitar `std` mediante `hashbrown`; admiten `new()` y `with_capacity(cap)`)

### Módulo de semilla explícita

Al pasar una semilla fija `u64`, llame a la función correspondiente bajo `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (derivado de `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (los dos últimos requieren `std`)

### Respaldo en software puro e interfaz C

- `ihash::cpu` (requiere la característica `cpu`): replica todas las funciones del módulo raíz, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (requiere `std`; comparte `HashMapExt` / `HashSetExt` del módulo raíz) y el submódulo `cpu::seed`; además, para funciones libres, `Stream`, `IHasher`, `IBuildHasher` y la construcción de colecciones con semilla, ofrece entradas `*_with_level`, `with_level` y `from_root_with_level` que especifican un `fearless_simd::Level`.
- `ihash::c` (requiere la característica `c`): exporta símbolos de ABI de C compatibles con el archivo de cabecera [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` y sus correspondientes puntos de entrada `*_seed`); para construir una biblioteca estática, ejecute `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Conmutadores de características

- `std` (habilitado por defecto): habilita `HashMap` / `HashSet`, el despacho de conjuntos de instrucciones en tiempo de ejecución, `std::io::Read` y una semilla aleatoria por hilo para las tablas hash. Al desactivarlo, se pasa a un entorno `#![no_std]`.
- `cpu`：habilita la implementación de respaldo puramente en software `ihash::cpu` con AES + SIMD。
- `c`：exporta los símbolos de la ABI C estable de `ihash::c`。

## Salida extensible y flujo direccionable

### Coherencia de prefijo y posicionamiento aleatorio

Los hashes tradicionales solo devuelven enteros de longitud fija; cuando se necesitan más bytes pseudoaleatorios, a menudo hay que añadir sal y recalcular. `ihash` amplía la salida a un flujo de bytes de longitud arbitraria:

- Prefijos idénticos bit a bit: `hash32`, `hash64`, `hash128` y `hash256` son idénticos bit a bit a los primeros 4, 8, 16 y 32 bytes de la salida de `hash_xof` y `Stream`, respectivamente; los resúmenes de varios anchos para una misma entrada pueden truncarse de una vez sin recalcular.
- Posicionamiento en tiempo constante: `Stream::seek(pos)` calcula directamente, por número de bloque, el flujo de claves o el descifrado XOR in situ en cualquier desplazamiento de bytes, sin generar secuencialmente los bytes anteriores.

### Casos de uso

- Derivar varios conjuntos de parámetros de un solo resumen: calcule `hash256` una vez o lea `hash_xof` y separe varios conjuntos de índices para filtros Bloom, tablas de pesos o vectores de inicialización.
- Ofuscación de flujo por fragmentos y lectura concurrente: varios hilos mantienen el mismo nodo raíz de 256 bits, hacen `seek` a sus respectivos desplazamientos y ejecutan `xor_keystream` en paralelo.
- Pruebas de carga deterministas y generación de corpus: genere por flujo cargas pseudoaleatorias reproducibles de nivel GB mediante `Stream`, sin necesidad de preasignar memoria en bloque.

`Stream` está orientado a escenarios de ofuscación de flujo no criptográfica de alta velocidad; cuando se requieran confidencialidad criptográfica y garantías contra ataques, debe usarse un conjunto criptográfico estándar.

## Comparativa de selección

Al elegir, además del rendimiento, es necesario evaluar el ancho de bits de la salida, la consistencia multiplataforma y el tamaño de la estructura.

### Ancho de salida y expansión por flujo

| Algoritmo | Anchura de salida (bits) | Salida extendida | Posicionamiento aleatorio de flujo de salida |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256      | Sí               | Sí                                           |
| gxhash    | 32 / 64 / 128            | No               | No                                           |
| lanehash  | 64 / 128                 | No               | No                                           |
| xxh3      | 64 / 128                 | No               | No                                           |
| foldhash  | 64                       | No               | No                                           |
| ahash     | 64                       | No               | No                                           |
| fxhash    | 32 / 64                  | No               | No                                           |

32 / 64 bits son adecuados para tablas hash en memoria y módulo de fragmentación; para direccionamiento por contenido persistente, deduplicación por bloques de contenido o cachés de miles de millones de objetos se recomienda usar 128 / 256 bits.

`ihash` recorta las rondas de la mitad superior mediante genéricos constantes en tiempo de compilación, por lo que las llamadas de resumen corto no tienen coste adicional de rondas.

### Consistencia entre plataformas y entorno de ejecución

| Algoritmo | Coherencia entre plataformas                           | Sin AES de hardware como respaldo | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Hardware / Software / Escalar                          | Sí                                | Sí           |
| gxhash    | Coherente entre hardware de la misma versión principal | Error de compilación              | Sí           |
| lanehash  | Coherencia entre plataformas                           | Sí                                | Sí           |
| xxh3      | Coherencia entre plataformas                           | Sí                                | Sí           |
| foldhash  | No garantizado                                         | Sí                                | Sí           |
| ahash     | No garantizado                                         | Sí                                | Sí           |
| fxhash    | No garantizado                                         | Sí                                | Sí           |

`foldhash`, `ahash` y `fxhash` están orientados a tablas hash en memoria de un solo proceso y no garantizan resúmenes iguales entre arquitecturas; la verificación de índices persistentes y la fragmentación de caché entre extremos requieren coherencia bit a bit entre plataformas.

### Tamaño del estado y sobrecarga de la tabla hash

A continuación, el tamaño de las estructuras de los funciones hash de flujo y del estado de semilla de tabla de cada biblioteca en objetivos de 64 bits (unidad: bytes; el estado de flujo de `ahash` con respaldo por software es de 32 bytes, y de 48 bytes con AES por hardware `x86_64` activado; en `xxh3` con semilla/clave personalizada, el constructor y el estado de flujo suben a 216 y 576 bytes respectivamente):

| Algoritmo | Estado en streaming | Estado de tabla de semillas |
| -------- | -------: | ---------: |
| ihash     |                   8 |                           8 |
| gxhash    |                  16 |                          16 |
| lanehash  |                  48 |                          24 |
| xxh3      |                 384 |                           0 |
| foldhash  |                  48 |                           8 |
| ahash     |                  32 |                          32 |
| fxhash    |                   8 |                           0 |
| std       |                  72 |                          16 |

`IBuildHasher` e `IHasher` ocupan solo 8 bytes, lo que reduce el uso de memoria de metadatos al mantener una gran cantidad de tablas pequeñas; además, la ruta caliente puede residir directamente en un único registro general de 64 bits.

${ ./bench/quality.md }

## Principios de diseño

`ihash` combina la difusión de la función de ronda AES de una sola instrucción de [gxhash](https://docs.rs/gxhash), las bandas paralelas multicanal de [lanehash](https://crates.io/crates/lanehash) y el plegado de estado en un solo registro de [foldhash](https://docs.rs/foldhash), garantizando que cada entrada de 16 bytes pase por al menos una transformación de estado AES.

En tiempo de compilación, a partir de una semilla maestra fija se generan mediante `SplitMix64` todas las constantes de ronda y las 16 claves iniciales multicanal, y se empaquetan en la tabla de constantes de solo lectura `TBL` alineada a 64 bytes; para la ruta rápida sin semilla, `TBL` preexpande `sv0 = F(fin_li[6])` y las claves con XOR previo `lane_sv0_li[i] = lane_li[i] ^ sv0`, evitando la expansión de semilla en cada llamada.

En lo que sigue, `F(x) = MixColumns(ShiftRows(SubBytes(x)))` denota la ronda AES completa sin clave, `FL(x) = ShiftRows(SubBytes(x))` denota la ronda final de AES omitiendo la mezcla de columnas, `+` denota la suma vectorial con desbordamiento de dos carriles de 64 bits `u64x2::wrapping_add`, y la clave de longitud difundida en cuatro columnas se denota como `lk = [len32; 4]` (cuando `> 2048 B`, los 32 bits altos se pliegan como `(len as u32) ^ ((len >> 32) as u32)`).

### Absorción por niveles

| Rango de longitud | Vías en paralelo | Estructura de absorción y mezcla                                                                                                                                                                                                                                                                                                                                                                                                  |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`        |                1 | `16 B` carga en bloque completo, `8..=15 B` doble de 8 B en cabecera y cola, `4..=7 B` doble de 4 B en cabecera y cola, `1..=3 B` muestreo `[0, len >> 1, len - 1]`, `0 B` vector cero; con semilla, primero se expande `sv = F([seed, seed] ^ c)`, se calcula `u = F(F(b ^ sv) ^ lk)`, y la salida feedforward es `lo = F(u) + u`                                                                                                |
| `17..=32 B`       |                2 | Absorción en paralelo de dos vías de 16 B en cabecera y cola, obteniendo `a = F(b0 ^ k0)` y `c = F(b1 ^ k1)`; la vía 0 primero mezcla `lk`, y tras una ronda de `F` se fusiona con la vía 1: `u = F(F(a ^ lk) ^ c)`, salida feedforward `lo = F(u) + u`                                                                                                                                                                           |
| `33..=64 B`       |                4 | Absorción en paralelo de cuatro vías de 32 B en cabecera y cola (`[ptr, ptr+16, end-32, end-16]`), obteniendo `l_i = F(b_i ^ key_i)`, entra en el finalizador asimétrico de 4 vías                                                                                                                                                                                                                                                |
| `65..=128 B`      |                4 | Primera ronda: absorción en cuatro vías de los primeros 64 B `head[0..4]`; segunda ronda: la vía `i` utiliza el slot simétrico `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) como entrada para absorber una ronda de `F`; cero rondas AES adicionales para eliminar la cancelación diferencial entre claves dispersas y bytes superpuestos                                                                                      |
| `129..=512 B`     |                4 | `129..=192 B` utiliza la ruta rápida de 3 franjas; el resto se absorbe por franjas de 64 B alternando orden ascendente e intercambio de semiancho `i ^ 2`; procesamiento del segmento final en `end - 128` y `end - 64` antes de fusionar                                                                                                                                                                                         |
| `513..=2048 B`    |                8 | Absorción con paso de 128 B y alternancia de semigrupos de 64 B; en el segmento final en `end - 128` se realiza intercambio de 32 B `i ^ 2`; fusionar a 4 vías siguiendo `p_i = F(A_i) ^ A_{i+4}` (`A_i` es el estado posterior a la absorción de cada vía)                                                                                                                                                                       |
| `> 2048 B`        |               16 | Absorción por franjas de 256 B alternando entre grupos (`lo`/`hi` intercambio de semigrupos) y orden ascendente, y siempre en orden de dirección ascendente; en `x86` / `x86_64`, en `> 32 KiB`, prebúsqueda de la caché L1 con antelación de 768..1152 B; en el segmento final `end - 256`, tras absorción con intercambio de grupos, plegado en dos niveles (`m_i = F(A_i) ^ A_{i+8}`, luego `p_i = F(m_i) ^ m_{i+4}`) a 4 vías |

### Finalización asimétrica y derivación de la mitad alta

El estado de 4 carriles `[l0, l1, l2, l3]` entra en el finalizador asimétrico para eliminar la eliminación lineal de columnas isomorfas y los discriminadores por truncamiento:

1. El carril 0 ejecuta la ronda final sin mezcla de columnas y se XOR con el carril 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64`, una sola instrucción `aese` omite `aesmc`; `x86`, una sola instrucción `aesenclast`).
2. El carril 1 pasa por una ronda `F`, luego se suma vectorialmente con el carril 3 en 64 bits y después se intercalan por bytes las mitades alta y baja: `q1 = zip_u8(F(l1) + l3)`, dispersando la alineación de columnas y la cancelación por XOR.
3. Combina ambas ramas y, mediante feed-forward aritmético de Davies-Meyer, emite los 128 bits bajos: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

La mitad alta de 256 bits `hi` se habilita bajo demanda mediante el genérico constante en tiempo de compilación `const HI: bool` (recorte sin coste en tiempo de compilación para `hash32` / `hash64` / `hash128`) y se deriva de `lo`, el estado de mezcla `mix` (la finalización de 4 carriles toma `q1`; `0..=16 B` toma `sv`; `17..=32 B` toma la salida del carril 1, `c`), la clave de longitud `lk` y las constantes de finalización mediante 3 rondas AES encadenadas: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Salida extensible y cifrado de flujo

`hash_xof` y `Stream` usan los 32 bytes de salida de `hash256` como nodo raíz `root`:

- Para el desplazamiento `0..32`, se copia directamente o se aplica XOR con el slice correspondiente de `root`, garantizando así la coherencia de prefijo bit a bit con `hash32` / `hash64` / `hash128` / `hash256`.
- A partir del byte 32, se ejecuta un AES-CTR simplificado de 3 rondas por bloques de 16 bytes: el número de bloque `blk = (pos - 32) / 16` construye el contador `(blk, blk.wrapping_mul(M_CTR))`; a partir de `root` y las constantes de flujo se derivan 3 conjuntos de claves de ronda `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, y tras 2 rondas de `F` y 1 ronda de `FL` se finaliza aplicando XOR con `rk0` a la salida.
- La ruta de hardware calcula en paralelo mediante 8 carriles de 128 bits (`aarch64` NEON / `x86_64` AES-NI), 4 carriles de 128 bits (`x86` de 32 bits) o 4 carriles de vector ancho (`VAES256` procesa 8 bloques por vez, `VAES512` procesa 16 bloques por vez), y admite directamente saltos a cualquier desplazamiento.

### Adaptación de hardware y respaldo software

- Fusión AES de doble semántica: en tiempo de compilación, `AesMode` distingue el orden de fusión del XOR entre `PreXor` (`aarch64`, macro-fusión nativa de `aese + aesmc` y T-table escalar) y `PostXor` (`x86` / `x86_64`, `aesenc` / `aesenclast` nativos); el bucle caliente no introduce instrucciones XOR adicionales.
- Inclusión en línea estática y despacho en tiempo de ejecución: con `std`, se despacha bajo demanda a `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` o T-table escalar; en `x86` / `x86_64`, al habilitar `+aes,+sse2` en tiempo de compilación, `0..=128 B` se incorpora en línea directamente y `> 128 B` sigue escalando automáticamente según la detección en tiempo de ejecución a un backend más ancho.
- Vector de software puro ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): para `<= 128 B`, utiliza una T-table escalar de 4×1 KiB alineada a 64 bytes ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); para `129..=2048 B`, emplea fragmentación en franjas de 4 u 8 vías; para `> 2048 B`, procesa en lotes de 32 grupos de doble franja, rotando in situ 4 fragmentos de estado de 64 B para avanzar 16 vías de estado y evitar desbordamiento de registros; para salidas en flujo de `>= 64 B`, ejecuta 3 rondas de SIMD CTR en paralelo con 4 bloques. La distribución sin compilación condicional de plataforma se basa en [fearless_simd](https://docs.rs/fearless_simd): los backends de tablas de consulta de bytes anchos (NEON `TBL4`, AVX-512, WASM) utilizan tablas S completas; AVX2 / SSE4.2 emplean tablas de consulta en torre sobre el cuerpo compuesto `GF((2^4)^2)`; si no hay reordenamiento de bytes por hardware, se retrocede automáticamente a la T-table escalar, con resultados idénticos bit a bit.

### Estado de la tabla hash y aislamiento de semillas

`IHasher` comprime el estado de flujo en un único `u64` de 8 bytes: las escrituras de enteros de longitud fija y slices de `0..=64 B` usan la ruta rápida de multiplicación plegada de 64×64->128 bits; las escrituras de slices `> 64 B` recurren a la ruta principal AES de 64 bits (la salida de 128 bits `finish_u128` realiza otra multiplicación plegada sobre el estado para generar los 64 bits altos).

Al habilitar `std`, `IBuildHasher::default()` ejecuta un avance de proporción áurea sin bloqueo en la ranura de semilla inicializada desde el `RandomState` local del hilo, y lo pliega para derivar una semilla independiente por tabla; de este modo resiste inundaciones de hash entre claves y entre tablas mientras mantiene un tamaño de estado de 8 bytes (véase [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs) para la prueba adversarial comparativa).

${ ./bench/detail.md }
