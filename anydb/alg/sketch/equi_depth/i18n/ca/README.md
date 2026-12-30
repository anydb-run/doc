# Histograma d’equiprofunditat

`equi_depth` comprimeix mostres numèriques en galledes ordenades per estimar la densitat puntual, la proporció d’intervalles i les estadístiques de fusió de fragments. Cada galleda registra el límit superior i el recompte, mentre que l’histograma guarda per separat el valor mínim.

## Fusió de fragments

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

## Interfícies disponibles

- `build` accepta mostres no ordenades i, després d’eliminar els valors no finits, les ordena in situ. `from_sorted` pren prestades mostres finites ja ordenades de manera creixent. Els límits superiors idèntics es fusionen, de manera que el nombre real de galledes pot ser inferior al límit màxim.
- `merge` avança successivament segons els límits superiors mitjançant dos cursor. Dins de cada galleda, estima el recompte acumulat suposant una distribució uniforme i, a continuació, calcula les diferències entre galledes adjacents. El temps de fusió creix linealment amb el nombre de galledes d’entrada i només reserva espai per al resultat. El total es manté inalterat; reassignar les galledes redueix la precisió, i l’ordre de fusió pot afectar la distribució.
- `selectivity_eq` localitza per cerca binària la galleda on es troba un valor numèric. Una galleda puntual només coincideix amb aquell punt; quan el valor queda fora de l’interval, s’utilitza la densitat de la galleda extremal. `selectivity_range` estima la proporció coberta per un interval tancat; l’extrem absent indica que no hi ha límit.
- Utilitzeu `lower()` i `bucket_li()` per llegir el valor mínim i les galledes. Un histograma buit es crea amb `Histogram::default()`. En restaurar un histograma no buit, `restore` comprova que els límits superiors siguin creixents, que els recomptes siguin positius i que el total no provoqui un vessament.
