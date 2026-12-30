# ihash

Biblioteca de hash non criptográfica transplataforma baseada na función de rolda AES, con soporte para saída estendida e cifrado de fluxo enderezable.

En 6 equipos `x86_64` e `aarch64` probados en condicións reais, o throughput de corte a lonxitude total ocupa o primeiro posto entre os 16 algoritmos a proba, `HashMap` ocupa o primeiro posto entre os algoritmos que superan a inspección de calidade, e os 32 / 64 / 128 / 256 bits superan todos con cero fallos as 20 suites de probas estatísticas de calidade de [smhasher3](https://crates.io/crates/smhasher3) (uso non criptográfico; non ofrece garantía de resistencia criptográfica a colisións).

Os hash non criptográficos de propósito xeral enfrontan-se a dous tipos de compromisos de enxeñaría:

- Implementacións que só buscan a velocidade da táboa de hash, sen garantir resultados coherentes entre arquitecturas.
- Implementacións dirixidas só a conxuntos de instrucións de hardware, que non poden compilarse en WebAssembly nin en entornos sen extensións AES.

`ihash` ofrece resúmens consistentes de prefixo de 32 / 64 / 128 / 256 bits, fluxos de claves de longitud arbitraria e un estado de táboa hash de 8 bytes.

O resultado é idéntico bit a bit entre `x86_64`, `x86`, `aarch64`, o recurso T-table escalar integrado de recuncho ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) e o vector de software puramente por CPU ([fearless_simd](https://docs.rs/fearless_simd)); admite `#![no_std]` e a exportación de C ABI.

${ ./bench/overview.md }

## Uso

O código de exemplo completo está en [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); comando de execución:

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

  // Seedless default API (deterministic & bit-exact across x86_64, aarch64, and pure CPU).
  println!("hash32  = 0x{:08x}", hash32(msg));
  println!("hash64  = 0x{:016x}", hash64(msg));
  println!("hash128 = 0x{:032x}", hash128(msg));
  println!("hash256 = {:02x?}", &hash256(msg)[..8]);

  // Extendable-output hash (XOF).
  let mut xof_li = [0u8; 64];
  hash_xof(msg, &mut xof_li);
  println!("xof[..8]= {:02x?}", &xof_li[..8]);

  // A API de semente explícita está en `ihash::seed`.
  println!("seed64  = 0x{:016x}", seed::hash64(msg, 42));

  // Seekable stream cipher (default unseeded key or seeded keystream).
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

  // Optional pure-CPU SIMD fallback (feature = "cpu").
  #[cfg(feature = "cpu")]
  println!("cpu64   = 0x{:016x}", cpu::hash64(msg));
}
```

### Configuración de compilación

Recoméndase activar as características AES de hardware e SIMD básica no `.cargo/config.toml` da raíz do proxecto ou do espazo de traballo:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Por que é necesario activalo?

- Rust, por defecto, só compila coa base mínima común de instrucións; sen `+aes`, o AES por hardware require despacho mediante unha táboa de punteros a funcións en tempo de execución, e o compilador non pode inliarno nos bucles de sonda de `HashMap` nin nos puntos de chamada de chaves curtas `<= 128 B`.
- Ao activalo, `0..=128 B` pode inliarse directamente a través de crates como instrucións AES nativas; coa `std` activa, `x86_64` para `> 128 B` segue a autoactualizarse por detección en tempo de execución a `AVX + AES`, `AVX2 + VAES` ou `AVX-512F + VAES`.
- Penetración do hardware: Intel Westmere (2010), AMD Bulldozer (2011) e posteriores `x86_64`, así como os procesadores `aarch64` principais en servidores e escritorio/móbil, incorporan AES por hardware de xeito nativo.
- Entornos sen AES por hardware: basta con omitir `rustflags` para que use automaticamente o respaldo integrado de T-tabla escalar; `RISC-V` e `WebAssembly` non requiren configuración adicional; se se precisa aceleración por vectores de software puramente por CPU, pode activarse a característica `cpu` e chamar a `ihash::cpu`.

## Interface

### Interface predeterminada sen semente

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; co `std` activado implementa `std::io::Read`
- `IHasher`: `new()`, `finish_u128()`, implementa `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (baixo `std` unha semente aleatoria e independente por fío; baixo `no_std` cae á semente `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (cando se activa `std`, basados en `hashbrown`, admiten `new()` e `with_capacity(cap)`)

### Módulo de semente explícita

Cando se pasa unha semente `u64` fixa, chámanse as funcións correspondentes de `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (derivado de `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (as dúas últimas requiren `std`)

### Alternativa puramente software e interface C

- `ihash::cpu` (require a característica `cpu`): reflicha todas as funcións do módulo raíz, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (require `std`, comparte `HashMapExt` / `HashSetExt` do módulo raíz) e o submódulo `cpu::seed`, e proporciona puntos de entrada `*_with_level`, `with_level` e `from_root_with_level` que especifican `fearless_simd::Level` para funcións libres, `Stream`, `IHasher`, `IBuildHasher` e a construción de conxuntos con semente.
- `ihash::c` (require a característica `c`): exporta símbolos C ABI consistentes co ficheiro de cabeceira [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` e as correspondentes entradas `*_seed`); pódese executar `cargo rustc -p ihash --release --features c --crate-type staticlib` para construír unha biblioteca estática.

## Opcións de características

- `std` (activada por defecto): activa `HashMap` / `HashSet`, o despacho do conxunto de instrucións en tempo de execución, `std::io::Read` e a semente aleatoria de táboas de hash por fío. Ao desactivala, opera nun entorno `#![no_std]`.
- `cpu`: activa a implementación de reserva de AES + SIMD puramente software en `ihash::cpu`.
- `c`: exporta os símbolos estables de C ABI de `ihash::c`.

## Saída extensible e fluxo dirixible

### Consistencia de prefixo e posicionamento aleatorio

O hash tradicional só devolve enteiros de lonxitude fixa; cando se necesitan máis bytes pseudoaleatorios adoita haber que recalcular con sal. `ihash` estende a saída a un fluxo de bytes de calquera lonxitude:

- Prefixo igual bit a bit: `hash32`, `hash64`, `hash128` e `hash256` son equivalentes bit a bit aos 4, 8, 16 e 32 primeiros bytes de `hash_xof` e da saída de `Stream`, polo que os resumos de varios anchos dun mesmo input poden extraerse nunha soa vez sen recalcular.
- Posicionamento en tempo constante: `Stream::seek(pos)` calcula directamente o fluxo de clave para calquera desprazamento de bytes ou o descifrado por XOR in situ mediante o número de bloque, sen necesidade de xerar secuencialmente os bytes previos.

### Escenarios de uso

- Derivación de varios conxuntos de parámetros dun resumo: calcular `hash256` ou ler `hash_xof` unha soa vez e extraer múltiples conxuntos de índices de filtro de Bloom, táboas de pesos ou vectores de inicialización.
- Ofuscación de fluxo por fragmentos e lectura concurrente: varios fíos seguen o mesmo nodo raiz de 256 bits `seek` ata os seus offsets e executan `xor_keystream` en paralelo.
- Probas de estrés deterministas e xeración de corpus: xerar mediante `Stream` en fluxo carga pseudoaleatoria reproducible a escala de GB, sen necesidade de preasignar memoria en bloques completos.

`Stream` está dirixido a escenarios de ofuscación de fluxo de alta velocidade non criptográfica; cando se requiren garantías de confidencialidade criptográfica e resistencia a ataques, debe empregarse un conxunto criptográfico estándar.

## Comparativa de elección

Ademais da rendemento, na escolla hai que avaliar o ancho de bits da saída, a consistencia entre plataformas e o tamaño da estrutura.

### Largura de saída e extensión en fluxo

| Algoritmo | Ancho de saída      | Saída expandida | Localización aleatoria do fluxo de saída |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256 | Soportado       | Soportado                                |
| gxhash    | 32 / 64 / 128       | Non soportado   | Non soportado                            |
| lanehash  | 64 / 128            | Non soportado   | Non soportado                            |
| xxh3      | 64 / 128            | Non soportado   | Non soportado                            |
| foldhash  | 64                  | Non soportado   | Non soportado                            |
| ahash     | 64                  | Non soportado   | Non soportado                            |
| fxhash    | 32 / 64             | Non soportado   | Non soportado                            |

Os 32 / 64 bits son adecuados para táboas de hash en memoria e aritmética modular por fragmentos; para endereamento por contido persistente, deduplicación por bloques de contido ou cachés de obxectos a escala de miles de millóns, recoméndanse os 128 / 256 bits.

`ihash` poda as roldas da metade superior mediante xenericos de constante en tempo de compilación; as chamadas a resumos curtos teñen cero sobrecoste de roldas adicionais.

### Consistencia multiplataforma e contorno de execución

| Algoritmo | Coherente entre plataformas                         | Sen respaldo de AES en hardware | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Hardware / implementación en software / escalar     | Soportado                       | Soportado    |
| gxhash    | Coherente entre hardware da mesma versión principal | Fallo na compilación            | Soportado    |
| lanehash  | Coherente entre plataformas                         | Soportado                       | Soportado    |
| xxh3      | Coherente entre plataformas                         | Soportado                       | Soportado    |
| foldhash  | Non garantido                                       | Soportado                       | Soportado    |
| ahash     | Non garantido                                       | Soportado                       | Soportado    |
| fxhash    | Non garantido                                       | Soportado                       | Soportado    |

`foldhash`, `ahash` e `fxhash` están dirixidos a táboas de hash en memoria dun só proceso e non garanten a igualdade de resumos entre arquitecturas; a validación de índices persistentes e a fragmentación de caché entre dispositivos requiren consistencia bit a bit transplataforma.

### Tamaño do estado e custo da táboa hash

A continuación amósase o tamaño das estruturas dos hashers de fluxo e dos estados de semente de táboa de cada biblioteca en obxectivos de 64 bits (en bytes; o estado de fluxo de `ahash` é de 32 bytes co fallback por software e de 48 bytes co AES por hardware `x86_64` activado; en `xxh3` con semente/clave personalizada, o construtor e o estado de fluxo soben a 216 e 576 bytes respectivamente):

| Algoritmo | Estado de fluxo | Estado da semente da táboa |
| -------- | -------: | ---------: |
| ihash     |               8 |                          8 |
| gxhash    |              16 |                         16 |
| lanehash  |              48 |                         24 |
| xxh3      |             384 |                          0 |
| foldhash  |              48 |                          8 |
| ahash     |              32 |                         32 |
| fxhash    |               8 |                          0 |
| std       |              72 |                         16 |

`IBuildHasher` e `IHasher` ocupan só 8 bytes cada un; ao manter un gran número de táboas pequenas, o uso de memoria para metadatos é menor, e o camiño quente pode conservarse directamente nun só rexistro xeral de 64 bits.

${ ./bench/quality.md }

## Principios de deseño

`ihash` combina a difusión da función de rolda AES de instrución única de [gxhash](https://docs.rs/gxhash), as franxas paralelas multivía de [lanehash](https://crates.io/crates/lanehash) e o plegado de estado en rexistro único de [foldhash](https://docs.rs/foldhash), garantindo que cada 16 bytes de entrada atravesan polo menos unha rolda de transformación de estado AES.

En tempo de compilación, unha semente principal fixa xera mediante `SplitMix64` todas as constantes de rolda e as 16 claves iniciais, empaquetadas nunha táboa de constantes de só lectura `TBL` aliñada a 64 bytes; para o camiño rápido sen semente, `TBL` pré-despraza `sv0 = F(fin_li[6])` e a chave pré-XOR `lane_sv0_li[i] = lane_li[i] ^ sv0`, evitando o desenvolvemento da semente en cada chamada.

No texto seguinte, `F(x) = MixColumns(ShiftRows(SubBytes(x)))` representa unha rolda AES completa sen chave, `FL(x) = ShiftRows(SubBytes(x))` representa a última rolda AES sen mestura de columnas, `+` representa a suma vectorial con rebobinado de dous canles de 64 bits `u64x2::wrapping_add`, e a chave de lonxitude en catro columnas de difusión denótase como `lk = [len32; 4]` (para `> 2048 B` os 32 bits altos pleganse a `(len as u32) ^ ((len >> 32) as u32)`).

### Absorción por niveis

| Tramo de lonxitude | Número de vías paralelas | Estrutura de absorción e mestura                                                                                                                                                                                                                                                                                                                                                                                                            |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`         |                        1 | Carga de bloque completo de `16 B`, dobre de 8B no inicio e no final para `8..=15 B`, dobre de 4B no inicio e no final para `4..=7 B`, amostrado `[0, len >> 1, len - 1]` para `1..=3 B`, toma do vector cero para `0 B`; con semente, desenvolve primeiro `sv = F([seed, seed] ^ c)`, calcula `u = F(F(b ^ sv) ^ lk)` e, logo, saída por alimentación dianteira `lo = F(u) + u`                                                            |
| `17..=32 B`        |                        2 | Absorción paralela de 16B no inicio e no final por dúas vías para obter `a = F(b0 ^ k0)` e `c = F(b1 ^ k1)`, a vía 0 mestura primeiro con `lk` e, tras unha ronda de `F`, combínase coa vía 1: `u = F(F(a ^ lk) ^ c)`, saída por alimentación dianteira `lo = F(u) + u`                                                                                                                                                                     |
| `33..=64 B`        |                        4 | Absorción paralela por catro vías de 32B no inicio e no final (`[ptr, ptr+16, end-32, end-16]`) para obter `l_i = F(b_i ^ key_i)`, que entra no terminador asimétrico de 4 vías                                                                                                                                                                                                                                                             |
| `65..=128 B`       |                        4 | Na primeira ronda, catro vías absorbent os primeiros 64B `head[0..4]`; na segunda ronda, a vía `i` absorbe unha ronda de `F` coa entrada da ranura simétrica `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`), e cero rondas adicionais de AES eliminan a cancelación por diferenza de bytes de claves esparxas e superpostas                                                                                                                |
| `129..=512 B`      |                        4 | `129..=192 B` segue unha ruta rápida de 3 bandas; o resto absorve alternando a orde directa e a cambio de ranura de media largura `i ^ 2` por bandas de 64B, e a sección final procesa `end - 128` e `end - 64` antes de mesturar                                                                                                                                                                                                           |
| `513..=2048 B`     |                        8 | Absorción de media grupo alternada de 64B cun paso de 128B, a sección final realiza un cambio de ranura de 32B `i ^ 2` en `end - 128`, e mestura ata 4 vías seguindo `p_i = F(A_i) ^ A_{i+4}` (onde `A_i` é o estado tras a absorción de cada vía)                                                                                                                                                                                          |
| `> 2048 B`         |                       16 | Absorción en orde directa e con salto entre grupos alternado por bandas de 256B (intercambio de media grupo entre `lo`/`hi`), lendo sempre en orde crecente de dirección; `x86` / `x86_64` precarga a cache L1 con 768..1152 B de antelación para `> 32 KiB`; a sección final absorbe con cambio de grupo en `end - 256` e despois acada unha dobraxe de dous niveis (`m_i = F(A_i) ^ A_{i+8}`, e logo `p_i = F(m_i) ^ m_{i+4}`) ata 4 vías |

### Finalización asimétrica e derivación dos bits altos

O estado de 4 vías `[l0, l1, l2, l3]` entra nun finalizador asimétrico que elimina a eliminación lineal de columnas isomorfas e os discriminadores de truncamento:

1. O canle 0 executa a última rolda sen mestura de columnas e fai XOR co canle 2: `q0 = FL(l0 ^ lk) ^ l2` (unha soa `aese` en `aarch64` evita `aesmc`; unha soa `aesenclast` en `x86`).
2. O canle 1 pasa unha rolda de `F`, facé unha suma vectorial de 64 bits co canle 3 e entrelaza por bytes as metades altas e baixas: `q1 = zip_u8(F(l1) + l3)`, rompendo o aliñamento de columnas e a aniquilación por XOR.
3. Fusiona os dous brazos e sae polos 128 bits baixos mediante retroalimentación aritmética de Davies-Meyer: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

A metade alta de 256 bits `hi` actívase segundo a necesidade mediante o xenerico de constante en tempo de compilación `const HI: bool` (`hash32` / `hash64` / `hash128` podan en tempo de compilación sen sobrecoste), e dérvase de `lo`, o estado mesturado `mix` (finalización de 4 vías toma `q1`, `0..=16 B` toma `sv`, `17..=32 B` toma a saída da vía 1 `c`), a clave de lonxitude `lk` e as constantes de finalización mediante 3 roldas AES en serie: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Saída estendida e cifrado de fluxo

`hash_xof` e `Stream` usan os 32 bytes da saída de `hash256` como nodo raiz `root`:

- O offset `0..32` copia ou fai XOR directamente co correspondente fragmento de `root`, garantindo consistencia de prefixo bit a bit con `hash32` / `hash64` / `hash128` / `hash256`.
- A partir do byte 32, execútase AES-CTR simplificado en 3 xiros con blocos de 16 bytes: o número de bloco `blk = (pos - 32) / 16` constrúe o contador `(blk, blk.wrapping_mul(M_CTR))`; a partir de `root` e das constantes de fluxo déranse 3 grupos de chaves de xiro: `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`; tras 2 xiros de `F` e 1 xiro de `FL`, a saída final é a xor con `rk0`.
- A ruta de hardware calcúlase en paralelo con 8 vías de 128 bits (`aarch64` NEON / `x86_64` AES-NI), 4 vías de 128 bits (`x86` de 32 bits) ou 4 vías de vector ancho (`VAES256` 8 blocos por vez, `VAES512` 16 blocos por vez), e admite directamente saltos a calquera desprazamento.

### Adaptación de hardware e respaldo de software

- Fusión AES de dobre semántica: en tempo de compilación, `AesMode` distingue `PreXor` (fusión de macro nativa `aese + aesmc` en `aarch64` e T-tabla escalar) de `PostXor` (`aesenc` / `aesenclast` nativos en `x86` / `x86_64`) na orde da fusión XOR; o bucle quente non introduce instrucións XOR adicionais.
- Inliñado estático e despacho en tempo de execución: baixo `std`, despáchase segundo a necesidade a `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` ou T-tabla escalar; en `x86` / `x86_64` cando se activa `+aes,+sse2` en tempo de compilación, `0..=128 B` inliñase directamente, e `> 128 B` segue a autoactualizarse por detección en tempo de execución a un backend máis ancho.
- Vector de software puro ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): `<= 128 B` usa unha T-table escalar de 4×1 KiB con aliñamento de 64 bytes ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); `129..=2048 B` usa bloques de bandas de 4 / 8 vías; `> 2048 B`: por cada lote de 32 grupos de bandas dobre, sobre 4 grupos de relices de estado de 64 B, rota in situ e avanza 16 vías de estado para eliminar o desbordamento de rexistros; `>= 64 B` a saída en fluxo usa 4 bloques en paralelo con 3 roldas SIMD CTR; baseado en [fearless_simd](https://docs.rs/fearless_simd) con despacho de compilación condicional sen condicións de plataforma, os backends de busca de tásboa de bytes amplios (NEON `TBL4`, AVX-512, WASM) usan a S-box de tásboa completa, AVX2 / SSE4.2 usan busca de tásboa torres no dominio composto `GF((2^4)^2)`, sen mestura de bytes por hardware retrocede automaticamente á T-table escalar, co resultado idéntico bit a bit.

### Estado das táboas de hash e illamento de sementes

`IHasher` comprime o estado en fluxo a un único `u64` de 8 bytes: a escritura de enteiros de lonxitude fixa e fragmentos de `0..=64 B` segue o camiño rápido de multiplicación plegada de 64×64→128 bits; a escritura de fragmentos `> 64 B` retrocede ao camiño principal AES de 64 bits (a saída de 128 bits `finish_u128` aplica outra multiplicación plegada ao estado para xerar os 64 bits altos).

Cando se activa `std`, `IBuildHasher::default()` executa, dende o fío de semente inicializado por `RandomState` local de fío, un avance sen peches de proporción áurea e un plegado para derivar unha semente independente por tásboa, mantendo un volume de estado de 8 bytes mentres resiste inundacións de hash inter-chave/inter-tásboa (a proba de comparación está en [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
