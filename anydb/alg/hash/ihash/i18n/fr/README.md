# ihash

Librairie de hachage non cryptographique multiplateforme basée sur la fonction de tour AES, prenant en charge la sortie étendue et les chiffrements de flux adressables.

Sur 6 hôtes `x86_64` et `aarch64` en conditions réelles, le débit en tranches de longueur complète se classe premier parmi les 16 algorithmes testés, `HashMap` se classe premier parmi les algorithmes ayant passé les contrôles qualité, et les variantes à 32 / 64 / 128 / 256 bits ont toutes validé sans aucun échec les 20 séries de tests statistiques de qualité de [smhasher3](https://crates.io/crates/smhasher3) (usage non cryptographique, aucune garantie de résistance aux collisions au sens cryptographique).

Les hachages non cryptographiques génériques sont souvent confrontés à deux types de compromis d'ingénierie :

- Des implémentations optimisées uniquement pour la vitesse des tables de hachage, sans garantie de cohérence des résultats entre architectures.
- Des implémentations ciblant uniquement des jeux d'instructions matérielles, non compilables sous WebAssembly ou dans des environnements sans extensions AES.

`ihash` fournit des condensés à préfixe cohérent de 32 / 64 / 128 / 256 bits, un flux de clé en continu de longueur arbitraire et un état de table de hachage de 8 octets.

Les sorties sont strictement identiques bit à bit entre `x86_64`, `x86`, `aarch64`, le repli sur table T scalaire intégrée ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) et les vecteurs logiciels purs pour CPU ([fearless_simd](https://docs.rs/fearless_simd)) ; `#![no_std]` et l'exportation ABI C sont pris en charge.

${ ./bench/overview.md }

## Utilisation

Le code d'exemple complet est disponible dans [`examples/basic.rs`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/examples/basic.rs) ; commande d'exécution :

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

  // L'API de graine explicite réside sous `ihash::seed`.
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

### Configuration de compilation

Il est recommandé d'activer les caractéristiques AES matérielles et SIMD de base dans `.cargo/config.toml` à la racine du projet ou de l'espace de travail :

```toml
[target.'cfg(target_arch = "x86_64")']
rustflags = ["-C", "target-feature=+aes,+sse2"]

[target.'cfg(target_arch = "aarch64")']
rustflags = ["-C", "target-feature=+aes,+neon"]
```

Pourquoi est-il nécessaire de l'activer ?

- Rust compile par défaut uniquement sur la base d'instructions la plus basse ; sans `+aes`, le matériel AES est dispatché via une table de pointeurs de fonctions à l'exécution, ce qui empêche le compilateur de l'inliner dans la boucle de sondage de `HashMap` et les sites d'appel pour les clés courtes `<= 128 B`.
- Une fois activé, `0..=128 B` peut être inliné en instructions AES natives à travers les crate ; avec `std` activé, `x86_64` effectue une détection à l'exécution pour `> 128 B` et bascule automatiquement vers `AVX + AES`, `AVX2 + VAES` ou `AVX-512F + VAES`.
- Pénétration matérielle : les processeurs `x86_64` Intel Westmere (2010), AMD Bulldozer (2011) et ultérieurs, ainsi que les `aarch64` des serveurs, postes de travail et mobiles courants, sont tous dotés nativement de l'unité AES matérielle.
- Environnements sans AES matériel : il suffit d'omettre `rustflags` pour basculer automatiquement sur le repli scalaire en table T intégré ; `RISC-V` et `WebAssembly` ne requièrent aucune configuration supplémentaire. Pour l'accélération par vecteurs CPU logiciels purs, activer la fonctionnalité `cpu` et appeler `ihash::cpu`.

## Interface

### Interface par défaut sans graine

- `hash32(data: &[u8]) -> u32`
- `hash64(data: &[u8]) -> u64`
- `hash128(data: &[u8]) -> u128`
- `hash256(data: &[u8]) -> [u8; 32]`
- `hash_xof(data: &[u8], out: &mut [u8])`
- `Stream` : `Stream::new(data)`, `Stream::from_root(root)`, `root()`, `position()`, `seek(pos)`, `fill(out)`, `xor_keystream(buf)` ; implémente `std::io::Read` lorsque `std` est activé
- `IHasher` : `new()`, `finish_u128()`, implémente `core::hash::Hasher`
- `IBuildHasher` : `new()`, `default()` (graine aléatoire indépendante par thread sous `std`, graine de repli `0` sous `no_std`)
- `HashMap<K, V>`, `HashSet<T>`, `Entry`, `OccupiedEntry`, `VacantEntry`, `HashMapExt`, `HashSetExt` (fournis sur la base de `hashbrown` lorsque `std` est activé, prenant en charge `new()` et `with_capacity(cap)`)

### Modules à graine explicite

En transmettant une graine `u64` fixe, appeler la fonction correspondante sous `ihash::seed` :

- `seed::hash32(data, seed)`, `seed::hash64(data, seed)`, `seed::hash128(data, seed)`, `seed::hash256(data, seed)`
- `seed::hash_xof(data, seed, out)`
- `seed::stream(data, seed)`, `seed::keystream(seed)` (dérivé de `hash256(&[], seed)`)
- `seed::hasher(seed)`, `seed::build_hasher(seed)`, `seed::hash_map(seed)`, `seed::hash_set(seed)` (les deux dernières nécessitent `std`)

### Repli purement logiciel et interface C

- `ihash::cpu` (fonctionnalité `cpu` requise) : miroite l'ensemble des fonctions du module racine, `Stream`, `IHasher`, `IBuildHasher`, `HashMap` / `HashSet` (fonctionnalité `std` requise, partageant `HashMapExt` / `HashSetExt` du module racine) et le sous-module `cpu::seed`, et fournit des entrées `*_with_level`, `with_level` et `from_root_with_level` permettant de spécifier un `fearless_simd::Level` pour les fonctions libres, `Stream`, `IHasher`, `IBuildHasher` et la construction de collections avec graine.
- `ihash::c` (nécessite le trait `c`) : exporte les symboles ABI C conformes à l'en-tête [`include/ihash.h`](https://atomgit.com/anydb/alg-hash/blob/main/ihash/include/ihash.h) (`ihash_hash32`, `ihash_hash64`, `ihash_hash128`, `ihash_hash128_out`, `ihash_hash256`, `ihash_hash_xof`, `ihash_xor_stream` et les points d'entrée correspondants `*_seed`) ; il est possible d'exécuter `cargo rustc -p ihash --release --features c --crate-type staticlib` pour construire une bibliothèque statique.

## Interrupteurs de fonctionnalités

- `std` (activé par défaut) : active `HashMap` / `HashSet`, le dispatch d'instructions à l'exécution, `std::io::Read` et les graines aléatoires de table de hachage par thread. Désactivé, l'environnement est `#![no_std]`.
- `cpu` : active l'implémentation AES purement logicielle + repli SIMD de `ihash::cpu`.
- `c` : exporte les symboles C ABI stables de `ihash::c`.

## Sortie extensible et flux adressable

### Cohérence des préfixes et accès aléatoire

Les fonctions de hachage traditionnelles ne renvoient qu'un entier de longueur fixe ; pour obtenir plus d'octets pseudo-aléatoires, il faut souvent recalculer avec un sel. `ihash` étend la sortie en flux d'octets de longueur arbitraire :

- Égalité préfixe bit à bit : les 4, 8, 16 et 32 premiers octets de la sortie de `hash_xof` et de `Stream` sont égaux bit à bit respectivement à `hash32`, `hash64`, `hash128`, `hash256` ; les digests de multiples largeurs pour une même entrée peuvent être prélevés d'un seul coup, sans recalcul.
- Positionnement en temps constant : `Stream::seek(pos)` calcule directement le flux de clé ou le chiffrement par XOR in situ pour un décalage d'octet arbitraire via le numéro de bloc, sans nécessité de générer séquentiellement les octets précédents.

### Cas d'usage

- Dérivation de multiples jeux de paramètres à partir d'un seul digest : un calcul de `hash256` ou une lecture de `hash_xof` permet de découper les indexes, tables de poids ou vecteurs d'initialisation d'un filtre de Bloom.
- Obscurcissement par tranches en flux et lecture concurrente : plusieurs threads partagent le même nœud racine 256 bits, effectuent `seek` vers leurs propres décalages et exécutent `xor_keystream` en parallèle.
- Tests de charge déterministes et génération de corpus : génération en flux via `Stream` de charges pseudo-aléatoires reproductibles de l'ordre du Go, évitant la préallocation de mémoire en bloc.

`Stream` est conçu pour l'obfuscation de flux haute vitesse non cryptographique ; si des garanties de confidentialité cryptographique et de résistance aux attaques sont requises, un ensemble de primitives cryptographiques standard doit être utilisé.

## Comparaison de choix

Lors du choix, outre le débit, il faut également évaluer la largeur de sortie, la cohérence entre plateformes et la taille de la structure.

### Largeur de sortie et extension en flux

| Algorithme | Largeur de sortie (bits) | Sortie étendue | Accès aléatoire au flux de sortie |
| -------- | ------------------- | -------- | -------------- |
| ihash      | 32 / 64 / 128 / 256      | Oui            | Oui                               |
| gxhash     | 32 / 64 / 128            | Non            | Non                               |
| lanehash   | 64 / 128                 | Non            | Non                               |
| xxh3       | 64 / 128                 | Non            | Non                               |
| foldhash   | 64                       | Non            | Non                               |
| ahash      | 64                       | Non            | Non                               |
| fxhash     | 32 / 64                  | Non            | Non                               |

Les largeurs 32 / 64 bits conviennent aux tables de hachage en mémoire et au calcul de reste par tranches ; pour l'adressage par contenu persistant, la déduplication par blocs de contenu ou les caches d'objets à l'échelle du milliard, il est conseillé d'utiliser 128 / 256 bits.

`ihash` supprime les tours de la moitié haute via un paramètre générique de constante temps de compilation, réduisant à zéro l'overhead de tours supplémentaires pour les appels en digest court.

### Cohérence interplateforme et environnement d'exécution

| Algorithme | Cohérence inter-plateformes                      | Repli sans AES matériel | `#![no_std]` |
| -------- | -------------------- | --------------- | ------------ |
| ihash      | Matériel / logicielle / scalaire                 | Oui                     | Oui          |
| gxhash     | Cohérent entre matériels de même version majeure | Échec de compilation    | Oui          |
| lanehash   | Cohérence inter-plateformes                      | Oui                     | Oui          |
| xxh3       | Cohérence inter-plateformes                      | Oui                     | Oui          |
| foldhash   | Non garanti                                      | Oui                     | Oui          |
| ahash      | Non garanti                                      | Oui                     | Oui          |
| fxhash     | Non garanti                                      | Oui                     | Oui          |

`foldhash`, `ahash` et `fxhash` sont conçus pour les tables de hachage en mémoire monoproces ; ils ne garantissent pas l'égalité des digests entre architectures ; la validation d'index persistants et le partage de cache multi-terminal exigent une cohérence bit à bit multiplateforme.

### Taille de l'état et surcharge de la table de hachage

Les tailles de structures des hacheurs de flux et des états de graine de table de chaque bibliothèque pour une cible 64 bits (unité : octets ; `ahash` en régression logicielle a un état de flux de 32 octets, 48 octets avec AES matériel `x86_64` ; `xxh3` avec graine/clé personnalisée porte le constructeur et l'état de flux à 216 et 576 octets respectivement) :

| Algorithme | État en flux | État de graine de table |
| -------- | -------: | ---------: |
| ihash      |            8 |                       8 |
| gxhash     |           16 |                      16 |
| lanehash   |           48 |                      24 |
| xxh3       |          384 |                       0 |
| foldhash   |           48 |                       8 |
| ahash      |           32 |                      32 |
| fxhash     |            8 |                       0 |
| std        |           72 |                      16 |

`IBuildHasher` et `IHasher` n'occupent que 8 octets chacun, réduisant l'empreinte mémoire des métadonnées lors de la maintenance de nombreuses petites tables, et le chemin critique peut rester dans un unique registre général de 64 bits.

${ ./bench/quality.md }

## Principes de conception

`ihash` combine la diffusion par tour AES en instruction unique de [gxhash](https://docs.rs/gxhash), les bandes parallèles multi-voies de [lanehash](https://crates.io/crates/lanehash) et le repli d'état en registre unique de [foldhash](https://docs.rs/foldhash), garantissant qu'au moins une transformation d'état AES est appliquée pour chaque 16 octets d'entrée.

À la compilation, une graine principale fixe génère via `SplitMix64` toutes les constantes de tour et les 16 clés initiales, empaquetées dans la table de constantes en lecture seule `TBL` alignée sur 64 octets ; pour le chemin rapide sans graine, `TBL` pré-déplie `sv0 = F(fin_li[6])` et les clés pré-XOR `lane_sv0_li[i] = lane_li[i] ^ sv0`, éliminant la génération de graine à chaque appel.

Dans la suite, `F(x) = MixColumns(ShiftRows(SubBytes(x)))` désigne une tour AES complète sans clé, `FL(x) = ShiftRows(SubBytes(x))` désigne la dernière tour AES sans mélange de colonnes, `+` représente l'addition vectorielle avec retour en boucle de deux canaux de 64 bits `u64x2::wrapping_add`, et la clé de longueur diffusée sur quatre colonnes est notée `lk = [len32; 4]` (pour `> 2048 B`, les 32 bits supérieurs sont pliés en `(len as u32) ^ ((len >> 32) as u32)`).

### Absorption par paliers

| Plage de longueur | Voies parallèles | Structure d'absorption et de mélange                                                                                                                                                                                                                                                                                                                                                                            |
| -------------- | -------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0..=16 B`        |                1 | Chargement bloc entier de `16 B`, double 8 B aux extrémités pour `8..=15 B`, double 4 B aux extrémités pour `4..=7 B`, échantillonnage `[0, len >> 1, len - 1]` pour `1..=3 B`, vecteur nul pour `0 B` ; avec graine, déplier d'abord `sv = F([seed, seed] ^ c)`, calculer `u = F(F(b ^ sv) ^ lk)`, puis sortie en avant `lo = F(u) + u`                                                                        |
| `17..=32 B`       |                2 | Deux voies parallèles absorbent 16 B aux extrémités donnant `a = F(b0 ^ k0)` et `c = F(b1 ^ k1)` ; la voie 0 mélange d'abord `lk` et passe une ronde de `F` avant fusion avec la voie 1 : `u = F(F(a ^ lk) ^ c)`, sortie en avant `lo = F(u) + u`                                                                                                                                                               |
| `33..=64 B`       |                4 | Quatre voies parallèles absorbent 32 B aux extrémités (`[ptr, ptr+16, end-32, end-16]`) donnant `l_i = F(b_i ^ key_i)`, puis passage au finaliseur asymétrique à 4 voies                                                                                                                                                                                                                                        |
| `65..=128 B`      |                4 | Première ronde : absorption par quatre voies des 64 B initiaux `head[0..4]` ; deuxième ronde : la voie `i` absorbe une ronde `F` avec pour entrée le slot symétrique `tail[i ^ 2] + head[i ^ 2]` (`tail = end - 64`), sans ronde AES supplémentaire, éliminant l'annulation de différentielles sur clés creuses et octets superposés                                                                            |
| `129..=512 B`     |                4 | `129..=192 B` emprunte le chemin rapide à 3 bandes ; le reste est absorbé par bandes de 64 B en alternance ordre normal et échange de demi-slots `i ^ 2`, avec traitement de la queue `end - 128` et `end - 64` puis réduction                                                                                                                                                                                  |
| `513..=2048 B`    |                8 | Pas de 128 B, absorption par demi-groupes de 64 B alternés ; la queue effectue un échange de slots 32 B `i ^ 2` à `end - 128`, réduction par `p_i = F(A_i) ^ A_{i+4}` (`A_i` étant l'état après absorption de chaque voie) vers 4 voies                                                                                                                                                                         |
| `> 2048 B`        |               16 | Bandes de 256 B en alternance inter-groupes (échange de demi-groupes `lo`/`hi`) et absorption en ordre normal, lecture toujours en adresse croissante ; sur `x86` / `x86_64`, pré-chargement du cache L1 à 768..1152 B anticipativement pour `> 32 KiB` ; la queue `end - 256` effectue un échange de groupes et un repli à deux niveaux (`m_i = F(A_i) ^ A_{i+8}`, puis `p_i = F(m_i) ^ m_{i+4}`) vers 4 voies |

### Finalisation asymétrique et dérivation haute

L'état 4 voies `[l0, l1, l2, l3]` entre dans le finaliseur asymétrique qui élimine les annulations linéaires de colonnes isomorphes et les discrimineurs de troncature :

1. La voie 0 exécute la dernière tour sans mélange de colonnes puis XOR avec la voie 2 : `q0 = FL(l0 ^ lk) ^ l2` (une seule instruction `aese` sur `aarch64` évite `aesmc` ; une seule instruction `aesenclast` sur `x86`).
2. La voie 1 passe par une tour `F` puis effectue une addition vectorielle 64 bits avec la voie 3 avant d'entrelacer les moitiés basse et haute par octet : `q1 = zip_u8(F(l1) + l3)`, brisant l'alignement des colonnes et l'annulation par XOR.
3. Fusion des deux branches et sortie des 128 bits bas via un avant-couplage arithmétique de Davies-Meyer : `s = F(q0) ^ q1`, `u = F(s)`, `lo = F(u) + u`.

La moitié haute 256 bits `hi` est activée à la demande par le paramètre générique de constante `const HI: bool` (suppression à la compilation à coût nul pour `hash32` / `hash64` / `hash128`) ; elle est dérivée de `lo`, de l'état de mélange `mix` (finaliseur 4 voies : `q1` ; `0..=16 B` : `sv` ; `17..=32 B` : sortie de la voie 1 `c`), de la clé de longueur `lk` et des constantes de finalisation par 3 tours AES en série : `hi = F(F(F(lo ^ (mix ^ c1)) ^ lk) ^ c2)`.

### Sortie étendue et chiffrement de flux

`hash_xof` et `Stream` utilisent les 32 octets de la sortie de `hash256` comme nœud racine `root` :

- Pour les décalages `0..32`, la copie ou le XOR de la tranche correspondante de `root` est effectué directement, garantissant la cohérence du préfixe bit à bit avec `hash32` / `hash64` / `hash128` / `hash256`.
- À partir du 32ᵉ octet, 3 tours d'AES-CTR simplifié sont exécutés par blocs de 16 octets : le numéro de bloc `blk = (pos - 32) / 16` construit le compteur `(blk, blk.wrapping_mul(M_CTR))`, de `root` et des constantes de flux sont dérivés 3 jeux de clés de tour `rk0 = root[0..16] ^ F(root[16..32] ^ STREAM_KEY)`, `rk1 = root[16..32] ^ STREAM_FIN`, `rk2 = root[0..16] ^ STREAM_KEY`, puis après 2 tours de `F` et 1 tour de `FL`, la sortie est produite par XOR final avec `rk0`.
- Le parcours matériel calcule en parallèle selon 8 voies de 128 bits (`aarch64` NEON / `x86_64` AES-NI), 4 voies de 128 bits (`x86` 32 bits) ou 4 voies de vecteurs larges (`VAES256` 8 blocs par itération, `VAES512` 16 blocs par itération), avec prise en charge directe de sauts à décalage arbitraire.

### Adaptation matérielle et repli logiciel

- Fusion AES à double sémantique : à la compilation, `AesMode` distingue `PreXor` (macro-fusion `aese + aesmc` native sur `aarch64` et table T scalaire) et `PostXor` (`aesenc` / `aesenclast` native sur `x86` / `x86_64`) ; le chemin critique n'introduit aucune instruction XOR supplémentaire.
- Inlining statique et dispatch à l'exécution : sous `std`, dispatch à la demande vers `AVX-512F + VAES`, `AVX2 + VAES`, `AVX + AES`, `SSE2 + AES`, `ARMv8 AES + NEON` ou table T scalaire ; sur `x86` / `x86_64` avec `+aes,+sse2` à la compilation, `0..=128 B` sont inlinés directement, tandis que `> 128 B` restent détectés à l'exécution et basculent automatiquement vers un backend plus large.
- Vecteurs logiciels purs ([ihash::cpu](https://atomgit.com/anydb/alg-hash/tree/main/ihash/src/cpu)) : pour `<= 128 B`, utilisation d'une table T scalaire 4 × 1 Ko alignée sur 64 octets ([soft.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/src/arch/soft.rs)) ; pour `129..=2048 B`, partitionnement en bandes de 4 ou 8 voies ; pour `> 2048 B`, rotation in situ de 16 états par lots de 32 paires de bandes agissant sur 4 tranches d'état de 64 o, afin d'éliminer le débordement des registres ; pour les sorties en flux de `>= 64 B`, 3 passes SIMD CTR en parallèle sur 4 blocs ; le dispatch sans condition de compilation par plateforme repose sur [fearless_simd](https://docs.rs/fearless_simd) : les backends de recherche à octets larges (NEON `TBL4`, AVX-512, WASM) utilisent des S-box sur table complète, AVX2 / SSE4.2 utilisent une recherche hiérarchique sur le corps composé `GF((2^4)^2)`, et en l'absence de permutation d'octets matérielle, le repli automatique sur la table T scalaire est effectué, les résultats restant strictement identiques bit à bit.

### État de table de hachage et isolation de graine

`IHasher` comprime l'état de flux en un unique `u64` de 8 octets : les entiers de longueur fixe et les écritures de tranches `0..=64 B` passent par le chemin rapide de multiplication pliante 64×64→128 bits ; les écritures de tranches `> 64 B` replient sur le chemin principal AES 64 bits (la sortie 128 bits `finish_u128` effectue une multiplication pliante supplémentaire sur l'état pour générer les 64 bits supérieurs).

Lorsque `std` est activé, `IBuildHasher::default()` exécute un pas d'avancement au ratio d'or sans verrou sur les emplacements de graines initialisés par le `RandomState` local au thread, puis combine et dérive une graine indépendante pour chaque table, permettant de résister aux inondations de hachage inter-clés et inter-tables tout en conservant un état de 8 octets (voir [adversarial.rs](https://atomgit.com/anydb/alg-hash/blob/main/ihash/tests/adversarial.rs) pour les tests de référence).

${ ./bench/detail.md }
