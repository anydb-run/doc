# ultra_loglog

Leabharlann meacaidh meud UltraLogLog a tha a' toirt taic do `no_std` is `alloc`, a' cur an gnìomh a' chòdaidh registrear 8-bhid a chuir Otmar Ertl air a shon aig VLDB 2024 is meadhadair FGRA ann an cruth-dhùinte.

A' cleachdadh [fearless_simd](https://crates.io/crates/fearless_simd) airson aonachadh registrear bheactraichte, a' cleachdadh [libm](https://crates.io/crates/libm) airson àireamhan matamataig gun leabharlann-ghnàth, a' cleachdadh [ihash](https://crates.io/crates/ihash) airson hash bayt le dìreach.

## Deuchadh Feumaireachd

Seo na toraidhean fìor bho bhith a' ruith deuchainnean-bas air an togail sgaoilidh air Apple Silicon.

Caolas aonachaidh (coimeas eadar an t-ionad bheactraichte is an t-ionad sealar-tionndaidh):

- `p=10` (registrear 1024 bayt): beactraichte `91.5 ns` (`11.19 GB/s`), sealar `941.9 ns`, luathachadh `10.30x`
- `p=12` (registrear 4096 bayt): beactraichte `370.9 ns` (`11.04 GB/s`), sealar `4150.9 ns`, luathachadh `11.19x`
- `p=14` (registrear 16384 bayt): beactraichte `1488.4 ns` (`11.01 GB/s`), sealar `26190.1 ns`, luathachadh `17.60x`

Caolas ciodachaidh aon-fhillte is buidheann leudachadh ceithir-shlighe (1 millean hash 64-bhid air thuaiream):

- `p=10`: aon-fhillte `1.75 ns/op` (`570.5 M/s`), buidheann `1.59 ns/op` (`630.5 M/s`)
- `p=12`: aon-fhillte `2.32 ns/op` (`431.2 M/s`), buidheann `2.16 ns/op` (`463.4 M/s`)
- `p=14`: aon-fhillte `3.79 ns/op` (`263.6 M/s`), buidheann `3.44 ns/op` (`290.7 M/s`)

Deuchadh mionaideachd (meud `100000`, 256 deuchainn neo-eisimeileach):

- `p=10` (cuimhne 1024 bayt): meadhan-eadar-dhealachadh `-0.034%`, mearachd stannardach choimeasgach fìor `2.304%`, luach teòiridheach `2.444%`, luach teòiridheach HyperLogLog le cuimhne co-ionann `3.250%`
- `p=12` (cuimhne 4096 bayt): meadhan-eadar-dhealachadh `-0.162%`, mearachd stannardach choimeasgach fìor `1.200%`, luach teòiridheach `1.222%`, luach teòiridheach HyperLogLog le cuimhne co-ionann `1.625%`

## Feartan

- Tha raon a' phrarama mionaideachd air a chuingealachadh gu `4..=20`, mearachd soilleir air a thilleadh nuair a tha e taobh a-muigh an raoin no gun aonachd mionaideachd
- Tha an registrear aon-bhid air a chòdachadh mar `(k << 2) | h`, `0` a' ciallachadh slot falamh, na 6 bhid àirde a' clàradh an raon phrìomh, na 2 bhit ìosal a' clàradh bitt eachdraidh dhìreach
- Tha ciodachadh is aonachadh a' roinn an aon rèitheal gluaiseachd registrear, a' sàsachadh lagh a' chumaidh, lagh a' cheangail, is lagh a' bhuaidh cho-ionaidseach
- Tha an niadh aonachaidh air a chur an gnìomh le seòlaidhean beactar gun bheàinn, co-ionann bhithe gu bhithe ris an t-ionad sealar-tionndaidh
- Seirficheadh togte le àireamh-dheatach, tionndadh, raon glèidhte is dearbhadh laghalachd registrear, a' toirt taic do shealladh emairte gun chopaigeadh airson meacadh dìreach
- Cur-a-n-a-mhachd Rust sàbhailte gu tur, neoni `unsafe`

## Dearbhadh Cleachdaidh

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Cuir seataichean eucalair le eadar-dhùnadh a-steach do dhà sgeids neo-eisimeileach.
  for id in 0..50_000u64 {
    let key = format!("user:{id}");
    left.add_key(key.as_bytes());
  }
  for id in 25_000..75_000u64 {
    let key = format!("user:{id}");
    right.add_key(key.as_bytes());
  }

  let est_left = left.estimate();
  let est_right = right.estimate();

  // Cleachd aonachadh registrear bheactraichte.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Seirfich is dearbhaich is leugh tro shealladh emairte gun chopaigeadh.
  let raw = left.to_bytes();
  let view = UltraLogLogRef::from_bytes(&raw).expect("valid bytes");
  assert_eq!(view.precision(), left.precision());
  assert_eq!(view.as_bytes(), left.as_bytes());

  println!(
    "p={} reg_bytes={} serialized_bytes={}",
    left.precision(),
    left.len(),
    raw.len()
  );
  println!(
    "left={est_left:.1} (actual=50000) right={est_right:.1} (actual=50000) merged={est_merged:.1} (actual=75000)"
  );
}
```

## Mìneachadh Earrainn

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: cunbhalan crìochan mionaideachd is fad cheann seirfiche
- `UltraLogLog`: sgeids meacaidh meud atharrachail, a' toirt `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: sealladh leughadh-a-mhàin gun chopaigeadh stèidhichte air baytaichean seirfiche, a' toirt `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: gnìomh aonachadh bayt registrear anns an àite stèidhichte air seòlaidhean beactar
- `merge_bytes_scalar`, `merge_reg_scalar`: gnìomhan aonachaidh sealar-tionndaidh airson dearbhadh co-ionannachd is deuchadh coimeas
- `Error`: enum mearachd air a thilleadh nuair nach deach dearbhadh praramaichean, aonachadh is seirficheadh-dhà gu ceart, a' cur an gnìomh `Display` is `core::error::Error`
