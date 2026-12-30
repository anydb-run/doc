# burr_map

Implementare Bumped Ribbon Retrieval (BuRR) pentru o mapare statică, read-only, de perechi cheie-valoare, care suportă stocarea valorilor cu lățime arbitrară (1–64 de biți), un consum de spațiu apropiat de limita inferioară informațională, vizualizări zero-copy fără cerințe de aliniere, precum și interogări de produs scalar vectorial pe benzi GF(2), bazate pe `fearless_simd`.

${ ./bench.md }

## Caracteristici

- Implementare pură `no_std` + `alloc`, fără cod `unsafe`
- Folosește un sistem liniar pe benzi cu mai multe niveluri și un prag de depășire a coșului (bump threshold); elementele finale ajung într-o zonă ordonată de revenire precisă, asigurând succesul construirii setului de chei unice
- Valorile scrise sunt trunchiate automat conform măștii de lățime; la interogarea unei chei neînregistrate se returnează o valoare arbitrară de aceeași lățime
- Format de serializare strict, cu număr de versiune; la decodare se verifică complet numărul magic, versiunea, lățimea în biți, layout-ul, biții de umplere și redundanța finală, permițând împrumutul zero-copy al oricărei felii de octeți, indiferent de aliniere
- Pentru lățimile de biți comune, aliniate la octet (8, 16, 32, 64), oferă produs scalar SIMD fără ramificații și interogări în lot intercalate pe patru căi; în mediul `no_std` revine la nivelul vectorial de referință determinat la compilare

## Exemplu de utilizare

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Construiește o mapare statică, read-only, cu o lățime a valorii de 8 biți
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // După serializare, împrumută direct o vizualizare zero-copy pentru interogări
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Descrierea interfețelor

### BurrMap

- `from_pairs`: Construiește maparea din perechi pre-hashate `(hash, val)`; respinge hash-urile duplicate și lățimile de biți în afara intervalului
- `from_key_vals`: Construiește maparea după ce cheile de octeți sunt hashate cu `ihash::hash64`
- `get_hash` / `get_key`: Interogare pe o singură cheie
- `get_batch`: Interogare în lot pe hash-uri; scrie prefixul comun al felilor de intrare și ieșire
- `len` / `is_empty` / `bits`: Returnează numărul de chei, dacă maparea este goală și lățimea în biți a valorilor
- `bytes` / `overhead_ratio`: Returnează numărul total de octeți serializați și proporția spațiului suplimentar față de limita inferioară ideală
- `to_bytes` / `from_bytes`: Codificare și decodare în format binar, cu verificare strictă
- `as_ref`: Împrumută o vizualizare zero-copy `BurrMapRef`

### BurrMapRef

- `from_bytes`: Verifică și împrumută o felie de octeți fără alocare pe heap, fără cerințe de aliniere
- `get_hash` / `get_key` / `get_batch`: Interfețe de interogare identice cu cele din `BurrMap`
- `len` / `is_empty` / `bits`: Returnează numărul de chei, dacă maparea este goală și lățimea în biți a valorilor

### Error

- `DuplicateKey`: Intrarea conține hash-uri de chei duplicate
- `InvalidBits`: Lățimea în biți a valorii nu se află în intervalul `1..=64`
- `InvalidFormat`: Numărul magic, versiunea, indicatorii rezervați, biții de umplere sau octeții finali sunt invalizi
- `Truncated`: Bufferul de intrare se termină prematur
- `InvalidLayout`: Constrângerile antetului, ale parametrilor de nivel sau ale zonei de revenire sunt încălcate

## Dependențe conexe

- [ihash](https://crates.io/crates/ihash): Hashare deterministă, rapidă, de 64 de biți, necriptografică
- [fearless_simd](https://crates.io/crates/fearless_simd): Abstracție SIMD multiplatformă, fără `unsafe`
