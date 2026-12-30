# ihash

Biblioteca de hash no criptogràfica transplataforma basada en la funció de roda AES, amb suport per a sortida ampliada i xifrat de flux adreçable.

En les proves reals en 6 ampaixos `x86_64` i `aarch64`, el rendiment de taques de longitud completa ocupa el primer lloc entre els 16 algorithms assajats, i `HashMap` ocupa el primer lloc entre els algorithms que superen les proves de qualitat; a més, els 32 / 64 / 128 / 256 bits superen sense cap fallida les 20 proves de qualitat estadístiques de [smhasher3](https://crates.io/crates/smhasher3) (ús no criptogràfic, no ofereix garanties de resistència a col·lisions criptogràfiques).

Les funcions de hash generals no criptogràfiques solen enfrontar-se a dos tipus de compensacions d'enginyeria:

- Les implementacions que només persegueixen la velocitat de la taula hash no garanteixen resultats coherents entre arquitectures.
- Les implementacions orientades només a conjunts d'instruccions de maquinari no es poden compilar en entorns WebAssembly o sense extensions AES.

`ihash` ofere resums consistents de prefix de 32 / 64 / 128 / 256 bits, fluxos de claus de longitud arbitrària i un estat de taula de hash de 8 bytes.

La sortida és idèntica bit a bit entre `x86_64`, `x86`, `aarch64`, el recurs de reserva T-table escalar integrat ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) i els vectors de programari pur de CPU ([fearless_simd](https://docs.rs/fearless_simd)); admet `#![no_std]` i l'exportació per ABI de C.

${ ./bench/overview.md }

## Ús

El codi d'exemple complet es troba a [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs); ordre d'execució:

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

  // Explicit seed API lives under `ihash::seed`.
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

### Configuració de compilació

Es recomana activar les característiques AES d'hardware i SIMD bàsic al fitxer `.cargo/config.toml` de la carpeta arrel del projecte o de l'àrea de treball:

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Per què cal activar-ho?

- Rust compila per defecte només amb la bàsica mínima comuna d'instruccions; sense activar `+aes`, l'AES de maquinari ha de fer-se servir mitjançant una taula de punteros de funció en temps d'execució, i el compilador no pot inlinar-lo dins del bucle de sondeig de `HashMap` ni als punts de crida de claus curtes `<= 128 B`.
- Un cop activat, `0..=128 B` pot inlinar-se directament a través de crates com a instruccions AES natives; amb `std` habilitat, `x86_64` encara fa detecció en temps d'execució per a `> 128 B` i s'actualitza automàticament a `AVX + AES`, `AVX2 + VAES` o `AVX-512F + VAES`.
- Ubiquitat del maquinari: els `x86_64` d'Intel Westmere (2010), AMD Bulldozer (2011) i posteriors, així com els processadors `aarch64` principals de servidors i escriptori/mòbil, incorporen nativament AES de maquinari.
- Entorn sense AES de maquinari: en ometre `rustflags`, s'activa automàticament el retrocés escalar intern T-table; `RISC-V` i `WebAssembly` no requereixen configuració addicional; per a acceleració vectorial pur de programari CPU, es pot activar la característica `cpu` i cridar `ihash::cpu`.

## Interfície

### Interfície predeterminada sense llavor

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream`: `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)`; implementa `std::io::Read` quan `std` està activat
- `IHasher`: `new()`, `finish_u128()`, implementa `core::hash::Hasher`
- `IBuildHasher`: `new()`, `default()` (amb `std` assigna una llavor aleatòria i independent per fil, amb `no_std` retrocedeix a la llavor `0`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (quan s'activa `std`, es proporcionen sobre `hashbrown` i admeten `new()` i `with_capacity(cap)`)

### Mòduls amb llavor explícita

En passar una llavor `u64` fixa, es criden les funcions corresponents del mòdul `ihash::seed`:

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (derivat de `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (els dos últims requereixen `std`)

### Suport purament per programari i interfície C

- `ihash::cpu` (requereix la característica `cpu`): reflecteix totes les funcions del mòdul arrel, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (requereix `std`, comparteix `HashMapExt` / `HashSetExt` del mòdul arrel) i el submòdul `cpu::seed`, i proporciona entrades `*_with_level`, `with_level` i `from_root_with_level` que especifiquen un nivell `fearless_simd::Level` per a funcions lliures, `Stream`, `IHasher`, `IBuildHasher` i construccions de conjunts amb llavor.
- `ihash::c` (requereix la característica `c`): exporta els símbols ABI de C coherents amb el fitxer d'inclusió [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` i els punts d'entrada `*_seed` corresponents); es pot compilar una biblioteca estàtica amb `cargo rustc -p ihash --release --features c --crate-type staticlib`.

## Interruptors de funcions (features)

- `std` (habilitat per defecte): activa `HashMap` / `HashSet`, la despessa del conjunt d'instruccions en temps d'execució, `std::io::Read` i llavors aleatòries de taula de hash per fil. Un cop desactivada, l'entorn passa a `#![no_std]`.
- `cpu`: habilita la implementació de AES pur programari + fallback SIMD de `ihash::cpu`.
- `c`: exporta els símbols C ABI estables de `ihash::c`.

## Sortida estesa i flux adreçable

### Coherència de prefix i accés aleatori

Els hash tradicionals només retornen enters de longitud fixa; per obtenir més bytes pseudoleatoris sovint cal salar i recalcular. `ihash` amplia la sortida a un flux de bytes de longitud arbitrària:

- Prefixos idèntics bit a bit: `hash32`, `hash64`, `hash128`, `hash256` són idèntics bit a bit als primers 4, 8, 16, 32 bytes de la sortida de `hash_xof` i `Stream`; els resum d'amplada de bit múltiple per a la mateixa entrada es poden extreure en una sola operació, sense recalcul.
- Accés en temps constant: `Stream::seek(pos)` calcula directament el flux de clau en qualsevol desplaçament de bytes mitjançant el número de bloc, o descifra en lloc amb XOR, sense haver de generar els bytes anteriors de manera seqüencial.

### Casos d'ús

- Derivació de diversos grups de paràmetres a partir d'un resum: es calcula `hash256` o es llegeix `hash_xof` una sola vegada i es reparteixen en múltiples conjunts d'índexs de filtre de Bloom, taules de pesos o vectors d'initiació.
- Ofuscatió de flux per fragments i lectura concurrent: múltiples fils mantenen el mateix node arrel de 256 bits, es posicionen mitjançant `seek` als seus desplaçaments respectius i executen `xor_keystream` en paral·lel.
- Sobrecàrrega determinista i generació de corpus: es generen fluxos de càrrega pseudoleatoria reproduïble de nivell GB a través de `Stream`, evitant la preassignació de memòria en bloc sencer.

`Stream` està pensat per a escenaris d'ofuscatió de flux no criptogràfic d'alta velocitat; quan cal confidencialitat criptogràfica i garanties d'atac, cal triar el conjunt criptogràfic estàndard.

## Comparativa de selecció

A l'hora de triar, a més del rendiment, cal avaluar l'amplada de bits de la sortida, la consistència entre plataformes i la mida de l'estructura.

### Amplada de sortida i extensió en flux

| Algorisme | Ample de sortida (bits) | Sortida ampliada | Posicionament aleatori del flux de sortida |
| -------- | ------------------- | -------- | -------------- |
| ihash     | 32 / 64 / 128 / 256     | Suportat         | Suportat                                   |
| gxhash    | 32 / 64 / 128           | No suportat      | No suportat                                |
| lanehash  | 64 / 128                | No suportat      | No suportat                                |
| xxh3      | 64 / 128                | No suportat      | No suportat                                |
| foldhash  | 64                      | No suportat      | No suportat                                |
| ahash     | 64                      | No suportat      | No suportat                                |
| fxhash    | 32 / 64                 | No suportat      | No suportat                                |

32 / 64 bits són adequats per a taules de hash de memòria i modulació per fragments; per a adreçament de contingut persistent, deduplicació per blocs de contingut o caches d'objectes de nivell mil milions, es recomanen 128 / 256 bits.

`ihash` retalla les rondes de la meitat superior mitjançant genèrics de constants en temps de compilació; les crides de resum curts no tenen cap sobrecost addicional de rondes.

### Consistència entre plataformes i entorn d'execució

| Algorisme | Coherent entre plataformes                              | Sense retroborsa de maquinari AES | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash     | Maquinari / Programari / Escalar                        | Suportat                          | Suportat     |
| gxhash    | Coherent entre maquinari de la mateixa versió principal | Error de compilació               | Suportat     |
| lanehash  | Coherent entre plataformes                              | Suportat                          | Suportat     |
| xxh3      | Coherent entre plataformes                              | Suportat                          | Suportat     |
| foldhash  | No garantitz                                            | Suportat                          | Suportat     |
| ahash     | No garantitz                                            | Suportat                          | Suportat     |
| fxhash    | No garantitz                                            | Suportat                          | Suportat     |

`foldhash`, `ahash` i `fxhash` estan pensats per a taules de hash de memòria de procés únic i no garanteixen la igualtat de resum entre arquitectures; la validació d'índexs persistits i les particions de cache entre extrems requereixen coherència bit a bit transplataforma.

### Mida de l'estat i sobrecost de la taula de hash

A continuació es mostra la mida de l'estructura dels hashers de flux i de l'estat de llavor de taula de cada biblioteca en objectius de 64 bits (unitat: bytes; l'estat de flux d'`ahash` és de 32 bytes amb fallback per programari i de 48 bytes amb AES de maquinari `x86_64` activat; amb llavor/clau personalitzada, `xxh3` augmenta el constructor i l'estat de flux a 216 i 576 bytes respectivament):

| Algorisme | Estat en flux | Estat de llavor de taula |
| -------- | -------: | ---------: |
| ihash     |             8 |                        8 |
| gxhash    |            16 |                       16 |
| lanehash  |            48 |                       24 |
| xxh3      |           384 |                        0 |
| foldhash  |            48 |                        8 |
| ahash     |            32 |                       32 |
| fxhash    |             8 |                        0 |
| std       |            72 |                       16 |

`IBuildHasher` i `IHasher` només ocupen 8 bytes; en mantenir grans quantitats de taules petites, l'ocupació de memòria de metadades és més baixa, i el camí calent es pot mantenir directament en un sol registre genèric de 64 bits.

${ ./bench/quality.md }

## Principis de disseny

`ihash` integra la difusió de la funció de roda AES d'instrucció única de [gxhash](https://docs.rs/gxhash), les franges paral·leles de múltiples vies de [lanehash](https://crates.io/crates/lanehash) i el plegat d'estat de registre únic de [foldhash](https://docs.rs/foldhash), garantint que cada 16 bytes d'entrada travesquin com a mínim una transformació d'estat AES.

En temps de compilació, una llavor principal fixa genera mitjançant `SplitMix64` totes les constants de ronda i les claus inicials de 16 vies, empaquetades en una taula de constants de solament lectura `TBL` alineada a 64 bytes; per al camí ràpid sense llavor, `TBL` desplega prèviament `sv0 = F(fin_li[6])` i les claus pre-XOR `lane_sv0_li[i] = lane_li[i] ^ sv0`, evitant el desplegament de la llavor en cada crida.

A continuació, `F(x) = MixColumns(ShiftRows(SubBytes(x)))` denota una roda AES completa sense clau, `FL(x) = ShiftRows(SubBytes(x))` denota l'última roda AES sense mesclament de columnes, `+` denota l'addició vectorial amb rebrot de dues vies de 64 bits (`u64x2::wrapping_add`), i la clau de longitud retransmesa a quatre columnes es denota `lk = [len32; 4]` (quan `> 2048 B`, els 32 bits superiors es pleguen com a `(len as u32) ^ ((len >> 32) as u32)`).

### Absorció per nivells

| Nivell de longitud | Nombre de camins paral·lels | Estructura d'absorció i mescla                                                                                                                                                                                                                                                                                                                                                                                             |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`         |                           1 | Càrrega de bloc complet de `16 B`, `8..=15 B` doble 8B als extrems, `4..=7 B` doble 4B als extrems, `1..=3 B` mostreig `[0, len >> 1, len - 1]`, `0 B` vector zero; si hi ha llavor, primer s'expandeix `sv = F([seed, seed] ^ c)`, es calcula `u = F(F(b ^ sv) ^ lk)`, i la sortida per retroalimentació és `lo = F(u) + u`                                                                                               |
| `17..=32 B`        |                           2 | Absorció paral·lela de dues vies dels 16 B inicials i finals s'obtenen `a = F(b0 ^ k0)` i `c = F(b1 ^ k1)`; la via 0 primer hi barreja `lk`, després d'una tornada de `F` es combina amb la via 1: `u = F(F(a ^ lk) ^ c)`, sortida per retroalimentació `lo = F(u) + u`                                                                                                                                                    |
| `33..=64 B`        |                           4 | Absorció paral·lela de quatre vies de 32 B als extrems (`[ptr, ptr+16, end-32, end-16]`), s'obtenen `l_i = F(b_i ^ key_i)`, entra al finalitzador no simètric de 4 vies                                                                                                                                                                                                                                                    |
| `65..=128 B`       |                           4 | Primer cop, les quatre vies absorbeixen els primers 64 B `head[0..4]`; segon cop, la via `i` pren com a entrada l'escat simètric `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`) i absorbeix una tornada de `F`, amb zero tornades AES addicionals que elimina el cancel·lament de diferències entre claus disperses i bytes solapats                                                                                      |
| `129..=512 B`      |                           4 | `129..=192 B` pren el camí ràpid de 3 bandes; la resta s'absorbeix per bandes de 64 B alternant ordre natural i intercanvi d'escat de meitat d'amplada `i ^ 2`; es processen els extrems `end - 128` i `end - 64` i després es fusionen                                                                                                                                                                                    |
| `513..=2048 B`     |                           8 | Absorció amb pas de 128 B i grups de meitat alternats de 64 B; l'extrem final fa un intercanvi d'escat de 32 B `i ^ 2` a `end - 128`; es fusiona a 4 vies segons `p_i = F(A_i) ^ A_{i+4}` (`A_i` és l'estat de cada via després de l'absorció)                                                                                                                                                                             |
| `> 2048 B`         |                          16 | Absorció per bandes de 256 B alternant grups creuats (intercanvi de grups de meitat `lo`/`hi`) i ordre natural, sempre llegint en ordre d'increment d'adreça; `x86` / `x86_64` pre-assigna la memòria cau L1 768..1152 B abans a `> 32 KiB`; l'extrem final `end - 256` es canvia de grup i s'absorbeix, després plegament de dos nivells (`m_i = F(A_i) ^ A_{i+8}`, a continuació `p_i = F(m_i) ^ m_{i+4}`) fins a 4 vies |

### Finalització asimètrica i derivació de bits alts

L'estat de 4 vies `[l0, l1, l2, l3]` entra al finalitzador asimètric per eliminar l'eliminació lineal de columnes isomòrfiques i els discriminants de truncament:

1. El canal 0 executa l'última roda sense mesclament de columnes i es fa XOR amb el canal 2: `q0 = FL(l0 ^ lk) ^ l2` (`aarch64` una sola instrucció `aese` sense `aesmc`, `x86` una sola instrucció `aesenclast`).
2. El canal 1 passa per una roda `F` i es fa una suma vectorial de 64 bits amb el canal 3, després s'entrellaça per bytes les meitats altes i baixes: `q1 = zip_u8(F(l1) + l3)`, trencant l'alineació de columnes i la cancel·lació per XOR.
3. S combinen les dues branques i, mitjançant l'avançament aritmètic de Davies-Meyer, es produeixen els 128 bits baixos: `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

La meitat alta de 256 bits `hi` s'activa sota demanda mitjançant el genèric de constant en temps de compilació `const HI: bool` (per a `hash32` / `hash64` / `hash128` el cost de compilació és zero); es deriva de `lo`, l'estat mescla `mix` (4-vies: es pren `q1`; `0..=16 B`: es pren `sv`; `17..=32 B`: es pren la sortida de la via 1 `c`), la clau de longitud `lk` i les constants de finalització, mitjançant 3 rondes AES en sèrie: `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Sortida ampliada i xifrat de flux

`hash_xof` i `Stream` prenen els 32 bytes de la sortida de `hash256` com a node arrel `root`:

- El desplaçament `0..32` copia directament o fa XOR amb la tirada corresponent de `root`, garantint així la coherència de prefix bit a bit amb `hash32` / `hash64` / `hash128` / `hash256`.
- A partir del byte 32, s'executen 3 rondes de AES-CTR simplificat en blocs de 16 bytes: el número de bloc `blk = (pos - 32) / 16` construeix el comptador `(blk, blk.wrapping_mul(M_CTR))`; es deriven 3 conjunts de claus de rònada des de `root` i les constants de flux: `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`; després de 2 rondes de `F` i 1 rònada de `FL`, es finalitza amb una XOR terminal amb `rk0` per produir la sortida.
- El camí de maquinari calcula en paral·lel amb 8 vies de 128 bits (`aarch64` NEON / `x86_64` AES-NI), 4 vies de 128 bits (`x86` de 32 bits) o 4 vies de vectors amples (`VAES256` amb 8 blocs per vegada, `VAES512` amb 16 blocs per vegada), i admet directament salts d'offset arbitrari.

### Adaptació de maquinari i retrocés de programari

- Fusió AES de doble semàntica: en temps de compilació, `AesMode` distingeix l'ordre de fusió XOR `PreXor` (macrofusió `aese + aesmc` nativa d'`aarch64` i T-table escalar) i `PostXor` (`aesenc` / `aesenclast` natius de `x86` / `x86_64`); el bucle calent no introdueix instruccions XOR addicionals.
- Inlinatge estàtic i despessa en temps d'execució: amb `std`, es despessa sota demanda a `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` o T-table escalar; per a `x86` / `x86_64` amb `+aes,+sse2` activat en temps de compilació, `0..=128 B` s'inlinen directament, i `> 128 B` encara es detecta en temps d'execució per a l'actualització automàtica a un backend més ampli.
- Vectors de programari pur ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)): per a `<= 128 B` s'utilitza una T-table escalar de 4×1 KiB alineada a 64 bytes ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)); per a `129..=2048 B`, blocs de franjes de 4 o 8 vies; per a `> 2048 B`, cada lot de 32 grups de doble franja fa girar in situ 4 trossos d'estat de 64 B per avançar 16 estats i evitar el vessament de registres; per a sortides en flux de `>= 64 B`, s'executen 4 blocs en paral·lel durant 3 rondes de SIMD CTR; la distribució es compila condicionalment sense cap dependència de plataforma gràcies a [fearless_simd](https://docs.rs/fearless_simd): els backends de cerca en taula de bytes amples (NEON `TBL4`, AVX-512, WASM) utilitzen la S-box de taula completa; AVX2 / SSE4.2 utilitzen cerca en taula en torre de cossos compostos `GF((2^4)^2)`; quan no hi ha barreja de bytes per maquinari, es torna automàticament a la T-table escalar, amb resultats idèntics bit a bit.

### Estat de taula de hash i aïllament de llavors

`IHasher` comprimeix l'estat de flux en un únic `u64` de 8 bytes: l'escriptura d'enters de longitud fixa i tirades de `0..=64 B` utilitza el camí ràpid de multiplicació plegada 64×64→128 bits, i l'escriptura de tirades `> 64 B` retrocedeix al camí principal AES de 64 bits (la sortida de 128 bits `finish_u128` aplica una altra multiplicació plegada a l'estat per generar els 64 bits alts).

Quan s'activa `std`, `IBuildHasher::default()` executa un pas de la proporció àuria sense bloqueig des de la ranura de llavor inicialitzada pel `RandomState` local del fil i en deriva una llavor independent per a cada taula, mantenint un volum d'estat de 8 bytes i protegint alhora contra inundacions de hash entre claus i entre taules (proves comparatives a [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs)).

${ ./bench/detail.md }
