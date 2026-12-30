# xor_filter

Filtre Binary Fuse statique, destiné à la couche de filtrage des partitions SST dans un LSM.

À l'écriture, les clés sont hachées en `u64` pour construire la table ; à la lecture, seule une réponse « n'existe pas » ou « pourrait exister » est renvoyée, sans faux négatif. Les 8 bits de fingerprint représentent environ 9 bits/clé pour 1 million de clés, avec un taux de faux positif d'environ 0,4 % et 3 accès mémoire par requête.

Ne dépend pas de `std`, utilise uniquement `alloc`. Le filtre n'est pas auto-descriptif : le descripteur, le nombre de clés et le tableau de fingerprints constituent l'intégralité du contenu. La magice, l'en-tête, l'ordre des octets et la somme de contrôle relèvent du slot de page SST externe. Le côté lecture peut directement emprunter les fingerprints présents dans le bloc de cache, sans décodage complet du filtre.

## Performance

1 million de clés, 100 000 requêtes, Apple M2 Max, build release. Le tableau de vitesses est exprimé en débit, en millions d'opérations par seconde ; plus c'est élevé, mieux c'est. Le tableau mémoire reste meilleur quand c'est bas. Le chemin pre-hash reçoit un `u64` déjà calculé par la couche supérieure ; le chemin ihash key part des clés brutes.

<!-- BENCH:BEGIN -->

![Comparaison de performances](https://x-0.kdns.fr/JED0NN73qTYN60BF8-N0tUQArg1ZSz6L0ghROQ5J2S0)

| Implémentation | Construction M clés/s | Hit M requêtes/s | Miss M requêtes/s |
| --- | ---: | ---: | ---: |
| xor_filter (pré-hachage) | 40.73 | 1027.24 | 974.19 |
| xor_filter (ihash key) | 27.12 | 474.63 | 474.41 |
| xor_filter (vue en cache) | — | 1027.25 | 973.41 |
| xorf BinaryFuse8 | 45.69 | 453.95 | 453.20 |
| xorfilter-rs Fuse8 | 46.11 | 481.17 | 480.61 |

| Implémentation | bits/clé | Taux de faux positif | Mémoire |
| --- | ---: | ---: | ---: |
| xor_filter (pré-hachage) | 9.04 | 0.401% | 1104.0 KB |
| xorf BinaryFuse8 | 9.04 | 0.396% | 1104.0 KB |
| xorfilter-rs Fuse8 | 9.04 | 0.384% | 1104.1 KB |

<!-- BENCH:END -->

### Comparaison de l'accélération vectorielle multiplateforme

Testé sur un Apple M2 Max avec `cargo +nightly bench -p xor_filter --bench simd` (262 144 clés, 100 000 requêtes, résultats strictement identiques pour tous les chemins vectoriels et scalaires) :

- `FastLocalBloom` (cas positif) : scalaire 197,35 M requêtes/s, vectoriel 368,69 M requêtes/s, par lots 405,07 M requêtes/s
- `FastLocalBloom` (cas négatif) : scalaire 72,76 M requêtes/s, vectoriel 379,43 M requêtes/s, par lots 429,46 M requêtes/s
- `Ribbon` (7 bits, cas positif) : scalaire 22,09 M requêtes/s, vectoriel 93,79 M requêtes/s, par lots 110,89 M requêtes/s
- `Ribbon` (7 bits, cas négatif) : scalaire 22,57 M requêtes/s, vectoriel 93,92 M requêtes/s, par lots 112,53 M requêtes/s
- `Ribbon` (8 bits, cas positif) : scalaire 26,56 M requêtes/s, vectoriel 175,78 M requêtes/s, par lots 247,82 M requêtes/s
- `Ribbon` (8 bits, cas négatif) : scalaire 26,70 M requêtes/s, vectoriel 175,50 M requêtes/s, par lots 253,93 M requêtes/s
- `Bf8` (détection par lots) : cas positif 1 046,87 M requêtes/s, cas négatif 982,24 M requêtes/s

« Pre-hash » signifie que l'entrée est déjà un `u64` issu de `ihash::hash64` ; le filtre n'effectue qu'une rotation de bits par seed, sans calculer le hash complet. Pour la comparaison avec `xorf` et `xorfilter-rs`, regardez cette ligne : les trois ne testent que le filtre lui-même. « ihash key » inclut le coût de hash de chaque clé et représente le temps de bout en bout depuis les bytes bruts de la clé jusqu'au filtre.

Le chemin de requête effectue, par clé, 3 lectures de fingerprint, 3 XOR et une comparaison, sans branche. La requête par lot de 4 intercale les 12 lectures ; pour les petites partitions résidant en L1, c'est environ 10 % plus rapide que les requêtes individuelles.

À la construction, le tableau de fingerprints est initialisé à zéro ; les slots non assignés restent 0, ce qui évite un remplissage complet du tableau. En cas d'échec de construction, jusqu'à 1 000 retentes ; à chaque tentative, seul le tableau de compteurs, les marqueurs d'occupation de slots et le tableau de fingerprints sont réinitialisés, sans réallocation.

À la construction de partitions : 4K clés ≈ 11 bits/clé, 32K clés ≈ 9,75 bits/clé, 64K clés ≈ 9,5 bits/clé, 1M clés ≈ 9,0 bits/clé ; le débit de requêtes de 4K à 64K reste essentiellement inchangé. Le stockage contigu convient à 64K clés ; avec des slots de 4 KiB, on retient 32K clés, la fenêtre de sondage de 3 KiB traverse au maximum 2 slots, et 64K traverse toujours 2 slots.

Les comparaisons portent sur [xorf 0.13](https://crates.io/crates/xorf) et [xorfilter-rs 0.5.1](https://crates.io/crates/xorfilter-rs). `Xorfilter` 0.2.2 et `xorfilter-rs` utilisent le même nom de crate ; `fusefilter` 0.1.0 ne compile pas sur la nightly actuelle. Les deux n'ont pas été inclus dans le benchmark automatique.

`./bench.sh` lance Criterion, lit `target/criterion`, génère le SVG et remplace le tableau et l'image ci-dessus. En cas d'échec d'upload, le fichier local `i18n/zh/bench.svg` est conservé.

## Utilisation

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

La même clé doit utiliser la même fonction de hash à l'écriture et à la requête. L'interface clé utilise `ihash::hash64`. Si la couche supérieure a déjà calculé ce hash, utilisez l'interface pre-hash pour le réutiliser et éviter un second calcul.

## Interface

### Construction

- `Bf8::from_keys(&keys)` : accepte des clés brutes, hachage interne via `ihash::hash64`, tri et déduplication.
- `Bf8::try_from_hashes(&hash_li)` : accepte des hashes dans n'importe quel ordre, tri et déduplication internes, adapté au cas où la couche supérieure a déjà calculé les hashes.
- `Bf8::from_sorted_hashes(&hashes)` : exige un ordre strictement croissant, évite le tri et la copie, adapté aux hashes déjà triés à la phase de construction SST.
- `Bf8::from_parts(n, seed, seg_len, seg_count_len, fingerprint_li)` : reconstruit un filtre owned à partir du descripteur et des fingerprints détenus par l'appelant. L'appelant doit d'abord vérifier le crc32 externe et la longueur.
- `Scratch::with_capacity(key_n)` réserve un tampon réutilisable. `from_keys_with`, `try_from_hashes_with`, `from_sorted_hashes_with` réutilisent le même tampon pour éviter la réallocation des arrays de peeling à chaque partition. Le tampon n'est pas sérialisé ; le tableau de construction pur fait environ 26 octets/clé, environ 34 octets/clé avec le buffer de hash.
- `FastLocalBloomBuilder::with_key_count(key_cnt)` (ou `with_key_count_and_bits`) : constructeur de filtre de Bloom par blocs alignés sur 64 octets, destiné à une construction en un seul passage en flux continu ; `push_hash` définit directement les bits sans mettre en cache le tableau complet des hachages, `finish()` renvoie `None` en cas d'entrée vide, et `byte_len_for_keys` permet d'estimer à l'avance le nombre d'octets à allouer.

### Requête

- `contains(hash)` : requête sur un `u64` déjà haché, ne re-hache pas.
- `contains_key(key)` : requête sur une clé brute, hachage interne via `ihash::hash64`.
- `contains_keys(keys, out)` : requête par lot sur des clés brutes, chaque clé est hachée une seule fois, intercalage par 4.
- `contains_batch(hashes, out)` : requête par lot sur des valeurs pre-hash, résultats écrits dans `out`.
- `contains_batch_vec(hashes)` : requête par lot sur des valeurs pre-hash, renvoie un nouveau `Vec<bool>`.

Les interfaces par lot ne traitent que le préfixe commun de `keys` et `out` ; les éléments excédentaires conservent leur valeur initiale.

### Emprunt et reconstruction

- `as_ref()` : emprunt sans copie du filtre.
- `Bf8Ref::from_parts(n, seed, seg_len, seg_count_len, &fingerprint_li)` : reconstruit une vue à partir du descripteur et de la tranchée de fingerprints dans le bloc de cache ; ne vérifie que la disposition et la longueur.
- `Filter::from_parts` reçoit un `Vec`, `Ref::from_parts` reçoit une tranchée ; le premier possède les fingerprints, le second les emprunte.
- `desc()` renvoie un `Desc`, `fingerprint_li()` renvoie le tableau de fingerprints brut.

`Bf8`, `Bf16`, `Bf32`, `Bf64` sont des alias pour quatre largeurs de fingerprint. `Bf8` par défaut ; pour un taux de faux positif plus bas, utilisez `Bf16`, environ 18 bits/clé, taux de faux positif d'environ 0,0015 %.

### Sondage par slots

Le tableau de fingerprints SST peut être stocké dans des slots bruts de 4 KiB non contigus. Dans ce cas, on ne construit pas de `Ref`, on sonde directement avec `Desc` :

- `Desc::probe::<T>(hash)` renvoie `Probe { fingerprint, index_li }`, les trois indices tombent dans trois segments contigus, fenêtre de `3 * seg_len`.
- La couche de stockage calcule l'offset en octets via `index * size_of::<T>()`, puis divise par `slot_bytes` pour obtenir le numéro de slot et l'offset intra-slot ; seuls les slots couvrant la fenêtre sont chargés (1 à 2 pour 32K, au maximum 3 pour 64K), le crc du slot est vérifié avant de lire les trois fingerprints et de faire le XOR.
- `Desc::fingerprint_len()` renvoie le nombre total de fingerprints, utilisé pour vérifier la couverture des slots.

En Bf8, une partition de 32K clés a un `seg_len` de 1024, fenêtre de 3 KiB, traversant au maximum 2 slots de 4 KiB ; une partition de 64K clés a une fenêtre de 6 KiB, traversant toujours 2 slots (en Bf16, fenêtre de 12 KiB, 3 slots).

### Métadonnées

- `len()` : nombre de hashes insérés.
- `is_empty()` : le filtre est vide ou non.
- `bits_per_key()` : nombre de bits de fingerprint par clé.
- `bytes()` : nombre d'octets du tableau de fingerprints, en excluant l'en-tête et la somme de contrôle externes.

## Format exposé

Le filtre n'écrit ni en-tête ni magice. Le slot de page SST externe gère kind, numéro de partition, longueur et crc32 ; le même ensemble de fingerprints peut donc être placé dans une page SST, un cache ou un mmap, sans décodage supplémentaire.

- `Desc` : `seed`, `seg_len`, `seg_count_len`
- `n` : nombre de hashes insérés
- Tableau de fingerprints : `seg_count_len + 2 * seg_len` éléments, largeur 8, 16, 32 ou 64 bits
- Ordre des octets et intégrité : déterminés par la couche externe ; l'écriture et la lecture doivent être cohérentes

La longueur du tableau de fingerprints est déterminée de manière unique par le descripteur. `seg_len` est une puissance de 2 ≥ 4, maximum 1 048 576 ; `seg_count_len` est un multiple entier de `seg_len`.

Filtre vide : `n` vaut 0, le tableau de fingerprints est vide, la requête reste possible.

## Échec de construction et corruption

La construction Binary Fuse peut échouer sur des entrées extrêmes et renvoyer `Error::BuildFailed`, sans panic. En cas d'échec de construction d'une partition, diviser la partition en deux et reconstruire ; si l'échec persiste, ne pas construire de filtre pour cette partition et le chemin de lecture consultera directement les pages de données. Pas de repli sur Bloom.

La corruption du contenu des fingerprints ne peut pas être détectée par la vérification de disposition. Le côté lecture doit d'abord vérifier le crc32 externe, puis appeler `Ref::from_parts` ; en omettant la vérification, une clé présente pourrait être jugée absente. Incohérence de disposition : renvoi de `Error::InvalidLayout` ou `Error::LengthMismatch`.

L'implémentation dépend de [fearless_simd](https://crates.io/crates/fearless_simd), [libm](https://crates.io/crates/libm), [thiserror](https://crates.io/crates/thiserror) et [ihash](https://crates.io/crates/ihash), tous compatibles avec `no_std`. Lorsque la fonctionnalité `std` est activée, `FastLocalBloom`, `FastBloom` et `Ribbon` activent automatiquement l'accélération vectorielle multiplateforme via `fearless_simd` ; sinon, ils reviennent à une implémentation scalaire.
