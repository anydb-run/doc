# ultra_loglog

Bibliothèque d'estimation de cardinalité UltraLogLog compatible `no_std` et `alloc`, implémentant le codage de registres sur 8 bits et l'estimateur FGRA à forme fermée proposés par Otmar Ertl au VLDB 2024.

Utilise [fearless_simd](https://crates.io/crates/fearless_simd) pour accélérer la fusion de registres par vectorisation, [libm](https://crates.io/crates/libm) pour les calculs mathématiques sans bibliothèque standard et [ihash](https://crates.io/crates/ihash) pour le hachage par défaut des octets.

## Évaluations de performance

Résultats mesurés des tests de référence exécutés en mode release sur Apple Silicon ci-dessous.

Débit de fusion (vectorisé vs implémentation de référence scalaire) :

- `p=10` (registres de 1024 octets) : vectorisé `91.5 ns` (`11.19 GB/s`), scalaire `941.9 ns`, accélération `10.30x`
- `p=12` (registres de 4096 octets) : vectorisé `370.9 ns` (`11.04 GB/s`), scalaire `4150.9 ns`, accélération `11.19x`
- `p=14` (registres de 16384 octets) : vectorisé `1488.4 ns` (`11.01 GB/s`), scalaire `26190.1 ns`, accélération `17.60x`

Débit d'insertion unitaire et par lot (déroulé 4 voies, 1 million de hachages aléatoires sur 64 bits) :

- `p=10` : unitaire `1.75 ns/op` (`570.5 M/s`), lot `1.59 ns/op` (`630.5 M/s`)
- `p=12` : unitaire `2.32 ns/op` (`431.2 M/s`), lot `2.16 ns/op` (`463.4 M/s`)
- `p=14` : unitaire `3.79 ns/op` (`263.6 M/s`), lot `3.44 ns/op` (`290.7 M/s`)

Évaluation de la précision (cardinalité `100000`, 256 essais indépendants) :

- `p=10` (mémoire 1024 octets) : biais moyen `-0.034%`, erreur standard relative mesurée `2.304%`, valeur théorique `2.444%`, valeur théorique HyperLogLog à mémoire équivalente `3.250%`
- `p=12` (mémoire 4096 octets) : biais moyen `-0.162%`, erreur standard relative mesurée `1.200%`, valeur théorique `1.222%`, valeur théorique HyperLogLog à mémoire équivalente `1.625%`

## Fonctionnalités

- La plage du paramètre de précision est restreinte à `4..=20` ; une erreur est renvoyée explicitement en cas de dépassement de plage ou de discordance de précision
- Un registre sur un octet est codé sous la forme `(k << 2) | h` ; `0` désigne un slot vide, les 6 bits les plus significatifs enregistrent le rang principal et les 2 bits les moins significatifs le bit historique secondaire
- L'insertion et la fusion partagent un même jeu de règles de transfert de registres, satisfaisant aux propriétés de commutativité, d'associativité et d'idempotence
- Le noyau de fusion est implémenté en instructions vectorielles sans branchement et est équivalent octet par octet à l'implémentation de référence scalaire
- Format de sérialisation intégré avec nombre magique, version, champs réservés et validation de légitimité des registres ; supporte l'estimation directe via une vue empruntée sans copie
- Implémentation en Rust entièrement sûre, sans bloc `unsafe`

## Démonstration d'utilisation

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Écrit un ensemble de clés en intersection dans deux croquis indépendants.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Utilise la fusion vectorisée des registres.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Sérialise puis valide et lit via une vue empruntée sans copie.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Description de l'interface

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN` : constantes de bornes de précision et de longueur d'en-tête de sérialisation
- `UltraLogLog` : croquis d'estimation de cardinalité mutable, fournissant `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef` : vue en lecture seule sans copie sur les octets sérialisés, fournissant `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes` : fonction de fusion in place des octets de registres basée sur des instructions vectorielles
- `merge_bytes_scalar`, `merge_reg_scalar` : fonctions de fusion scalaires de référence, utilisées pour la validation d'équivalence et les évaluations comparatives
- `Error` : enum d'erreurs renvoyée en cas d'échec de validation des paramètres, de fusion ou de désérialisation, implémentant `Display` et `core::error::Error`
