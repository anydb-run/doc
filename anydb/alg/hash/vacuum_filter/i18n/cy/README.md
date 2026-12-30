# vacuum_filter

Masgell Vacuum dynaidd, sy'n cefnogi ysgrifennu, ymholiadau a dileu dan bart uchel, wedi'i anelu at senarios `no_std` a fectorio portadwy.

Yn seiliedig ar gyfeirio Alternate Range a mapio involution cymesur Wang & Zhou (VLDB), mae'n cefnogi defnydd uchel o slotiau tra'n cadw lleoleidd-dra. Pan fydd cadwyn gwaredu'n gorffen y terfyn, mae'n dadwneud pob disodliad mewn trefn wrthdro ac yn dychwelyd `Error::Full`, gan sicrhau na chaiff allweddi a ysgrifennwyd eu colli.

Mae'n darparu lledau byngedyn gwahanol â `Vf8` a `Vf16`, gyda chraidd fectorau cyfatebu bwcedi heb unrhyw `unsafe`; mewn amgylchedd `no_std`, mae'n defnyddio'r cefndir sylfaenol y platfform targed yn awtomatig.

${ ./bench.md }

## Defnydd

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Dileu un allwedd, gan gadw'r holl allweddi eraill a ysgrifennwyd yn hygyrch.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Mae ymholiadau swmp yn ail-ddefnyddio gwerthoedd rhag-hacio, gan ddefnyddio cyfatebiad fectorau cydblethog.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Mae Vf16 yn lleihau'r gyfradd o bositifau ffug, tra'n cadw'r rhyngwyneb yn gymesur â Vf8.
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

## Rhyngwyneb

Mae `Vf8` a `Vf16` yn datgelu set gyfatebol o ddulliau:

- `with_capacity(item_n)`: neilltuo treflenni bwcedi yn ôl y capasiti targed, gan drin capasiti gwag a therfynau capasiti isel yn awtomatig.
- `insert_hash(hash)` / `insert_key(key)`: ysgrifennu gwerth rhag-hacio neu'r allwedd wreiddiol; pan fydd gwaredu'n gorffen y terfyn, dadwneud yn llawn a dychwelyd `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: cyfateb yn gyfochrog â slotiau byngedyn y bwcedi prif a'r bwcedi wrth gefn.
- `contains_batch(hash_li, out)`: ymholi mewn swmp yn seiliedig ar ragflaen cyffredin y darnau mewnbwn a'r allbwn.
- `delete_hash(hash)` / `delete_key(key)`: tynnu un copi cyfatebol o'r byngedyn, a dychwelyd a gafodd ei ddileu'n llwyddiannus.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: darllen y cyflwr presennol a chost storio'r byngedyn.
- `clear()`: clirio pob slot tra'n cadw'r cof a neilltuwyd.

## Mathau camgymeriadau

- `Error::Full`: cyrraedd y terfyn gwaredu ac methu parhau ag ychwanegu, gyda'r holl dadwneud wedi'i gwblhau.
- `Error::CapacityOverflow`: mae'r cyfrifiad capasiti wedi gorffen ystod cof cyfeirio sydd ar gael.

## Nodweddion a dibyniaethau

Mae'r nodwedd `std` wedi'i galluogi yn ddiofyn i agor anfon gorchmynion fector ar adeg rhedeg; ar ôl diffodd y nodwedd ddiofyn, dim ond `alloc` y mae'n dibynnu arni.

- [ihash](https://crates.io/crates/ihash): cyfrifo hacio'r allweddi gwreiddiol.
- [fearless_simd](https://crates.io/crates/fearless_simd): cyfatebiad fectorau diogel a phortadwy.
