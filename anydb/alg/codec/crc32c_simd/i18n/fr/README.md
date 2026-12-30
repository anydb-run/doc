# crc32c_simd

Bibliothèque de checksum Castagnoli accélérée par le matériel, prenant en charge le calcul incrémental en flux sans allocation et un repli sécurisé piloté par table en environnement sans bibliothèque standard.

## Fonctionnalités principales

- Chemin rapide par instructions matérielles : sur aarch64, trois instructions CRC parallèles et fusion d'une table de décalage à la compilation ; sur x86_64, trois instructions SSE4.2 combinées à une détection des fonctionnalités à l'exécution pour une répartition automatique.
- Repli sécurisé à la compilation : sur les cibles ne prenant pas en charge l'accélération matérielle ou ayant désactivé les fonctionnalités std, bascule automatiquement vers une implémentation par table de recherche à huit tranches générée à la compilation.
- Interface en flux sans allocation : propose un calcul unique crc32c, un calcul incrémental continu crc32c_append et une machine à états réutilisable Crc32cHasher.

## Démo d'utilisation

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Calcul unique d'un vecteur de test standard
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Le calcul incrémental par segments donne le même résultat que l'hasher en flux
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
