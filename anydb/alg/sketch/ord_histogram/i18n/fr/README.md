# Histogramme des clés ordonnées

`ord_histogram` traite les clés ordonnables. Un seul tri permet d'obtenir la fréquence de chaque clé, sa position d'origine ainsi que le coefficient de corrélation entre la clé et son rang. Il permet également de construire un histogramme avec un nombre différent de conteneurs. Convient aux chaînes d'octets, aux entiers et aux clés composées.

## Utilisation

Les clés identiques se trouvent toujours dans le même conteneur. Même lorsqu'un point chaud franchit la position de partitionnement cible, sa fréquence est conservée intégralement.

```rust
use std::{
  num::NonZeroUsize,
  ops::Bound::{Included, Unbounded},
};

use ord_histogram::Ranked;

fn main() {
  let data = Ranked::new(vec![3, 1, 2, 2, 2]);
  let hist = data.histogram(NonZeroUsize::new(2).unwrap());
  assert_eq!(hist.selectivity_eq(&2), 0.6);
  assert_eq!(hist.selectivity_range(Included(&2), Unbounded), 0.8);
  assert_eq!(data.into_counts(), [(1, 1), (2, 3), (3, 1)]);
}
```

## Méthodes d'estimation

- `Ranked::new` trie les clés et calcule le rang moyen pour les clés identiques. Il compresse les fréquences dans le même tampon et cumule la covariance par groupe. Par convention, le coefficient de corrélation est fixé à 1 pour les échantillons vides et les constantes.
- `histogram` ajuste l'objectif en fonction du nombre de lignes restantes et du nombre de conteneurs, de sorte que chaque conteneur conserve au moins une clé distincte. Pour chaque conteneur, il enregistre les clés et les fréquences aux deux extrémités, le nombre cumulé de lignes ainsi que le nombre de valeurs distinctes à l'intérieur du conteneur.
- `selectivity_eq` localise les conteneurs par recherche binaire. La fréquence aux extrémités des conteneurs est exacte, tandis que les intervalles entre les conteneurs renvoient zéro. Pour les autres clés à l'intérieur d'un conteneur, il utilise la fréquence moyenne calculée après suppression des deux extrémités, ce qui peut surestimer les clés inexistantes.
- `selectivity_range` distingue les intervalles ouverts et fermés à l'aide de `Bound` et peut être résolu en deux recherches binaires. Les conteneurs complets et les extrémités connues sont calculés d'après le nombre réel de lignes. Lorsque les clés ne disposent que d'un ordre, il est impossible d'inférer les distances à l'intérieur d'un conteneur. Pour une seule borne inconnue, on utilise le rang médian interne ; lorsque deux bornes distinctes se trouvent dans le même conteneur, on estime l'écart attendu en supposant une répartition uniforme. En cas de distribution asymétrique ou d'intervalles étroits, il convient d'augmenter le nombre de conteneurs ou de conserver des comptages précis.

## Mémoire et complexité

Le tri de l'échantillon prend un temps de O(n log n), puis le partitionnement en conteneurs s'effectue linéairement en fonction du nombre de clés distinctes. L'histogramme ne copie que les clés situées aux bornes, et les requêtes prennent un temps de O(log b), où b est le nombre de conteneurs. `into_counts` transfère le tampon de tri. `retain_frequent` sélectionne d'abord, puis trie, et conserve le préfixe selon un ordre décroissant de fréquence, puis croissant pour les clés de même fréquence. Ces deux méthodes conservent la capacité d'origine ; si de petits résultats doivent être conservés sur le long terme, la capacité peut être réduite selon les besoins.

## Fréquences déjà agrégées

Lorsque les fréquences des clés sont déjà des entiers positifs strictement croissants, on peut construire directement l'histogramme avec `Histogram::from_counts`. Le temps d'exécution croît linéairement avec le nombre de clés distinctes, sans déployer les données en fonction de leurs poids. Les clés non triées, les clés dupliquées, les poids nuls ou un dépassement du nombre total renvoient `None`.

`compact_counts` fusionne sur place les poids des clés adjacentes dans la clé maximale du groupe, ce qui est adapté au stockage de statistiques portant sur des plages limitées. Lorsque la capacité est supérieure à un, les clés minimale et maximale sont conservées, et le poids total reste inchangé. La valeur renvoyée correspond à l'erreur maximale cumulée sur le nombre de lignes introduite par cette fusion. Plusieurs compressions successives nécessitent de cumuler la borne supérieure de l'erreur. Les poids compressés ne peuvent pas être utilisés comme fréquences précises pour des clés individuelles.
