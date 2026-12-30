# vacuum_filter

Filtera Vacuum a dinamîk, piştgiriya nivîsandin, lêgerîn û jêbirina barbilind dike û ji bo senaryoyên `no_std` û vektorîzasyona portatîf hatiye sêwirandin.

Li ser bingeha nîşankirina Alternate Range û nexşandina involûtîfa sîmetrîk a Wang & Zhou (VLDB), di heman demê de ku cihîbûnê diparêze, bikaranîna bilind a slotan piştgirî dike. Dema zincîra derxistinê ji sînor derbas bibe, hemû guhertin bi rêzikê berevajî tên vegerandin û `Error::Full` tê vegerandin; bi vî awayî tê garantîkirin ku mifteyên hatine nivîsandin winda nebin.

Firehahiyên cuda yên fingerprintê yên `Vf8` û `Vf16` pêşkêş dike; her du jî navxweyî navokên vektorî yên bê `unsafe` ji bo hevgirtina kovanan dihewînin. Di hawîrdora `no_std` de bixweber backenda bingehîn a platforma hedef tê bikaranîn.

${ ./bench.md }

## Bikaranîn

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Mifteyekê jêbirin; mifteyên din ên hatine nivîsandin hîn gihîştbar dimînin.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Di lêgerîna komî de nirxên pêş-haşkirî ji nû ve tên bikaranîn û hevgirtina vektorî ya pêkveçûyî tê sepandin.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 rêjeya agahiyên derewîn kêm dike û navrû bi Vf8 re sîmetrîk dimîne.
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

## Navrû

`Vf8` û `Vf16` komeke sîmetrîk a rêbazan pêşkêş dikin:

- `with_capacity(item_n)`: li gorî kapasîteya hedefê rêzekek kovanan veqetîne; kapasîteya vala û rewşên sînorî yên kapasîteya pir kêm bixweber tên rêzkirin.
- `insert_hash(hash)` / `insert_key(key)`: nirxek pêş-haşkirî an mifteya orîjînal binivîse; dema sînorê derxistinê tê derbaskirin bi temamî vegerîne û `Error::Full` vegerîne.
- `contains_hash(hash)` / `contains_key(key)`: bi awayekî paralel slotên fingerprintê yên kovana sereke û kovana yedek hevgirtin bike.
- `contains_batch(hash_li, out)`: li gorî pêşgirê hevpar ê parçeyên têketinê û derketinê lêgerîna komî bike.
- `delete_hash(hash)` / `delete_key(key)`: nûnerekî hevgirtî yê fingerprintê rake û nîşan bide ka jêbirin serkeftî bû an na.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: rewşa heyî û lêçûna depokirina fingerprintan bixwîne.
- `clear()`: hemû slotan vala bike, lê bîra veqetandî bihêle.

## Cureyên xeletiyê

- `Error::Full`: sînorê derxistinê gihîştiye û êdî nikare tiştekî zêde bike; hemû vegerandin bi temamî hatine kirin.
- `Error::CapacityOverflow`: hesabkirina kapasîteyê ji sînorê bîra nîşankirbar derbas bûye.

## Taybetmendî û girêdayîbûn

Di vebijarka standard de taybetmendiya `std` çalak e da ku belavkirina fermanên vektorî di dema xebitandinê de dest pê bike; piştî vemirandina taybetmendiyên standard tenê bi `alloc` girêdayî ye.

- [ihash](https://crates.io/crates/ihash): ji bo hesabkirina haşê mifteyên orîjînal.
- [fearless_simd](https://crates.io/crates/fearless_simd): ji bo hevgirtina vektorî ya ewle û portatîf.
