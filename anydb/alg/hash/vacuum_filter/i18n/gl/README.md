# vacuum_filter

Filtro Vacuum dinámico, compatible con escrituras, consultas e eliminacións baixo cargas elevadas, orientado a escenarios `no_std` e de vectorización portátil.

Baseado no direccionamento Alternate Range e no mapeo involutivo simétrico de Wang & Zhou (VLDB), mantén a localidade ao tempo que permite unha elevada utilización de ranuras. Cando a cadea de expulsións supera o límite, revértese en orde inversa toda a substitución e devólvese `Error::Full`, garantindo que as claves xa escritas non se perdan.

Ofrece distintas anchuras de hash `Vf8` e `Vf16`, ambas cun núcleo integrado de correspondencia vectorial de cubos sen ningún `unsafe`; en contornas `no_std`, utiliza automaticamente o backend de referencia da plataforma de destino.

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

  // Elimina unha clave; as demais claves xa escritas permanecen accesibles.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // As consultas por lotes reutilizan os valores precalculados de hash e empregan correspondencia vectorial entrelazada.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 reduce a taxa de falsos positivos; a interface mantén a simetría con Vf8.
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

## Interface

`Vf8` e `Vf16` expoñen un conxunto simétrico de métodos:

- `with_capacity(item_n)`: asigna o array de cubos segundo a capacidade desexada e xestiona automaticamente os casos de capacidade baleira ou mínima.
- `insert_hash(hash)` / `insert_key(key)`: insire un valor precalculado de hash ou a clave orixinal; cando se supera o límite de expulsións, revértese por completo e devólvese `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: emparella en paralelo as ranuras de hash dos cubos principais e dos cubos de reserva.
- `contains_batch(hash_li, out)`: realiza consultas por lotes segundo o prefixo común entre as fatias de entrada e saída.
- `delete_hash(hash)` / `delete_key(key)`: elimina unha copia coincidente do hash e devolve se a eliminación se realizou correctamente.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: obtén o estado actual e o custo de almacenamento dos hashes.
- `clear()`: baleira todas as ranuras conservando a memoria xa asignada.

## Tipos de erro

- `Error::Full`: alcanzouse o límite de expulsións e non se poden realizar máis insercións; completouse a reversión total.
- `Error::CapacityOverflow`: o cálculo da capacidade excede o rango de memoria direccionable.

## Funcionalidades e dependencias

Por defecto, actícase a funcionalidade `std` para permitir a selección en tempo de execución de instrucións vectoriais; ao desactivar as funcionalidades por defecto, só se depende de `alloc`.

- [ihash](https://crates.io/crates/ihash): cálculo do hash das claves orixinais.
- [fearless_simd](https://crates.io/crates/fearless_simd): correspondencia vectorial segura e portátil.
