# ec_simd

Code de correction d'erreurs Reed–Solomon systématique pour le stockage orienté objet. À l'écriture, les tranches de données brutes sont conservées et des tranches de parité sont générées. En cas de disque hors ligne lors d'une requête de lecture, seule la plage d'octets requise peut être récupérée. La réparation en arrière-plan permet de compléter d'un seul coup toutes les tranches manquantes.

## Utilisation

Passer les tranches dans l'ordre : tranches de données d'abord, tranches de parité ensuite. Dans l'exemple, la tranche de données `b` et la tranche de parité `q` ne sont pas disponibles.

```rust
use ec_simd::{Codec, Result};

fn main() -> Result<()> {
  let codec = Codec::new(3, 2)?;
  let mut a = [0x11; 4096];
  let b = [0x22; 4096];
  let mut c = [0x44; 4096];
  let mut p = [0; 4096];
  let mut q = [0; 4096];
  codec.encode(&[&a, &b, &c], &mut [&mut p, &mut q])?;

  // La lecture dégradée ne récupère que la plage demandée et ignore les tranches de parité manquantes.
  let mut out = [0; 512];
  let present = [true, false, true, true, false];
  codec.reconstruct_data(
    &mut [
      &mut a[512..1024],
      &mut out,
      &mut c[512..1024],
      &mut p[512..1024],
      &mut [],
    ],
    &present,
  )?;
  assert_eq!(out, b[512..1024]);

  // La réparation en arrière-plan complète les deux tranches manquantes.
  let mut data = [0; 4096];
  let mut parity = [0; 4096];
  codec.reconstruct(
    &mut [&mut a, &mut data, &mut c, &mut p, &mut parity],
    &present,
  )?;
  assert_eq!(data, b);
  assert_eq!(parity, q);
  Ok(())
}
```

## Écriture et lecture

- `Codec::new(k, p)` spécifie le nombre de tranches de données et de tranches de parité ; les deux sont strictement positifs et leur somme ne dépasse pas 255. Une instance peut être réutilisée d'une bande à l'autre.
- `encode` exige que toutes les tranches aient la même longueur. Lorsque la fin ne constitue pas une bande entière, c'est à l'appelant de compléter et d'enregistrer la longueur d'origine.
- `reconstruct_data` est destiné à la lecture dégradée. Toutes les tranches disponibles et le tampon cible doivent couvrir la même plage au sein des tranches. Marquer `false` les tranches non lues ou ayant échoué à la vérification. Pour les tranches manquantes dont la récupération n'est pas nécessaire, passer un slice vide ; les tranches de parité restent inchangées.
- `reconstruct` est destiné à la réparation : il faut fournir un tampon écriturable de longueur égale pour chaque tranche manquante. Si le nombre total de tranches manquantes dépasse `p`, les deux interfaces de récupération renvoient `TooManyMissing`.

Le code de correction d'erreurs ne permet pas de détecter une tranche défectueuse erronément signalée comme disponible. Lors de la lecture, vérifier d'abord les sommes de contrôle des tranches ; une lecture par plage doit couvrir les unités de vérification correspondantes.

## Format de stockage

Utilise GF(2⁸) avec le polynôme primitif `0x11d`. La coordonnée de la colonne de données `j` est `z = p + j`, le coefficient de la ligne de parité `i` est `z / (i XOR z)` ; la division s'effectue dans le corps fini, les lignes et colonnes étant indexées à partir de zéro.

La première tranche de parité est le XOR de toutes les tranches de données. Ce format est incompatible avec les anciennes tranches de parité non normalisées. Les métadonnées de l'objet doivent enregistrer le format d'encodage, le schéma de tranches et la taille de bande. Lors de la migration, il faut régénérer les tranches de parité à partir des données complètes.

## Coût computationnel

La construction, l'encodage et la récupération ne font aucune allocation sur le tas. Le chemin de récupération générique utilise des tableaux de pile de taille fixe pour stocker les coordonnées et les poids, et calcule directement les coefficients de récupération selon la position des tranches manquantes.

Chaque tranche traite `L` octets, `d` tranches de données sont manquantes et `r` tranches sont en sortie.

- L'encodage prend O(k + p + kpL).
- La récupération prend O(k + p + kd + krL). Si une seule tranche de données est manquante et que la première tranche de parité est disponible, sa récupération se réduit à un XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) fournit les opérations vectorielles. Les interfaces de bas niveau `mul_slice`, `mul_add_slice` et `xor_slice` ne traitent que le préfixe sur la longueur de chevauchement entre l'entrée et la sortie.
