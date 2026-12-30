# vacuum_filter

Filtro de vacío dinámico que admite escritura, consulta y eliminación bajo alta carga, orientado a escenarios `no_std` y de vectorización portátil.

Basado en el direccionamiento Alternate Range y el mapeo simétrico de correspondencias de Wang & Zhou (VLDB), mantiene la localidad y, al mismo tiempo, admite una alta utilización de ranuras. Cuando la cadena de expulsiones supera el límite, se revierten todas las sustituciones en orden inverso y se devuelve `Error::Full`, garantizando que las claves ya escritas no se pierdan.

Ofrece `Vf8` y `Vf16` con diferentes anchos de huella, ambos con un núcleo integrado de coincidencia de contenedores vectoriales sin ningún `unsafe`; en entornos `no_std`, utiliza automáticamente el backend de referencia de la plataforma objetivo.

${ ./bench.md }

## Uso

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Elimina una clave, mientras que las demás claves ya escritas siguen siendo accesibles.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Las consultas por lote reutilizan valores precalculados mediante hashing y emplean coincidencia vectorial entrelazada.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 reduce la tasa de falsos positivos y mantiene una interfaz simétrica con respecto a Vf8.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## Interfaz

`Vf8` y `Vf16` exponen un conjunto simétrico de métodos:

- `with_capacity(item_n)`: asigna el array de contenedores según la capacidad objetivo y gestiona automáticamente los casos de capacidad nula o mínima.
- `insert_hash(hash)` / `insert_key(key)`: inserta un valor precalculado mediante hashing o una clave original; si se supera el límite de expulsiones, se revierte todo y se devuelve `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: realiza coincidencias en paralelo con las ranuras de huella de los contenedores principales y secundarios.
- `contains_batch(hash_li, out)`: consulta por lote según el prefijo común entre las rebanadas de entrada y salida.
- `delete_hash(hash)` / `delete_key(key)`: elimina una copia coincidente de la huella y devuelve si la eliminación se realizó correctamente.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: obtienen el estado actual y el coste de almacenamiento de las huellas.
- `clear()`: vacía todas las ranuras y conserva la memoria ya asignada.

## Tipos de error

- `Error::Full`: se ha alcanzado el límite de expulsiones y no es posible continuar con las inserciones; se ha completado la reversión de todas las operaciones.
- `Error::CapacityOverflow`: el cálculo de la capacidad excede el rango de memoria direccionable.

## Características y dependencias

La característica `std` está activada por defecto para habilitar la distribución en tiempo de ejecución de instrucciones vectoriales; al desactivar las características por defecto, solo se depende de `alloc`.

- [ihash](https://crates.io/crates/ihash): cálculo del hash de las claves originales.
- [fearless_simd](https://crates.io/crates/fearless_simd): coincidencia vectorial segura y portátil.
