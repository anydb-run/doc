# ec_simd

Código de eliminación Reed–Solomon sistemático para almacenamiento orientado a objetos. Al escribir, se conservan los fragmentos de datos originales y se generan fragmentos de verificación. Cuando una solicitud de lectura encuentra un disco sin conexión, basta con recuperar el rango de bytes requerido. La reparación en segundo plano puede completar todos los fragmentos faltantes de una sola vez.

## Uso

Los fragmentos se pasan en el orden: datos primero, verificación después. En el ejemplo, el fragmento de datos `b` y el fragmento de verificación `q` no están disponibles.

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

  // La lectura degradada solo recupera el rango solicitado y omite los fragmentos de verificación faltantes.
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

  // La reparación en segundo plano completa dos fragmentos.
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

## Escritura y lectura

- `Codec::new(k, p)` especifica el número de fragmentos de datos y el de verificación; ambos son positivos y su suma no excede 255. Una instancia puede reutilizarse entre bandas.
- `encode` requiere que todos los fragmentos tengan la misma longitud. Cuando el final no completa una banda, el llamador debe rellenar y registrar la longitud original.
- `reconstruct_data` se usa para lectura degradada. Todos los fragmentos disponibles y el búfer de destino deben cubrir el mismo rango dentro del fragmento. Se marcan como `false` los fragmentos no leídos o cuya verificación falla. Para los fragmentos faltantes que no requieren recuperación, se pasa una rebanada vacía; los fragmentos de verificación permanecen inalterados.
- `reconstruct` se usa para la reparación: se debe proporcionar un búfer escribible de igual longitud para cada fragmento faltante. Si el total de fragmentos faltantes supera `p`, ambas interfaces de recuperación devuelven `TooManyMissing`.

El código de eliminación no puede identificar fragmentos corruptos mal etiquetados como disponibles. Al leer, primero se verifica la suma de control de cada fragmento; una lectura por rango debe cubrir las unidades de verificación correspondientes.

## Formato de almacenamiento

Se usa GF(2⁸) con polinomio primitivo `0x11d`. La coordenada de la columna de datos `j` es `z = p + j`; el coeficiente de la fila de verificación `i` es `z / (i XOR z)`. La división se realiza en el campo finito, y filas y columnas empiezan en cero.

El primer fragmento de verificación es el XOR de todos los fragmentos de datos. Este formato no es compatible con los antiguos fragmentos de verificación no normalizados. Los metadatos del objeto deben registrar el formato de codificación, el diseño de fragmentación y el tamaño de banda. Al migrar, es necesario regenerar los fragmentos de verificación a partir de los datos completos.

## Coste computacional

La construcción, la codificación y la recuperación no realizan ninguna asignación en el heap. La ruta de recuperación genérica utiliza arreglos en la pila de tamaño fijo para almacenar coordenadas y pesos, y calcula directamente los coeficientes de recuperación según la posición de los fragmentos faltantes.

Por cada fragmento se procesan `L` bytes; faltan `d` fragmentos de datos y se emiten `r` fragmentos.

- La codificación tiene un coste O(k + p + kpL).
- La recuperación tiene un coste O(k + p + kd + krL). Si falta un solo fragmento de datos y el primer fragmento de verificación está disponible, recuperarlo solo requiere un XOR.
- [fearless_simd](https://crates.io/crates/fearless_simd) proporciona operaciones vectorizadas. Las interfaces de bajo nivel `mul_slice`, `mul_add_slice` y `xor_slice` solo procesan el prefijo dentro de la longitud de solapamiento entre entradas y salidas.
