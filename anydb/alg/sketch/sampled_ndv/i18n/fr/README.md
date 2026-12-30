# Comptage dédupliqué en flux

`sampled_ndv` reçoit des hachages uniformément répartis sur 64 bits et conserve des échantillons jusqu'à la limite de capacité. Adapté au comptage par fragments de visiteurs, de clés d'index ou de types d'événements.

## Utilisation

Deux fragments partagent certaines clés identiques. Après fusion, chaque hachage n'est compté qu'une seule fois.

```rust
use sampled_ndv::Sketch;

fn main() {
  let mut left = Sketch::<1024>::default();
  let mut right = Sketch::<1024>::default();
  for key in 0_u64..500 {
    left.insert(ihash::hash64(&key.to_le_bytes()));
  }
  for key in 250_u64..750 {
    right.insert(ihash::hash64(&key.to_le_bytes()));
  }
  left.merge(&right);
  assert_eq!(left.ndv(), 750);
}
```

## Précision et fusion

Avant le premier dépassement de capacité, le résultat est égal au nombre de hachages distincts. Les collisions de hachage entraînent la fusion de clés différentes. Une fois la limite dépassée, on renorce progressivement l'exigence de zéros consécutifs en position de poids faible, et la cardinalité est estimée en multipliant le nombre d'échantillons conservés par l'inverse du taux d'échantillonnage. Quand la capacité est très faible, l'échantillon peut être vide et le résultat peut aussi être nul. Ne pas fournir directement des numéros incrémentiels.

Les fragments partagent la même capacité, le même encodage de clés, le même algorithme de hachage et la même graine. `merge` applique la condition d'échantillonnage la plus stricte avant déduplication. La fusion répétée du même échantillon ne provoque pas de double comptage.

Utilisez `mask()` et `sample()` pour sauvegarder l'état ; l'ordre d'itération n'est pas garanti. `Sketch::restore` rejette les masques de poids faible non consécutifs, les hachages en double, les hachages ne satisfaisant pas à la condition d'échantillonnage ainsi que les instantanés dépassant la capacité. L'appelant est responsable de la conservation de l'algorithme, de la graine et de la capacité.
