# Histogramme à profondeur égale

`equi_depth` compresse les échantillons numériques en intervalles ordonnés, servant à estimer la densité ponctuelle, la proportion des intervalles et les statistiques de fusion de fragments. Chaque intervalle enregistre sa borne supérieure et son comptage ; l'histogramme conserve la valeur minimale de manière indépendante.

## Fusion de fragments

```rust
use core::num::NonZeroUsize;
use equi_depth::{Error, Histogram};

fn main() -> Result<(), Error> {
  let limit = NonZeroUsize::new(4).unwrap();
  let a = Histogram::from_sorted(&[1.0, 2.0, 3.0], limit);
  let b = Histogram::build(vec![4.0, 2.0, 2.0], limit);
  let hist = a.merge(&b, limit)?;
  assert_eq!(hist.total(), 6);
  assert_eq!(hist.lower(), Some(1.0));
  Ok(())
}
```

## Interfaces de sélection

- `build` accepte des échantillons non triés, supprime les valeurs non finies puis les trie en place. `from_sorted` emprunte des échantillons finis déjà triés par ordre croissant. Les intervalles de même borne supérieure sont fusionnés ; le nombre réel d'intervalles peut être inférieur au maximum spécifié.
- `merge` avance séquentiellement selon les bornes supérieures à l'aide de deux curseurs. À l'intérieur de chaque intervalle, le comptage cumulé est estimé en supposant une distribution uniforme, puis les différences entre intervalles adjacents sont calculées. Le temps de fusion croît linéairement avec le nombre d'intervalles en entrée ; seul l'espace du résultat est alloué. Le total reste inchangé, mais un nouveau découpage entraîne une perte de précision, et l'ordre de fusion peut affecter la distribution.
- `selectivity_eq` localise par recherche binaire l'intervalle contenant la valeur donnée. Un intervalle ponctuel ne correspond qu'à ce point précis ; hors plage, la densité de l'intervalle frontalier est réutilisée. `selectivity_range` estime la proportion couverte par un intervalle fermé ; une extrémité absente indique un intervalle non borné.
- `lower()` et `bucket_li()` permettent respectivement de lire la valeur minimale et les intervalles. Un histogramme vide est créé via `Histogram::default()`. Lors de la restauration d'un histogramme non vide, `restore` vérifie que les bornes supérieures sont strictement croissantes, que les comptages sont positifs et que le total ne provoque pas de débordement.
