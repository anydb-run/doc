# Estimation de fréquence en flux

`freq_sketch` estime le nombre d'apparitions de clés octets en utilisant un espace de taille fixe. Il n'est pas nécessaire de conserver les clés brutes ; la méthode prend en charge l'écriture des occurrences en une seule passe ainsi que la fusion de différents fragments partageant la même configuration.

## Utilisation

L'exemple compte le nombre d'apparitions d'un même article dans deux fragments.

```rust
use freq_sketch::Sketch;

fn main() {
  let mut left = Sketch::<2048, 4>::default();
  left.add(b"apple", 7);
  let mut right = Sketch::default();
  right.add(b"apple", 3);
  left.merge(&right);
  assert_eq!(left.total(), 10);
  assert_eq!(left.estimate(b"apple"), 10);
}
```

## Choix des paramètres

- `Sketch<W, D>` est composé de D lignes, chacune contenant W compteurs non signés, et occupe un espace de comptage de 4 × W × D octets. La largeur des lignes doit être une puissance de deux strictement supérieure à un ; le nombre de lignes doit être positif. La somme de tous les indices de lignes ne dépasse pas 64 bits ; les dimensions sont vérifiées à la compilation.
- `add` et `estimate` ne calculent le hachage de la clé qu'une seule fois. Chaque ligne utilise des segments de bits mutuellement disjoints pour sélectionner les emplacements ; la requête renvoie le compteur minimal parmi les lignes. Des collisions de hachage peuvent entraîner une surestimation. À nombre de lignes fixe, augmenter la largeur des lignes réduit généralement les collisions.
- `add_hash` et `estimate_hash` réutilisent un hachage uniforme déjà disponible. Des numéros consécutifs ne peuvent pas être utilisés directement comme hachage. Tous les fragments, requêtes et mises à jour doivent employer le même encodage, le même algorithme de hachage et la même graine.
- `merge` additionne les valeurs par emplacement ; les poids d'une même clé dans différents fragments sont cumulés. Des fusions répétées entraînent un double comptage. Lorsqu'un emplacement atteint `u32::MAX`, il cesse d'augmenter, ce qui peut conduire à une sous-estimation des fréquences supérieures à cette valeur. `total` cumule indépendamment le poids total et cesse d'augmenter lorsqu'il atteint `u64::MAX`.

Les mises à jour et les requêtes accèdent chacune à D emplacements ; la fusion parcourt l'intégralité de la table de comptage.

## Sauvegarde et restauration

`write` appose à un tampon d'octets le poids total, la largeur du compteur et le nombre de groupes. Un octet par groupe de huit emplacements indique les positions non nulles ; seules les valeurs non nulles sont écrites, et la table entière est encodée en little-endian sur un à quatre octets selon la valeur maximale.

`read` lit un instantané complet et vérifie sa longueur ainsi que le poids de chaque ligne. En cas de saturation des compteurs, la somme des lignes peut être inférieure au poids total. L'appelant est responsable de l'enregistrement des limites des instantanés et du maintien de la cohérence entre le nombre de lignes, leur largeur, l'encodage des clés et l'algorithme de hachage. Après restauration, les mises à jour et les fusions peuvent se poursuivre.
