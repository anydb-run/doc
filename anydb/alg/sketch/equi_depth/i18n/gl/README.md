# Histograma de profundidade igual

`equi_depth` comprime as mostras numéricas en intervalos ordenados, empregados para estimar a densidade puntual, a proporción de intervalos e as estatísticas de fusión de fragmentos. Cada intervalo rexistra o límite superior e a contaxe; o histograma garda por separado o valor mínimo.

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

## Interfaces dispoñibles

- `build` recibe mostras non ordenadas, elimina os valores non finitos e ordénasas no propio lugar. `from_sorted` utiliza mostras finitas xa ordenadas de forma ascendente. Os intervalos cun mesmo límite superior combínanse, polo que o número real de intervalos pode ser inferior ao límite máximo.
- `merge` avanza secuencialmente polos límites superiores mediante dous cursores. Dentro de cada intervalo, estima a contaxe acumulada supoñendo unha distribución uniforme e calcula despois as diferenzas entre intervalos adxacentes. O tempo de fusión medra linealmente co número de intervalos de entrada e só asigna espazo para o resultado. O total mantense inalterado; reasignar os intervalos reduce a precisión, e a orde de fusión pode afectar á distribución.
- `selectivity_eq` localiza mediante busca binaria o intervalo no que se sitúa o valor. Un intervalo puntual só coincide con ese punto; cando o valor queda fóra do rango, emprégase a densidade do intervalo limítrofe. `selectivity_range` estima a proporción cuberta por un intervalo pechado; a ausencia dun extremo indica que non está limitado.
- Utilice `lower()` e `bucket_li()` para ler o valor mínimo e os intervalos. Un histograma baleiro créase con `Histogram::default()`. Ao restaurar un histograma non baleiro, `restore` comprueba que os límites superiores sexan crecentes, que as contaxes sexan positivas e que o total non produza un desbordamento.
