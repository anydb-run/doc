# vacuum_filter

Dinamisks Vacuum Filter, kas atbalsta augstas slodzes ierakstīšanu, vaicājumus un dzēšanu, paredzēts lietošanai `no_std` vidē un pārnēsājamos vektorizācijas scenārijos.

Balstoties uz Wang & Zhou (VLDB) alternatīvās diapazona adresēšanas un simetriskas involūcijas kartēšanas metodi, saglabā lokālumu, vienlaikus nodrošinot augstu slotu izmantojumu. Ja izstumšanas ķēde pārsniedz ierobežojumu, visas aizstāšanas tiek atceltas pretējā secībā un tiek atgriezta kļūda `Error::Full`, garantējot, ka jau ierakstītās atslēgas netiks zaudētas.

Piedāvā `Vf8` un `Vf16` ar atšķirīgu parakstu platumu; abos iebūvēts vektoru spaiņu saskaņošanas kodols bez neviena `unsafe` bloka. `no_std` vidē automātiski tiek izmantota mērķplatformas pamatlinijas aizmugure.

${ ./bench.md }

## Lietošana

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Dzēš vienu atslēgu, bet pārējās ierakstītās atslēgas paliek sasniedzamas.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Masveida vaicājumos atkārtoti izmanto iepriekš aprēķinātas hašvērtības un izmanto pārklātas vektoru saskaņošanas metodes.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 samazina viltus trāpījumu iespējamību, saskarne paliek simetriska Vf8 saskarnei.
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

## Saskarne

`Vf8` un `Vf16` nodrošina simetrisku metoļu kopu:

- `with_capacity(item_n)`: piešķir spaiņu masīvu atbilstoši norādītajai ietilpībai un automātiski apstrādā tukšu ietilpību un minimālās ietilpības robežgadījumus.
- `insert_hash(hash)` / `insert_key(key)`: ieraksta iepriekš aprēķinātu hašvērtību vai sākotnējo atslēgu; ja izstumšanas ierobežojums tiek pārsniegts, visas darbības tiek pilnībā atceltas un tiek atgriezta kļūda `Error::Full`.
- `contains_hash(hash)` / `contains_key(key)`: paralēli pārbauda galveno un rezerves spaiņu parakstu slotas.
- `contains_batch(hash_li, out)`: veic masveida vaicājumus, izmantojot ievades un izvades šķēļu kopīgo sākumprefiksu.
- `delete_hash(hash)` / `delete_key(key)`: noņem vienu atbilstošu paraksta kopiju un atgriež informāciju par dzēšanas veiksmīgumu.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: atgriež pašreizējo stāvokli un parakstu glabāšanas patēriņu.
- `clear()`: iztukšo visas slotas, saglabājot jau piešķirto atmiņu.

## Kļūdu tipi

- `Error::Full`: sasniedzts izstumšanas ierobežojums, tāpēc turpmāka ierakstīšana nav iespējama; visas darbības ir pilnībā atceltas.
- `Error::CapacityOverflow`: aprēķinātā ietilpība pārsniedz adresējamas atmiņas robežas.

## Funkcionalitātes un atkarības

Pēc noklusējuma ir iespējota funkcionalitāte `std`, lai aktivizētu vektoru instrukciju izvēli izpildlaikā; izslēdzot noklusējuma funkcionalitāti, tiek izmantota tikai atkarība `alloc`.

- [ihash](https://crates.io/crates/ihash): sākotnējo atslēgu hašēšana.
- [fearless_simd](https://crates.io/crates/fearless_simd): droša un pārnēsājama vektoru saskaņošana.
