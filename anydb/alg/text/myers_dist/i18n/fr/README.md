# myers_dist

Bibliothèque de distance d'édition parallèle sur bits de Myers et de distance de Levenshtein pondérée en bande d'Ukkonen, compatible `no_std`, intégrant un découpage des préfixes et suffixes partagés basé sur [fearless_simd](https://crates.io/crates/fearless_simd).

Les scénarios à coût unitaire empruntent le chemin parallèle sur bits de Myers, tandis que les scénarios avec poids personnalisés non négatifs et troncature par seuil empruntent la programmation dynamique asymétrique en bande d'Ukkonen ; la sémantique reste cohérente avec `levenshtein` et `levenshtein_less_equal` de PostgreSQL.

## Évaluation des performances

L'environnement de test est un Apple M2 Max ; les mesures réelles sont effectuées à l'aide du profil `bench` (optimisation activée lors de l'édition de liens complète), et les empreintes de tous les chemins sont identiques.

- Longueur ASCII 16 : Myers 63,12 ns, programmation dynamique scalaire 250,68 ns (accélération de 3,97 fois)
- Longueur ASCII 64 : Myers 277,41 ns, programmation dynamique scalaire 3581,13 ns (accélération de 12,91 fois)
- Longueur ASCII 128 : Myers 857,79 ns, programmation dynamique scalaire 18604,90 ns (accélération de 21,69 fois)
- Longueur ASCII 255 : Myers 2176,60 ns, programmation dynamique scalaire 69448,55 ns (accélération de 31,91 fois)
- Longueur Unicode 16 : tranche de caractères 80,02 ns, chaîne 122,71 ns, programmation dynamique scalaire 337,07 ns (accélération de 4,21 fois)
- Longueur Unicode 64 : tranche de caractères 369,12 ns, chaîne 650,58 ns, programmation dynamique scalaire 4393,22 ns (accélération de 11,90 fois)
- Longueur Unicode 128 : tranche de caractères 1620,96 ns, chaîne 1163,87 ns, programmation dynamique scalaire 18795,30 ns (accélération de 11,60 fois)
- Longueur Unicode 255 : tranche de caractères 3309,11 ns, chaîne 4949,59 ns, programmation dynamique scalaire 72872,69 ns (accélération de 22,02 fois)
- Préfixe partagé de 256 octets (désaccord à la position 240) : chemin vectoriel 6,69 ns, chemin scalaire 95,93 ns (accélération de 14,33 fois)

## Fonctionnalités

- Les préfixes et suffixes partagés sont d'abord découpés par SIMD ; les chaînes UTF-8 convergent aux frontières de caractères, réduisant ainsi la longueur des calculs principaux.
- Le coût unitaire utilise l'algorithme parallèle sur bits de Myers : les entrées courtes empruntent le chemin à un seul mot, les entrées de taille moyenne utilisent des blocs multi-mots sur la pile, et les entrées très longues reviennent à une allocation sur tas lorsque `alloc` est activé.
- Prend en charge des poids d'insertion, de suppression et de substitution non négatifs arbitraires ainsi que la troncature par seuil ; la bande est contrainte par le décalage diagonal réel, et les cas de coût nul ou de poids asymétriques sont traités correctement.
- Implémentation Rust purement sûre, sans `unsafe` ; même avec `alloc` désactivé, le code peut s'exécuter sans allocation tant que la capacité de la pile le permet.

## Exemple d'utilisation

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Distance d'édition d'octets à coût unitaire (Myers parallèle sur bits).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Longueur du préfixe et du suffixe partagés via SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Distance d'édition Unicode pour les chaînes UTF-8.
  let d_uni = try_edit_str("préfixe_test_chinois_甲乙丙_suffixe", "préfixe_test_chinois_甲丁丙戊_suffixe").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Distance de Levenshtein pondérée conforme à la sémantique de PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Refuse les poids négatifs.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Description des interfaces

- `Cost` : structure de poids d'opération non négatifs, comprenant les champs `ins`, `del`, `sub` ainsi que `UNIT`, `new`, `try_new`, `is_unit`.
- `Error` : énumération d'erreurs couvrant `NegativeCost`, `InputTooLong`, `Overflow`, implémentant `Display` et `core::error::Error`.
- `edit_bytes` : distance d'édition de tranches d'octets à coût unitaire (nécessite l'activation de la fonctionnalité `alloc`).
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str` : distances d'édition à coût unitaire pouvant renvoyer une erreur, compatibles avec les appels `no_std` sans allocation.
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str` : distances d'édition pondérées précises avec des poids non négatifs arbitraires.
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal` : distances d'édition pondérées avec troncature par seuil, renvoyant `min(distance, max_d + 1)`.
- `common_prefix_len`, `common_suffix_len` : calculent la longueur du plus long préfixe et du plus long suffixe partagés à l'aide d'instructions vectorielles.
