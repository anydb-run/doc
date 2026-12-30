# Conteo de desduplicación por flujo

`sampled_ndv` recibe hashes de 64 bits con distribución uniforme y conserva muestras hasta alcanzar un límite de capacidad. Es adecuado para estadísticas fragmentadas de visitantes, claves de índice o tipos de eventos.

## Uso

Los dos fragmentos comparten algunas claves idénticas. Tras la fusión, cada hash se cuenta solo una vez.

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

## Precisión y fusión

Hasta que se supere por primera vez la capacidad, el resultado equivale al número de hashes distintos. Las colisiones de hash fusionan claves diferentes. Una vez superado el límite, se eleva progresivamente el requisito de ceros consecutivos en los bits menos significativos y se estima la cardinalidad multiplicando la cantidad conservada por el inverso de la tasa de muestreo. Cuando la capacidad es muy reducida, las muestras pueden quedar vacías y el resultado también puede ser cero. No introduzca directamente números secuenciales crecientes.

Los fragmentos comparten la misma capacidad, codificación de claves, algoritmo de hash y semilla. `merge` aplica condiciones de muestreo más estrictas antes de desduplicar. La fusión repetida de la misma muestra no genera un recuento duplicado.

Utilice `mask()` y `sample()` para guardar el estado; el orden de iteración no es fijo. `Sketch::restore` rechaza máscaras de bits menos significativos no consecutivas, hashes duplicados, hashes que no cumplen las condiciones de muestreo e instantáneas que excedan la capacidad. El llamador es responsable de registrar el algoritmo, la semilla y la capacidad.
