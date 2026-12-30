# vacuum_filter

Vacuum Filter dinimeach, le taic airson sgrìobhadh, ceistean is sguabadh fo luadh àrd, airson suidheachaidhean `no_std` is veactrachadh glèidhteach.

Stèidhichte air seòlaidhean Alternate Range is mapadh co-chothromach inbh-thoillteach bho Wang & Zhou (VLDB), a' còrdadh ri cleachdadh àrd nan locan fhad 's a tha ionadachd air a chumail. Nuair a bhristear ceann-uisge sreath sgaraidh, thèid gach cur-ann-an-àite a thilleadh ann an òrdugh air ais, is `Error::Full` a thillear, a' dèanamh cinnteach nach deach iuchraichean air an sgrìobhadh a chall.

Thèid `Vf8` is `Vf16` le leud fiangais eadar-dhealaichte a sholarachadh, gach fear le niùclas cothromachaidh veactrach cunn gun `unsafe` sam bith; ann an suidheachaidhean `no_std`, cleachdar cùl-ùrlar bun-stèidh a' phlatafoim-mharc gu fèin-ghnàthach.

${ ./bench.md }

## Cleachdadh

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // Sguab iuchair a-mach; fanas na h-iuchraichean eile air an sgrìobhadh ruigsinneach.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // Ceistean bailear ag ath-chleachdadh luachan ro-ghàrraichte, le cothromachadh veactrach eadar-shuaichte.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Tha Vf16 a' lùghdachadh ìre mhearachd-dhìreach; tha an eadar-aghaidh co-chothromach ri Vf8.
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

## Eadar-aghaidh

Tha `Vf8` is `Vf16` a' cur an cèill seata cho-chothromach de mhodhan:

- `with_capacity(item_n)`: a' seòladh cruinneag cunn a rèir comas-sùil, le làimhseachadh fèin-ghnàthach air feartan comas-falamh is comas glè bheag.
- `insert_hash(hash)` / `insert_key(key)`: a' sgrìobhadh luach ro-ghàrraichte no iuchair thùsail; nuair a bhristear ceann-uisge sgaraidh, thèid toirt air ais gu tur is `Error::Full` a thilleadh.
- `contains_hash(hash)` / `contains_key(key)`: a' cothromachadh locan fiangais anns a' chun phrìomhail is a' chun cùl gu co-ìomhaigh.
- `contains_batch(hash_li, out)`: ceistean bailear a rèir a' chinn-ruaime choitcheann eadar na sliseanan a-steach is a-mach.
- `delete_hash(hash)` / `delete_key(key)`: a' toirt air falbh aon lethbhreac de fhhiangas cothromach, a' tilleadh a bheil an sguabadh air a dhèanamh gu rathail.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: a' leughadh a' chumha làithrich is càl stòraidh nan fiangas.
- `clear()`: a' fhalamhachadh gach loca le cuimhe air a seòladh air a cumail.

## Seòrsaichean Mearachd

- `Error::Full`: chaidh ceann-uisge sgaraidh a ruighinn, chan urrainn tuilleadh a shònrachadh, toirt air ais gu tur air a chur an gnìomh.
- `Error::CapacityOverflow`: tha àireamhachadh comas air a dhol thar raon cuimhe in-àiteachail.

## Feartan is Cùmhaighean

Thèid an fheart `std` a chur an comh air adhart airson seòlaidhean veactrachaidh aig àm ruith; le na feartan àbhaisteach air dhàin, leanar `alloc` a-mhàin.

- [ihash](https://crates.io/crates/ihash): àireamhachadh gàrr iuchraichean tùsail.
- [fearless_simd](https://crates.io/crates/fearless_simd): cothromachadh veactrach sàbhailte is glèidhteach.
