# vacuum_filter

Filtri dinamik Vacuum, i cili mbështon shkrim, kërkim dhe fshirje me ngarkesë të lartë, i synuar për skenarë `no_std` dhe vektorizim portativ.

Bazuar në adresimin Alternate Range dhe mapimin simetrik të inkombitësisë së Wang & Zhou (VLDB), mbështon përdorim të lartë të vendeve duke ruajtur lokalitetin. Kur zinxhiri i dëbimeve e tejkalon kufirin, i kthen prapa të gjitha zëvendësimet në rend të kundërt dhe kthen `Error::Full`, duke garantuar që çelësat e shkruar të mos humbasin.

Ofron gjerësi të ndryshme gjurmësh `Vf8` dhe `Vf16`, të dyja me bërthamë të integruar për përputhjen e kovave vektoriale me zero `unsafe`; në mjedisin `no_std` përdor automatikisht backend-in bazë të platformës së synuar.

${ ./bench.md }

## Përdorimi

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Fshin një çelës; çelësat e tjerë të shkruar mbeten të arritshëm.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Kërkimet në grup ripërdorin vlerat e parahashuara dhe përdorin përputhje të ndërthurura vektoriale.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // `Vf16` zvogëlon normën e rezultateve pozitive rreme; ndërfaqja mbetet simetrike me `Vf8`.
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

## Ndërfaqja

`Vf8` dhe `Vf16` ofrojnë një bashkësi metodash simetrike:

- `with_capacity(item_n)`: ndan një varg kovash sipas kapacitetit të synuar; trajton automatikisht kufijtë e kapacitetit zero dhe shumë të vogël.
- `insert_hash(hash)` / `insert_key(key)`: shkruan vlerën e parahashuar ose çelësin fillestar; në kufirin e dëbimeve, i kthen prapa të gjitha ndryshimet dhe kthen `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: përputh paralelisht vendet e gjurmëve në kovën kryesore dhe atë rezervë.
- `contains_batch(hash_li, out)`: kryen kërkime në grup sipas prefiksit të përbashkët të shiritave të hyrës dhe të daljes.
- `delete_hash(hash)` / `delete_key(key)`: heq një kopje përputhëse të gjurmës dhe kthen nëse fshirja u krye me sukses.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: lexon gjendjen aktuale dhe koston e ruajtjes së gjurmëve.
- `clear()`: zbraz të gjitha vendet dhe ruan memorien e ndarë.

## Llojet e gabimeve

- `Error::Full`: arriti kufirin e dëbimeve, shtimi nuk mund të vazhdojë; të gjitha ndryshimet u kthyen prapa.
- `Error::CapacityOverflow`: llogaritja e kapacitetit e tejkaloi gamën e adresueshme të memories.

## Karakteristikat dhe varësitë

Karakteristika `std` është e aktivizuar si parazgjedhje për shpërndarjen e udhëzimeve vektoriale në kohën e ekzekutimit; pas çaktivizimit të karakteristikave parazgjedhse, mbështetet vetëm te `alloc`.

- [ihash](https://crates.io/crates/ihash): llogaritja e hash-it të çelësave fillestarë.
- [fearless_simd](https://crates.io/crates/fearless_simd): përputhje vektoriale e sigurt dhe portative.
