# vacuum_filter

Dynamische Vacuum Filter, met ondersteuning voor schrijven, opvragen en verwijderen onder hoge belasting, gericht op `no_std`- en portable vectorisatiescenario's.

Gebaseerd op Alternate Range-addressering en symmetrische involutieve afbeelding van Wang & Zhou (VLDB), met hoge slotuitbating bij behoud van localiteit. Wanneer de uitstootketen de limiet overschrijdt, worden alle vervangingen in omgekeerde volgorde teruggeroeld en wordt `Error::Full` teruggegeven, zodat reeds ingeschreven sleutels niet verloren gaan.

Biedt `Vf8` en `Vf16` met verschillende fingerprintbreedtes, beide met een ingebouwde vectorisatiekernel voor bucketmatching zonder `unsafe`; in `no_std`-omgevingen wordt automatisch de baselinebackend van het doelplatform gebruikt.

${ ./bench.md }

## Gebruik

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Verwijdert één sleutel; overige ingeschreven sleutels blijven bereikbaar.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Batchquery's hergebruiken pre-hashwaarden en maken gebruik van geïnterleaved vectormatching.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 verlaagt de ratio van valse positieven; de interface blijft symmetrisch met Vf8.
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

`Vf8` en `Vf16` bieden een symmetrische set methoden:

- `with_capacity(item_n)`: allocateert een bucket-array op basis van de doelcapaciteit en behandelt automatisch de randgevallen van lege en zeer kleine capaciteit.
- `insert_hash(hash)` / `insert_key(key)`: schrijft een pre-hashwaarde of een oorspronkelijke sleutel; bij overschrijding van de uitstootlimiet wordt volledig teruggeroeld en wordt `Error::Full` teruggegeven.
- `contains_hash(hash)` / `contains_key(key)`: matcht parallel de fingerprint-slots in de primaire en reserve-buckets.
- `contains_batch(hash_li, out)`: voert batchquery's uit op basis van de gemeenschappelijke prefix van de invoer- en uitvocslices.
- `delete_hash(hash)` / `delete_key(key)`: verwijdert één matchende fingerprint-kopie en geeft terug of de verwijdering geslaagd is.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: leest de huidige status en de opslagoverhead van de fingerprints.
- `clear()`: maakt alle slots leeg en behoudt het toegewezen geheugen.

## Fouttypes

- `Error::Full`: uitstootlimiet bereikt, verdere invoer is niet mogelijk; alle vervangingen zijn teruggeroeld.
- `Error::CapacityOverflow`: capaciteitsberekening valt buiten het adresseerbare geheugengebied.

## Features en afhankelijkheden

De `std`-feature is standaard ingeschakeld om runtime-instructiedispatch voor vectorisatie te activeren; na het uitschakelen van de standaardfeatures is er uitsluitend een afhankelijkheid van `alloc`.

- [ihash](https://crates.io/crates/ihash): hashberekening van oorspronkelijke sleutels.
- [fearless_simd](https://crates.io/crates/fearless_simd): veilige, portable vectormatching.
