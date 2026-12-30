# Histograma de igual profundidad

`equi_depth` comprime muestras numéricas en contenedores ordenados para estimar la densidad de un punto, la proporción de un intervalo y las estadísticas de fusión de fragmentos. Cada contenedor registra su límite superior y su recuento; el histograma almacena por separado el valor mínimo.

## Fusión de fragmentos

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

## Interfaces disponibles

- `build` acepta muestras no ordenadas y, tras eliminar los valores no finitos, las ordena in situ. `from_sorted` utiliza muestras finitas ya ordenadas en ascendente. Los límites superiores idénticos se fusionan; el número real de contenedores puede ser inferior al máximo.
- `merge` avanza secuencialmente según los límites superiores mediante dos cursores. Dentro de cada contenedor, estima el recuento acumulado suponiendo una distribución uniforme y calcula las diferencias entre contenedores adyacentes. El tiempo de fusión crece linealmente con el número de contenedores de entrada y solo se asigna espacio para el resultado. El total permanece inalterado; volver a redividir los contenedores reduce la precisión, y el orden de fusión puede afectar a la distribución.
- `selectivity_eq` localiza mediante búsqueda binaria el contenedor al que pertenece el valor. Un contenedor de punto único solo coincide con dicho punto; si el valor excede el rango, se emplea la densidad del contenedor extremo. `selectivity_range` estima la proporción cubierta por un intervalo cerrado; un extremo ausente indica que dicho extremo no está acotado.
- Utilice `lower()` y `bucket_li()` para leer el valor mínimo y los contenedores. Un histograma vacío se crea con `Histogram::default()`. Al restaurar un histograma no vacío, `restore` verifica que los límites superiores sean estrictamente crecientes, que los recuentos sean positivos y que el total no desborde.
