# vacuum_filter

Filtro Vacuum dinamico, con supporto per scritture, interrogazioni ed eliminazioni ad alto carico, pensato per scenari `no_std` e vettoriali portabili.

Basato sull'indirizzamento Alternate Range e sulla mappa involutoria simmetrica di Wang & Zhou (VLDB), supporta un elevato utilizzo degli slot preservando al contempo la località. In caso di superamento del limite della catena di evizione, tutte le sostituzioni vengono annullate in ordine inverso e viene restituito `Error::Full`, garantendo che le chiavi già inserite non vengano perse.

Fornisce `Vf8` e `Vf16` con diverse larghezze di impronta; entrambi integrano un kernel di corrispondenza vettoriale dei bucket senza alcuna `unsafe`. In ambiente `no_std` viene utilizzato automaticamente il backend baseline della piattaforma di destinazione.

${ ./bench.md }

## Utilizzo

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Elimina una chiave; le altre chiavi già inserite restano raggiungibili.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Le interrogazioni in batch riutilizzano i valori pre-calcolati dell'hash e adottano corrispondenza vettoriale intercalata.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 riduce il tasso di falsi positivi; l'interfaccia è simmetrica rispetto a Vf8.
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

## Interfaccia

`Vf8` e `Vf16` espongono un insieme di metodi simmetrico:

- `with_capacity(item_n)`: alloca il bucket array in base alla capacità target, gestendo automaticamente i casi limite di capacità nulla o molto ridotta.
- `insert_hash(hash)` / `insert_key(key)`: inserisce un valore pre-calcolato dell'hash o una chiave grezza; in caso di superamento del limite di evizione esegue un rollback completo e restituisce `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: esegue la corrispondenza parallela degli slot di impronta nei bucket primario e secondario.
- `contains_batch(hash_li, out)`: esegue interrogazioni in batch in base al prefisso comune tra le slice di input e output.
- `delete_hash(hash)` / `delete_key(key)`: rimuove una copia corrispondente dell'impronta; restituisce se l'eliminazione ha avuto esito positivo.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: leggono lo stato corrente e l'overhead di archiviazione delle impronte.
- `clear()`: svuota tutti gli slot preservando la memoria già allocata.

## Tipi di errore

- `Error::Full`: raggiunto il limite di evizione, non è possibile continuare a inserire; il rollback completo è stato eseguito.
- `Error::CapacityOverflow`: il calcolo della capacità ha superato l'intervallo di memoria indirizzabile.

## Feature e dipendenze

La feature `std` è abilitata di default per attivare la dispatch delle istruzioni vettoriali a runtime; disattivando le feature di default si dipende solo da `alloc`.

- [ihash](https://crates.io/crates/ihash): calcolo dell'hash delle chiavi grezze.
- [fearless_simd](https://crates.io/crates/fearless_simd): corrispondenza vettoriale sicura e portabile.
