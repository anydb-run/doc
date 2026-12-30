# vacuum_filter

Dinamični Vacuum Filter podpira visokozasilno zapisovanje, poizvedbe in brisanje; namenjen je okolju `no_std` in prenosljivim vektorskim scenarijem.

Temelji na naslavljanju Alternate Range in simetričnem involucijskem preslikovanju iz dela Wang & Zhou (VLDB), ki ohranja lokalnost in hkrati omogoča visoko izkoriščenost rež. Ko veriga izrinjanja preseže omejitev, se vse zamenjave povrnejo v nasprotnem vrstnem redu in vrne se `Error::Full`, s čimer se zagotovi, da zapisani ključi ne bodo izgubljeni.

Ponuja prstne odtise različnih širin (`Vf8` in `Vf16`), obe z vgrajenim jedrom vektorskega ujemanja kopic brez `unsafe`; v okolju `no_std` se samodejno uporabi osnovni backend ciljne platforme.

${ ./bench.md }

## Uporaba

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Odstrani en ključ, preostali zapisani ključi pa ostanejo dosegljivi.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Masovne poizvedbe ponovno uporabljajo vnaprej izračunane vrednosti hasha in uporabljajo prepleteno vektorsko ujemanje.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 zmanjša stopnjo lažnih zadetkov, vmesnik pa ostaja simetričen z Vf8.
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

## Vmesnik

`Vf8` in `Vf16` izpostavljata simetričen nabor metod:

- `with_capacity(item_n)`: dodeli polje kopic glede na ciljno prostornino in samodejno obravnava prazno prostornino ter meje izjemno majhne prostornine.
- `insert_hash(hash)` / `insert_key(key)`: vpiše vnaprej izračunano vrednost hasha ali izvorni ključ; pri presegy omejitve izrinjanja se vse spremembe popolnoma povrnejo in vrne se `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: vzporedno ujema reže prstnih odtisov v glavni in rezervni kopici.
- `contains_batch(hash_li, out)`: izvaja masovno poizvedbo glede na skupni začetni del vhodnega in izhodnega rezila.
- `delete_hash(hash)` / `delete_key(key)`: odstrani eno ujemajočo se kopijo prstnega odtisa in vrne, ali je bilo brisanje uspešno.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: vrnejo trenutno stanje in stroške shranjevanja prstnih odtisov.
- `clear()`: izbriše vse reže in ohrani že dodeljeni pomnilnik.

## Vrste napak

- `Error::Full`: dosežena je zgornja meja izrinjanja, nadaljnje vstavljanje ni mogoče; vse spremembe so bile povrnjene.
- `Error::CapacityOverflow`: izračunana prostornina presega naslovljivi obseg pomnilnika.

## Značilnosti in odvisnosti

Privzeto je omogočena značilnost `std`, ki vključuje razporejanje vektorskih navodil med izvedbo; po izklopu privzetih značilnosti je odvisnost omejena le na `alloc`.

- [ihash](https://crates.io/crates/ihash): izračun hasha izvornih ključev.
- [fearless_simd](https://crates.io/crates/fearless_simd): varno in prenosljivo vektorsko ujemanje.
