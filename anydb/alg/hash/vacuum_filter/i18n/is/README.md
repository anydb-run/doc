# vacuum_filter

Dynamísk Vacuum Filter sem styður við hátt skrárnálag, fyrirspurnir og eyðingu og er ætlað fyrir `no_std` og færanlegar vektoriseraðar notkunartilvik.

Byggist á Alternate Range-adresseringu og samhverfri tvíhliða afmyndun Wang & Zhou（VLDB） sem styður háa nýtingu rása jafnframt því að viðhalda staðbundinni aðgengi. Þegar keðja útrýminga fer yfir takmarkið eru allar skiptingar afturkölluð í öfugri röð og `Error::Full` skilað, sem tryggir að skráðir lyklar glatist ekki.

Býður upp á mismunandi fingurmerkjábreddur hjá `Vf8` og `Vf16`, en báðir innihalda kjarna fyrir vektorbundið samsvörun rása án nokkurs `unsafe`; í `no_std`-umhverfi er sjálfkrafa notaður grunnbakhliðarmódel markvettvangsins.

${ ./bench.md }

## Notkun

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Eyðir einum lykli en heldur öllum öðrum skráðum lyklum aðgengilegum.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Endurnýtar forskipta hashgildi við hópviðspurnir og notar fléttaða vektorasamsvörun.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 dregur úr hlutfalli falskra jákvæðra niðurstaðna en viðmótið er samhverft Vf8.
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

## Viðmót

`Vf8` og `Vf16` bjóða upp á samhverfan safna aðferða:

- `with_capacity(item_n)`: Úthlutar rásarfylki samkvæmt markgetu og sér sjálfkrafa um tóma getu og jaðartilvik með mjög lítilli getu.
- `insert_hash(hash)` / `insert_key(key)`: Skráir forskipta hashgildi eða upprunalegan lykil; þegar útrýmingarfyrirbæri fer yfir takmarkið eru allar breytingar afturkölluð og `Error::Full` skilað.
- `contains_hash(hash)` / `contains_key(key)`: Samkvæmir fingurmerkjarásum í aðal- og vararásum samhliða.
- `contains_batch(hash_li, out)`: Framkvæmir hópviðspurn samkvæmt sameiginlegu forskeyti inntaks- og úttakssneiða.
- `delete_hash(hash)` / `delete_key(key)`: Fjarlægir eitt samsvöruð eintak fingurmerkis og skilar því hvort eyðing tókst.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: Lesa núverandi ástand og geymslukostnað fingurmerkja.
- `clear()`: Tæmir allar rásir en varðveitir úthlutað minni.

## Villutegundir

- `Error::Full`: Hámark útrýminga hefur verið náð og fleiri innskráningar geta ekki framkvæmst; allar breytingar hafa verið afturkallaðar.
- `Error::CapacityOverflow`: Útreikningur getu fer yfir minnisbil sem hægt er að adressera.

## Eiginleikar og háð

Sjálfgefið er að eiginleikinn `std` sé virkjaður til að kveikja á úthlutun vektorleiðbeininga á keyingartíma; þegar sjálfgefinn eiginleiki er slökkt á er eingöngu stuðningur við `alloc`.

- [ihash](https://crates.io/crates/ihash): Reiknar hashgildi upprunalegra lykla.
- [fearless_simd](https://crates.io/crates/fearless_simd): Öryggisleg og færanleg vektorasamsvörun.
