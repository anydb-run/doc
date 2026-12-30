# xor_filter

Filtre Binary Fuse estàtic, destinat a la capa de filtratge de particions SST de l'LSM.

En l'escriptura, s'haixen les claus a `u64` per construir la taula; la lectura només respon «segurament no existeix» o «potser existeix», sense falsos negatius. L'emprema digital de 8 bits amb 1 milió de claus és de ~9 bits/clau, amb una taxa de falsos positius de ~0,4 % i 3 accessos a memòria per consulta.

No depèn de `std`, només utilitza `alloc`. El filtre no és autodescriptiu: el descriptor, el nombre de claus i l'array d'empremes digitals són el contingut íntegre; el màgic, l'encapçal, l'ordre de bytes i la suma de verificació corresponen al slot de pàgina SST extern. El costat de lectura pot fer servir directament les empremes digitals del bloc de memòria cau, sense necessitat de desxifrar tot el filtre.

## Rendiment

1 milió de claus, 100.000 consultes, Apple M2 Max, compilació en mode release. La taula de velocitat s'expressa en throughput, en milions d'operacions per segon: a més alt, millor; la taula de memòria continua sent: a menys, millor. El camí pre-hash rep el `u64` ja calculat per la capa superior; el camí ihash key comença a hashear des de la clau original.

<!-- BENCH:BEGIN -->

![Comparativa de rendiment](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implementació | Construcció M claus/s | Encert M consultes/s | No encert M consultes/s |
| --- | ---: | ---: | ---: |
| xor_filter（pre-hash） | 40.73 | 1027.24 | 974.19 |
| xor_filter（ihash key） | 27.12 | 474.63 | 474.41 |
| xor_filter（vista de memòria cau） | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implementació | bits/clau | Taxa de falsos positius | Memòria |
| --- | ---: | ---: | ---: |
| xor_filter（pre-hash） | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Comparativa d'acceleració vectorial multiplataforma

Prova realitzada amb `cargo +nightly bench -p xor_filter --bench simd` en un Apple M2 Max (262144 claus, 100000 consultes; els resultats de totes les vies vectorials i escalars són exactament iguals):

- `FastLocalBloom` encert: escalar 197.35 M query/s, vectorial 368.69 M query/s, per lots 405.07 M query/s
- `FastLocalBloom` no encert: escalar 72.76 M query/s, vectorial 379.43 M query/s, per lots 429.46 M query/s
- `Ribbon` 7 bits encert: escalar 22.09 M query/s, vectorial 93.79 M query/s, per lots 110.89 M query/s
- `Ribbon` 7 bits no encert: escalar 22.57 M query/s, vectorial 93.92 M query/s, per lots 112.53 M query/s
- `Ribbon` 8 bits encert: escalar 26.56 M query/s, vectorial 175.78 M query/s, per lots 247.82 M query/s
- `Ribbon` 8 bits no encert: escalar 26.70 M query/s, vectorial 175.50 M query/s, per lots 253.93 M query/s
- `Bf8` cerca per lots: encert 1046.87 M query/s, no encert 982.24 M query/s

«Pre-hash» indica que l'entrada ja és el `u64` d'`ihash::hash64`; el filtre només fa una rotació de bits segons el seed, sense recalcular el hash complet. En comparació amb `xorf` i `xorfilter-rs`, mireu aquesta fila: les tres només mesuren el filtre en si. «Clau ihash» inclou el cost de hash de cada clau i representa el temps de punta a punta des de la clau original fins al filtre.

El camí de consulta fa 3 lectures d'emprema digital, 3 XOR i 1 comparació per clau, sense branques. La consulta en lot de 4 intercala les 12 lectures; amb partícions petites a L1 és ~10 % més ràpid que les consultes individuals.

En la construcció, l'array d'empremes digitals s'inicialitza a zero; els slots no assignats es mantenen a 0, estalviant un ompliment complet de l'array. Els reintents en cas d'error de construcció van com a màxim fins a 1000; cada intent només reinicialitza l'array de comptadors, els marcadors d'ocupació de slot i l'array d'empremes digitals, sense real·locar.

En la construcció de partícions: 4K de claus ≈ 11 bits/clau, 32K ≈ 9,75 bits/clau, 64K ≈ 9,5 bits/clau, 1M ≈ 9,0 bits/clau; el throughput de consulta de 4K a 64K gairebé no canvia. Emmagatzematge continu: 64K de claus; per slots de 4 KiB: 32K de claus. La finestra de sondeig de 3 KiB creu com a màxim 2 slots; amb 64K sempre creua 2 slots.

Els objectes de comparació són [xorf 0.13](https://crates.io/crates/xorf) i [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 i `xorfilter-rs` comparteixen el mateix nom de biblioteca; `fusefilter` 0.1.0 no es pot compilar amb el nightly actual; cap dels dos s'ha inclòs en els criteris automàtics.

`./bench.sh` executa Criterion, llegeix `target/criterion`, genera SVG i substitueix les taules i imatges anteriors. Si la càrrega falla, es conserva el fitxer local `i18n/zh/bench.svg`.

## Ús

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

La mateixa clau en escriptura i consulta ha d'utilitzar la mateixa funció hash. La interfície de clau utilitza `ihash::hash64` de forma fixa. Si la capa superior ja ha calculat aquest hash, s'usa la interfície pre-hash per reutilitzar-lo i evitar un segon càlcul.

## Interfície

### Construcció

- `Bf8::from_keys(&keys)`: accepta claus originals; internament fa hash amb `ihash::hash64`, ordena i elimina duplicats.
- `Bf8::try_from_hashes(&hash_li)`: accepta hashs en qualsevol ordre; internament ordena i elimina duplicats. Adequat quan la capa superior ja ha calculat els hashs.
- `Bf8::from_sorted_hashes(&hashes)`: requereix ordre estrictament creixent; estalvia l'ordenació i la còpia. Adequat per a hashs ja ordenats en la fase de construcció SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)`: reconstrueix un filtre propietari a partir del descriptor i les empremes digitals proporcionats pel cridant. El cridant ha de verificar prèviament el crc32 extern i la longitud.
- `Scratch::with_capacity(key_n)` reserva memòria temporal reutilitzable. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` reusen el mateix espai temporal, evitant real·locacions repetides de l'array de peeling per partició. La memòria temporal no es serialitza: els arrays purament de construcció són ~26 B/clau; incloent el búfer de hash, ~34 B/clau.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (o `with_key_count_and_bits`): constructor de filtres de Bloom en blocs alineats a 64 bytes, orientat a una construcció unipass en flux; `push_hash` estableix directament els bits sense emmagatzemar en memòria cau el tauler complet de hashes, `finish()` retorna `None` quan no hi ha cap entrada; es pot utilitzar `byte_len_for_keys` per estimar prèviament el nombre de bytes a reservar.

### Consulta

- `contains(hash)`: consulta un `u64` ja hashat; no torna a calcular el hash.
- `contains_key(key)`: consulta una clau original; internament fa hash amb `ihash::hash64`.
- `contains_keys(keys, out)`: consulta en lot de claus originals; cada clau només es hasha un cop, amb intercalació de 4 vies.
- `contains_batch(hashes, out)`: consulta en lot valors pre-hashats; els resultats s'escriuen a `out`.
- `contains_batch_vec(hashes)`: consulta en lot valors pre-hashats; retorna un `Vec<bool>` nou.

Les interfícies en lot només processen el prefix comú de `keys` i `out`; les entrades excedents mantenen el seu valor original.

### Prestació i reconstrucció

- `as_ref()`: préstec del filtre sense còpia.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)`: reconstrueix una vista a partir del descriptor i el talls d'empremes digitals dins del bloc de memòria cau; només valida el disseny i la longitud.
- `Filter::from_parts` rep un `Vec`; `Ref::from_parts` rep un talls; el primer posseeix les empremes digitals, el segon les presta.
- `desc()` retorna un `Desc`; `fingerprint_li()` retorna l'array d'empremes digitals original.

`Bf8`, `Bf16`, `Bf32`, `Bf64` són àlies de quatre amplades d'emprema digital. Per defecte s'usa `Bf8`; per a una taxa de falsos positius més baixa, `Bf16` (~18 bits/clau, ~0,0015 % de falsos positius).

### Sondeig per slot

L'array d'empremes digitals SST es pot emmagatzemar en slots nus de 4 KiB no contigus. En aquest cas no es construeix un `Ref`; es sondeja directament amb `Desc`:

- `Desc::probe::<T>(hash)` retorna `Probe { fingerprint, index_li }`; els tres índexs cauen en tres segments contigus, amb una finestra de `3 * seg_len`.
- La capa d'emmagatzematge converteix `index * size_of::<T>()` a desplaçament de bytes, divideix per `slot_bytes` per obtenir el número de slot i l'offset intern, i només carrega els slots que cobreixen la finestra (32K: normalment 1–2; 64K: com a màxim 3). Verifica el crc del slot, llegeix les tres empremes digitals i les combina amb XOR.
- `Desc::fingerprint_len()` retorna el nombre total d'empremes digitals, utilitzat per validar l'abast de cobriment dels slots.

Per a Bf8, una partició de 32K claus té `seg_len` = 1024, finestra de 3 KiB, creu com a màxim 2 slots de 4 KiB; una partició de 64K claus té una finestra de 6 KiB i sempre creua 2 slots (Bf16: finestra de 12 KiB, creua 3 slots).

### Metadades

- `len()`: nombre de hashs inserits.
- `is_empty()`: indica si el filtre és buit.
- `bits_per_key()`: nombre de bits d'emprema digital per clau.
- `bytes()`: nombre de bytes de l'array d'empremes digitals, sense l'encapçal extern ni la suma de verificació.

## Format exposat

El filtre no escriu cap encapçal ni màgic. El slot de pàgina SST extern es fa càrrec de kind, número de partició, longitud i crc32; per tant, les mateixes empremes digitals poden col·locar-se en pàgines SST, memòria cau o mmap sense necessitat de desxifrar-les de nou.

- `Desc`: `seed`, `seg_len`, `seg_count_len`
- `n`: nombre de hashs inserits
- Array d'empremes digitals: `seg_count_len + 2 * seg_len` elements, amb amplada de 8, 16, 32 o 64 bits
- Ordre de bytes i integritat: decidits per la capa externa; l'escriptura i la lectura han de coincidir

La longitud de l'array d'empremes digitals queda univocament determinada pel descriptor. `seg_len` és una potència de 2 ≥ 4, com a màxim 1048576; `seg_count_len` és un múltiple enter de `seg_len`.

En un filtre buit, `n` és 0, l'array d'empremes digitals és buit, i tot i així es pot consultar.

## Error de construcció i dany

La construcció de Binary Fuse pot fallar amb entrades extremes; retorna `Error::BuildFailed` i no entra en pànic. Si la construcció d'una partició falla, es divideix per la meitat i es reconstrueix; si continua fallant, no es crea filtre per a aquella partició i el camí de lectura consulta directament les pàgines de dades. No es recorre a un filtre de Bloom com a reserva.

El dany en el contingut de les empremes digitals no es pot detectar amb la validació del disseny. El costat de lectura ha de verificar primer el crc32 extern abans de cridar `Ref::from_parts`; ometre la validació pot fer que una clau existent es consideri no existent. Un disseny incoherent retorna `Error::InvalidLayout` o `Error::LengthMismatch`.

La implementació depèn de [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) i [ihash](https://crates.io/crates/ihash), tots compatibles amb `no_std`. Quan s'activa la característica `std`, `FastLocalBloom`, `FastBloom` i `Ribbon` habiliten automàticament l'acceleració vectorial multiplataforma mitjançant `fearless_simd`; si no s'activa, es reverteix a la implementació escalar.
