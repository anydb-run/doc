# vacuum_filter

Filtre Vacuum dinàmic, dissenyat per a escrites, consultes i supressions de càrrega elevada, orientat a entorns `no_std` i escenes de vectorització portàtil.

Basat en la cerca per rangs alternats i el mapeig simètric involutiu de Wang & Zhou (VLDB), suporta una alta taxa d'aprofitament de ranures tot mantenint la localitat. Quan es supera el límit de la cadena d'expulsió, es reverteixen totes les substitucions en ordre invers i es retorna `Error::Full`, garantint que les claus escrites no es perden.

Ofereix diferents amplades d'empremta amb `Vf8` i `Vf16`, ambdues amb un nucli intern de coincidència de gots vectoritzats sense cap `unsafe`; en entorns `no_std`, s'utilitza automàticament el backend de línia base de la plataforma objectiu.

${ ./bench.md }

## Ús

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Suprimeix una clau; les altres claus escrites romanen accessibles.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Les consultes per lots reutilitzen els valors pre-hashejats i adopten la coincidència vectorial intercalada.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 redueix la taxa de falsos positius; la interfície és simètrica amb la de Vf8.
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

## Interfície

`Vf8` i `Vf16` exposen un conjunt de mètodes simètrics:

- `with_capacity(item_n)`: assigna el vector de gots segons la capacitat objectiu, gestionant automàticament els casos límit de capacitat buida o molt petita.
- `insert_hash(hash)` / `insert_key(key)`: insereix un valor pre-hashejat o una clau original; quan se supera el límit d'expulsió, es fa una reversió completa i es retorna `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: busca en paral·lel les ranures d'empremta dels gots principals i de reserva.
- `contains_batch(hash_li, out)`: consulta per lots segons el prefix comú de les porcions d'entrada i de sortida.
- `delete_hash(hash)` / `delete_key(key)`: elimina una còpia d'empremta coincident i retorna si la supressió ha tingut èxit.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: llegeix l'estat actual i la sobrecàrrega d'emmagatzematge de les empremtes.
- `clear()`: buida totes les ranures i conserva la memòria ja assignada.

## Tipus d'error

- `Error::Full`: s'ha assolit el límit d'expulsió i no es pot continuar inserint; s'ha completat la reversió de totes les operacions.
- `Error::CapacityOverflow`: el càlcul de la capacitat excedeix el rang de memòria adreçable.

## Característiques i dependències

Per defecte s'activa la característica `std` per habilitar el despatx d'instruccions vectorials en temps d'execució; en desactivar les característiques per defecte, només depèn d'`alloc`.

- [ihash](https://crates.io/crates/ihash): càlcul de l'hash de la clau original.
- [fearless_simd](https://crates.io/crates/fearless_simd): coincidència vectorial segura i portàtil.
