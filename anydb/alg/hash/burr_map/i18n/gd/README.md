# burr_map

Co-dhùnadh Bumped Ribbon Retrieval (BuRR) airson mapa iuchair–luach stèidhichte dì-readh-fhaigh, a' toirt taic do stòradh luachan le leud-ghiotair sam bith (1 gu 64 giotair), cosgais àrainn faisg air ìre-ìosal teòiridh fhiosrachaidh, sealladh gun chùpachadh gun rùintean cothromachaidh, agus ceistean iomlaid dot vectorach GF(2) bannach stèidhichte air `fearless_simd`.

${ ./bench.md }

## Feartan

- Co-dhùnadh glan `no_std` + `alloc`, gun chòd `unsafe`
- A' cleachdadh siostam loidsinneach bannach ioma-shreathach agus tairgseal fàsa sgapaidh (bump threshold), le teirmean deireannach a' tuiteam ann an roinn tursainn òrdaithe miona, gus togail soirbheachail sheata iuchraichean so-choimeasach a dhiùrachadh
- Tha luachan sgrìobhte air an gearradh gu fèin-ghluasadach le màsc leud-ghiotair, agus nuair a thathar a' ceisteadh iuchair nach eil air a ghabhail, thilgear luach sam bith den aon leud-ghiotair air ais
- Foirmal sreathaidh caochlaidh le barran, le dearbhadh slàn air an àireamh-magic, an t-arr, leud-ghiotair, còrd, bittaa lìonaidh is mòr-dhìomhair deireannach aig àm fhaidhich, a' toirt taic do chomas còpachaidh gun chùpachadh air slise baidh sam bith
- Airson leudan-ghiotair coitcheann le cothromachadh baidh (8, 16, 32, 64 giotair), tha iomlaid dot SIMD gun bheannta agus ceist baidh ceithir-slèat mheasgte ri fhaighinn, le tursainn gu ìre bheactar-bun aig àm-chompil sa chumra `no_std`

## Sealltain cleachdaidh

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Togail mapa stèidhichte dì-readh-fhaigh le leud-luach 8 giotair
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // A' ceisteadh le sealladh gun chùpachadh dìreach an dèidh sreathachadh
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Mìneachadh eadar-aghaidh

### BurrMap

- `from_pairs`: togail mapa bho phuaragan `(hash, val)` ro-mhasaithe, a' caitheamh mhasa duplach is leud-ghiotair thar chrìoch
- `from_key_vals`: togail mapa às deidh mhasadh iuchraichean baidh le `ihash::hash64`
- `get_hash` / `get_key`: ceist iuchair-shingil
- `get_batch`: ceist mhasa baidh, a' sgrìobhadh don fho-mhòr cumanta eadar an t-slise cur-a-steach is an t-slise toraidh
- `len` / `is_empty` / `bits`: a' tilleadh àireamh nan iuchraichean, a bheil e falamh, is leud-ghiotair a' luach
- `bytes` / `overhead_ratio`: a' tilleadh àireamh slàn nan giotrairean sreathaichte is co-mheas àrainn eileach an coimeas ris an ìre-ìosal ideal
- `to_bytes` / `from_bytes`: foirmal binir le dearbhadh caochlaidh air codec is fhaidheachd
- `as_ref`: comas còpachaidh gu sealladh gun chùpachadh `BurrMapRef`

### BurrMapRef

- `from_bytes`: dearbhadh gun àrach stòir is comas còpachadh slise baidh, gun rùintean cothromachaidh
- `get_hash` / `get_key` / `get_batch`: eadar-aghaidh ceistean co-ionann ri `BurrMap`
- `len` / `is_empty` / `bits`: a' tilleadh àireamh nan iuchraichean, a bheil e falamh, is leud-ghiotair a' luach

### Error

- `DuplicateKey`: tha mhasa iuchair duplach anns an cur-a-steach
- `InvalidBits`: leud-ghiotair a' luach chan eil taobh a-staigh `1..=64`
- `InvalidFormat`: àireamh-magic, barr, bratach glèidhte, bittaa lìonaidh no giotrairean deireannach neo-dhligheach
- `Truncated`: tha an t-àmhach cur-a-steach a' toirt deireadh ro thràth
- `InvalidLayout`: tha co-dhàimh cinn, paramadairean shreath no co-dhàimh roinn-tursain air an briseadh

## Buaidhean co-cheangailte

- [ihash](https://crates.io/crates/ihash): mhasa sùbailte luath 64 giotair neo-chrioptach
- [fearless_simd](https://crates.io/crates/fearless_simd): abstairt SIMD eadar-phlataform gun `unsafe`
