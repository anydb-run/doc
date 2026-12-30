# vacuum_filter

Filtru Vacuum dinamic, cu suport pentru scriere, interogare și ștergere în sarcină mare, destinat scenariilor de vectorizare portabilă și mediilor `no_std`.

Bazat pe adresarea Alternate Range și pe maparea involuției simetrice conform lui Wang & Zhou (VLDB), susține o rată ridicată de utilizare a sloturilor, menținând în același timp localitatea. În cazul depășirii limitei lanțului de evacuare, toate înlocuirile sunt anulate în ordine inversă și se returnează `Error::Full`, garantând că cheile deja scrise nu se pierd.

Oferă `Vf8` și `Vf16` cu lățimi diferite de amprele, ambele incluzând un nucleu de potrivire a coșurilor pe vectori, fără blocuri `unsafe`; în mediile `no_std`, se utilizează automat backend-ul de bază al platformei țintă.

${ ./bench.md }

## Utilizare

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Șterge o cheie; celelalte cheii deja scrise rămân accesibile.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Interogarea în lot reutilizează valorile pre-hășuite și utilizează potrivire vectorizată intercalată.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 reduce rata de false positive; interfața rămâne simetrică cu Vf8.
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

## Interfață

`Vf8` și `Vf16` expun seturi simetrice de metode:

- `with_capacity(item_n)`: alocă matricea de coșuri în funcție de capacitatea țintă, tratând automat cazurile limite pentru capacitatea nulă și foarte mică.
- `insert_hash(hash)` / `insert_key(key)`: scrie o valoare pre-hășuită sau o cheie originală; la depășirea limitei de evacuare, anulează integral și returnează `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: potrivește în paralel sloturile de amprele din coșul principal și coșul de rezervă.
- `contains_batch(hash_li, out)`: interogare în lot pe prefixul comun al secvențelor de intrare și ieșire.
- `delete_hash(hash)` / `delete_key(key)`: elimină o singură copie a amprelei potrivite, returnând dacă ștergerea a reușit.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: citește starea curentă și supraîncărcarea de stocare a amprelelor.
- `clear()`: golește toate sloturile, păstrând memoria alocată.

## Tipuri de eroare

- `Error::Full`: limita de evacuare a fost atinsă, inserarea nu mai este posibilă; a fost efectuată anularea integrală.
- `Error::CapacityOverflow`: calculul capacității depășește intervalul de memorie adresabilă.

## Trăsături și dependențe

În mod implicit, trăsătura `std` este activată pentru a permite dispatch-ul la runtime al instrucțiunilor vectoriale; cu trăsăturile implicite dezactivate, se depinde doar de `alloc`.

- [ihash](https://crates.io/crates/ihash): calculul hash al cheilor originale.
- [fearless_simd](https://crates.io/crates/fearless_simd): potrivire vectorizată sigură și portabilă.
