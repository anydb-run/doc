# vacuum_filter

Dinamiese Vacuum Filter, ondersteun hoë-belasting skrywe, navrae en uitwissing, gerig op `no_std` en draagbare vektorisasie-situasies.

Gebaseer op Wang & Zhou se (VLDB) Alternate Range-adresering en simmetriese involusie-afbeelding, ondersteun hoë slotbenutting terwyl lokaliteit behou word. Wanneer die uitwissingketenbeperking oorskry word, word alle vervanginge in omgekeerde volgorde teruggerol en word `Error::Full` teruggegee, wat verseker dat geskrywe sleutels nie verloor word nie.

Bied `Vf8` en `Vf16` met verskillende vingafdrukbreedtes, beide met 'n ingeboude nul-`unsafe` vektoriese bakpasmaak-kern; in `no_std`-omgewings word die teikenplatform-baseline-agterkant outomaties gebruik.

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

  // Verwyder een sleutel, ander geskrywe sleutels bly bereikbaar.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Batch-navrae hergebruik voor-gehashte waardes en gebruik oorgevlegde vektorpasmaak.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 verlaag die vals-positieweiksyfer, die koppelvlak bly simmetries met Vf8.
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

## Koppelvlak

`Vf8` en `Vf16` stel 'n simmetriese metodeset beskikbaar:

- `with_capacity(item_n)`: Skep die bak-opstelling volgens die teikinkapasiteit, hanteer outomaties nul-kapasiteit en baie klein kapasiteitsgrense.
- `insert_hash(hash)` / `insert_key(key)`: Skryf 'n voor-gehashte waarde of oorspronklike sleutel; by oorskryding van die uitwissingbeperking word volledig teruggerol en `Error::Full` teruggegee.
- `contains_hash(hash)` / `contains_key(key)`: Gelyktydige pasmaking van vingafdruk-slaae in primêre en reserve-bakke.
- `contains_batch(hash_li, out)`: Batch-navraag volgens die gemense prefiks van invoer- en uitvoer-snytstukke.
- `delete_hash(hash)` / `delete_key(key)`: Verwyder een passende vingafdruk-kopie, gee terug of die verwydering suksesvol was.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: Lees die huidige status en vingafdruk-opsberg-oorhead.
- `clear()`: Maak alle slaae leeg en behou toegeweë geheue.

## Fouttipes

- `Error::Full`: Uitwissingbeperking bereik, kan nie inskryf voortgaan nie, volledige terugrol voltooi.
- `Error::CapacityOverflow`: Kapasiteitsberekening oorskry die adresseerbare geheuebereik.

## Eienskappe en afhanklikhede

Die `std`-eienskap is verstekelik geaktiveer om loop-tyd vektor-instruksie-aanstuur toe te laat; nadat verstekkiele eienskappe gedeactiveer is, staat dit slegs op `alloc`.

- [ihash](https://crates.io/crates/ihash): Hashberekening van oorspronklike sleutels.
- [fearless_simd](https://crates.io/crates/fearless_simd): Veilige, draagbare vektorpasmaak.
