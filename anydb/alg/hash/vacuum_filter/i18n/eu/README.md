# vacuum_filter

Vacuum Filter dinamikoak, karga handiko idazketa, bilaketa eta ezabatzeak onartzen ditu, `no_std` eta garraiatzeko bektoreztapen-eszenatokiak helburu.

Wang & Zhou (VLDB)-ren Alternate Range helbideratzean eta mapaketa simetrikoin oinarrituta, lokalitatea mantenduz sloten erabilera handia onartzen du. Kanporatze-katearen mugara iritsiz gero, ordezkapen guztiak ordena alderantziz desegiten ditu, eta `Error::Full` itzultzen du; horrela, idatzitako giltzak ez dira galduko.

`Vf8` eta `Vf16` hatz-marka-zabalerak eskaintzen ditu; biak zero `unsafe` erabiliz bektore-bazken parekatze-nukleo integratua dute. `no_std` inguruneetan, helburuko plataforma-oinarrirako atzealdea automatikoki erabiltzen da.

${ ./bench.md }

## Erabilera

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Giltza bat ezabatzen du; gainerako idatzitako giltzak iritsgarri mantentzen dira.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Talde-bilaketak aurre-hashatutako balioak berrerabiltzen ditu, eta bektoreen parekatze sakabanatua erabiltzen du.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // `Vf16`-k faltsu-positiboen tasa murrizten du, eta interfazea `Vf8`-renarekin simetrikoa da.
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

## Interfazea

`Vf8` eta `Vf16`-k metodo-multzo simetrikoa eskaintzen dute:

- `with_capacity(item_n)`: bazken-arraya helburuko edukieraren arabera esleitzen du, eta edukiera hutsaren eta edukiera txikien muga-egoerak automatikoki kudeatzen ditu.
- `insert_hash(hash)` / `insert_key(key)`: aurre-hashatutako balioa edo jatorrizko giltza idazten du; kanporatze-mugara iritsiz gero, desegite osoa egiten du eta `Error::Full` itzultzen du.
- `contains_hash(hash)` / `contains_key(key)`: nagusi eta ordezko bazkenetako hatz-marka-slotak paraleloki parekatzen ditu.
- `contains_batch(hash_li, out)`: sarrerako eta irteerako sliceen aurre-oin arruntean oinarritutako talde-bilaketa egiten du.
- `delete_hash(hash)` / `delete_key(key)`: bat datorren hatz-markaren kopia bat kentzen du, eta ezabatzea arrakastaz gertatu den itzultzen du.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: uneko egoera eta hatz-marken biltegiratze-kostua irakurtzen ditu.
- `clear()`: slot guztiak husten ditu, baina esleitutako memoria gordetzen du.

## Akats-motak

- `Error::Full`: kanporatze-mugara iritsi da eta ezin da gehiago sartu; desegite osoa egin da.
- `Error::CapacityOverflow`: edukieraren kalkulua helbideragarriko memoria-eremutik kanpora iritsi da.

## Ezaugarriak eta mendekotasunak

Lehenespenz, `std` ezaugarria aktibatuta dago, exekuzio-denborako bektore-instrukzioen banaketa ahalbidetzeko; ezaugarri lehenetsia desaktibatuta, `alloc` baino ez da behar.

- [ihash](https://crates.io/crates/ihash): jatorrizko giltzen hash-kalkulua.
- [fearless_simd](https://crates.io/crates/fearless_simd): bektoreen parekatze segurua eta garraiatzeko modukoa.
