# ultra_loglog

Llyfrgof amcangyfrif cymharedd UltraLogLog sy'n cefnogi `no_std` a `alloc`, sy'n gweithredu codiad cofrestr 8-bit a gwantwr FGRA ffurf-gau a ddarganfwyd gan Otmar Ertl yn VLDB 2024.

Defnyddio [fearless_simd](https://crates.io/crates/fearless_simd) i gyflymu cyfuno cofrestrau trwy fectorio, defnyddio [libm](https://crates.io/crates/libm) i ddarparu cyfrifiadau mathemategol heb std, defnyddio [ihash](https://crates.io/crates/ihash) i ddarparu hash dwydd ar gyfer bytebau.

## Asesu Perfformiad

Dyma'r canlyniadau mesuredig o'r profion safonol a wrthod mewn adol rhodd Apple Silicon.

Trwythawedd cyfuno (cymhariaeth gweithrediad cyfeirio fector a sgalar):

- `p=10` (cofrestr 1024 byt): fector `91.5 ns` (`11.19 GB/s`), sgalar `941.9 ns`, cyflymiad `10.30x`
- `p=12` (cofrestr 4096 byt): fector `370.9 ns` (`11.04 GB/s`), sgalar `4150.9 ns`, cyflymiad `11.19x`
- `p=14` (cofrestr 16384 byt): fector `1488.4 ns` (`11.01 GB/s`), sgalar `26190.1 ns`, cyflymiad `17.60x`

Trwythawedd mewnosod unigol a bath pedair ffordd wedi'i ehangu (1 miliwn o hashiau 64-bit ar hap):

- `p=10`: unigol `1.75 ns/op` (`570.5 M/s`), batch `1.59 ns/op` (`630.5 M/s`)
- `p=12`: unigol `2.32 ns/op` (`431.2 M/s`), batch `2.16 ns/op` (`463.4 M/s`)
- `p=14`: unigol `3.79 ns/op` (`263.6 M/s`), batch `3.44 ns/op` (`290.7 M/s`)

Asesu cywirdeb (cymharedd `100000`, 256 grwp treial annibynnol):

- `p=10` (cof 1024 byt): gwrediad cyfartalog `-0.034%`, gwall safonol perthynol mesuredig `2.304%`, gwerth difrinnol `2.444%`, gwerth difrinnol HyperLogLog ar yr un cof `3.250%`
- `p=12` (cof 4096 byt): gwrediad cyfartalog `-0.162%`, gwall safonol perthynol mesuredig `1.200%`, gwerth difrinnol `1.222%`, gwerth difrinnol HyperLogLog ar yr un cof `1.625%`

## Nodweddion

- Cyfyngir amrediad y paramedr cywirdeb i `4..=20`, a ddyrchodir gwall yn benodol pan fo i ffwrdd ag yr amrediad neu pan fo cywirdeb yn anghydfweddol
- Codir cofrestr un byt yn ôl `(k << 2) | h`, lle mae `0` yn golygu slef wag, mae'r 6 bit uchaf yn cofnodi'r rhanifif pennaf, a'r 2 bit isaf yn cofnodi bitiau hanes eilaidd
- Mewnosod a chyfuno'n rhannu'r un set o reolau trosglwyddo cofrestr, sy'n bodloni'r deddf newid, y deddf cysylltiant a'r deddf idempotent
- Gweithredir craidd cyfuno trwy orchymynau fector heb ganfod, gydraddol byt wrth byt â'r gweithrediad cyfeirio sgalar
- Fformat cydlynu mewnodol gyda rhif hud, fersiwn, meiddyn cadw a dilysrwydd cofrestr, yn cefnogi amcangyfrif uniongyrchol trwy olwg boriad sero-gopïo
- Gweithrediad Rust pur ddiogel, dim `unsafe`

## Arddangos Defnydd

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Sgrifennu setiau allwedd sy'n gorgyfyngu i ddau sgeg annibynnol.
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

  // Defnyddio cyfuno cofrestrau fector.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Cydlynu a dilysu a chael trwy olwg boriad sero-gopïo.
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

## Esboniad Rhyngwyneb

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: cysonion terfyn cywirdeb a hyd penbwn cydlynu
- `UltraLogLog`: sgeg amcangyfrif cymharedd newidiadwy, sy'n darparu `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: olwg darllen-unig sero-gopïo seiliedig ar bytebau cydlynu, sy'n darparu `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: ffwythiant cyfuno bytebau cofrestr lleol seiliedig ar orchymynau fector
- `merge_bytes_scalar`, `merge_reg_scalar`: ffwythiannau cyfuno sgalar cyfeirio, ar gyfer dilysu cydraddoldeb a phrawf cymharu
- `Error`: enum gwall a ddyrchodir mewn gwall dilysrwydd paramedr, cyfuno neu ddatgysylltu, sy'n gweithredu `Display` a `core::error::Error`
