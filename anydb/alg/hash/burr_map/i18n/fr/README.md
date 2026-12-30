# burr_map

Implémentation de Bumped Ribbon Retrieval (BuRR) pour correspondances clé-valeur statiques en lecture seule, avec stockage de valeurs de largeur arbitraire (1 à 64 bits), un coût en espace proche de la borne informationnelle, des vues sans copie ne requérant aucun alignement, et des requêtes de produit scalaire vectoriel par bandes sur GF(2) basées sur `fearless_simd`.

${ ./bench.md }

## Fonctionnalités

- Implémentation purement `no_std` + `alloc`, sans code `unsafe`
- Utilise un système linéaire en bandes multicouches et un seuil de débordement par compartiment (bump threshold) ; les termes excédentaires sont placés dans une zone de repli ordonnée et exacte, garantissant la construction réussie d'un ensemble de clés uniques
- Les valeurs écrites sont automatiquement masquées selon la largeur de bits ; pour une clé absente, la requête renvoie une valeur arbitraire de même largeur
- Format de sérialisation strictement versionné ; au décodage, le nombre magique, la version, la largeur de bits, le layout, les bits de remplissage et la redondance finale sont intégralement vérifiés, avec emprunt sans copie à partir de n'importe quelle tranche d'octets, quel que soit l'alignement
- Pour les largeurs de bits couramment alignées sur des octets (8, 16, 32, 64 bits), fournit un produit scalaire SIMD sans branchement et des requêtes par lots à quatre voies entrelacées ; en environnement `no_std`, repli au niveau de vecteurs de référence statiques

## Démo d'utilisation

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Construit une correspondance statique en lecture seule avec une largeur de valeur de 8 bits
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Après sérialisation, la vue est empruntée sans copie pour effectuer les requêtes
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Description des interfaces

### BurrMap

- `from_pairs` : construit la correspondance à partir de paires `(hash, val)` pré-hachées ; rejette les hachages en double et les largeurs de bits hors limites
- `from_key_vals` : construit la correspondance après hachage des clés octets via `ihash::hash64`
- `get_hash` / `get_key` : requête sur une clé unique
- `get_batch` : requête par lots de hachages ; écrit le préfixe commun des tranches d'entrée et de sortie
- `len` / `is_empty` / `bits` : renvoie le nombre de clés, l'état vide et la largeur de bits des valeurs
- `bytes` / `overhead_ratio` : renvoie le nombre total d'octets sérialisés et le ratio d'espace supplémentaire par rapport à la borne idéale
- `to_bytes` / `from_bytes` : encodage et décodage d'un format binaire à vérification stricte
- `as_ref` : emprunte la correspondance sous forme de vue sans copie `BurrMapRef`

### BurrMapRef

- `from_bytes` : vérifie et emprunte la tranche d'octets sans allocation sur le tas, sans exigence d'alignement
- `get_hash` / `get_key` / `get_batch` : interfaces de requête identiques à celles de `BurrMap`
- `len` / `is_empty` / `bits` : renvoie le nombre de clés, l'état vide et la largeur de bits des valeurs

### Error

- `DuplicateKey` : le hachage d'une clé en entrée est en double
- `InvalidBits` : la largeur de bits des valeurs n'est pas comprise dans `1..=64`
- `InvalidFormat` : le nombre magique, la version, les drapeaux réservés, les bits de remplissage ou les octets finaux sont invalides
- `Truncated` : le tampon d'entrée se termine prématurément
- `InvalidLayout` : les contraintes de l'en-tête, des paramètres de couche ou de la zone de repli sont violées

## Dépendances associées

- [ihash](https://crates.io/crates/ihash) : hachage non cryptographique déterministe et rapide sur 64 bits
- [fearless_simd](https://crates.io/crates/fearless_simd) : abstraction SIMD multiplateforme sans `unsafe`
