# ultra_loglog

Pirtûka texmînkirina kardinalîteya UltraLogLog a piştgirîya `no_std` û `alloc` ye, kodkirina registerên 8-bitî û texmînkerê FGRA yê bi formûla girtî yê Otmar Ertl di VLDB 2024 de pêşniyar kirî pêk tîne.

Bi [fearless_simd](https://crates.io/crates/fearless_simd) yekparekirina registeran bi vektorî bilez dike, bi [libm](https://crates.io/crates/libm) hesabkirinên matematîkî yên bê pirtûkxaneya standard pêşkêş dike û bi [ihash](https://crates.io/crates/ihash) hashkirina standard a byteyan peyda dike.

## Nirxandina performansê

Encamên pîvandina benchmarkê yên li ser avahiya belavkirî ya Apple Silicon wiha ne.

Kapasîteya yekparekirinê (berawirdkirina pêkanîna vektorî bi ya referansa skaler):

- `p=10` (registerên 1024 byteyan): vektorî `91.5 ns` (`11.19 GB/s`), skaler `941.9 ns`, bilezkirin `10.30x`
- `p=12` (registerên 4096 byteyan): vektorî `370.9 ns` (`11.04 GB/s`), skaler `4150.9 ns`, bilezkirin `11.19x`
- `p=14` (registerên 16384 byteyan): vektorî `1488.4 ns` (`11.01 GB/s`), skaler `26190.1 ns`, bilezkirin `17.60x`

Kapasîteya têxistina yekcarî û batchî bi vekirina çar-riyî (1 milyon hashên 64-bitî yên tesadufî):

- `p=10`: yekcarî `1.75 ns/op` (`570.5 M/s`), batchî `1.59 ns/op` (`630.5 M/s`)
- `p=12`: yekcarî `2.32 ns/op` (`431.2 M/s`), batchî `2.16 ns/op` (`463.4 M/s`)
- `p=14`: yekcarî `3.79 ns/op` (`263.6 M/s`), batchî `3.44 ns/op` (`290.7 M/s`)

Nirxandina rastbûnê (kardinalîteya `100000`, 256 ceribandinên serbixwe):

- `p=10` (bîra 1024 byteyan): deviyasyona navîn `-0.034%`, xeletiya standard a nisbî ya pîvandî `2.304%`, nirxa teorîk `2.444%`, nirxa teorîk a HyperLogLog bi heman bîrê `3.250%`
- `p=12` (bîra 4096 byteyan): deviyasyona navîn `-0.162%`, xeletiya standard a nisbî ya pîvandî `1.200%`, nirxa teorîk `1.222%`, nirxa teorîk a HyperLogLog bi heman bîrê `1.625%`

## Taybetmendî

- Menzîla parametreya rastbûnê bi `4..=20` sînordar e; dema ji vê menzîlê derkeve an rastbûn li hev neyê, bi awayekî eşkere xeletî vedigere
- Registerên yek-byteyî bi `(k << 2) | h` tên kodkirin; `0` şûna vala nîşan dide, 6 bitên jorîn rêza sereke û 2 bitên jêrîn bitên dîrokî yên alîkî tomar dikin
- Têxistin û yekparekirin heman rêzikên veguhastina registeran bi hev re bi kar tînin û taybetmendiyên guherbarî, komutativîte û idempotansê pêk tînin
- Navoka yekparekirinê bi fermanên vektorî yên bêşax tê pêkanîn û bi awayekî byte-bi-byte bi pêkanîna referansa skaler re hevwate ye
- Formateke serialîzasyonê ya hundirîn bi hejmarên efsûnî, guhertoyê, qadên veqetandî û kontrolkirina qanûnîbûna registeran heye; piştgirî dide texmînkirina rasterast bi dîtinên deynkirî yên bê-koopîkirin
- Pêkanîneke Rust a bi tevahî ewle, bêyî tu `unsafe`

## Nîşandana bikaranînê

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Komeke mifteyên ku xwedî hevgirtin e binivîsin du sketçên serbixwe.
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

  // Yekparekirina registeran bi vektorî bi kar bînin.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serialîze bikin û bi dîtinên deynkirî yên bê-koopîkirin kontrol û bixwînin.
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

## Şîroveya navgînê

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: sabîtên sînorên rastbûnê û dirêjahiya sernavê serialîzasyonê
- `UltraLogLog`: sketçek texmînkirina kardinalîteyê ya guhêrbar ku `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes` û `as_ref` pêşkêş dike
- `UltraLogLogRef`: dîtineke tenê-xwendinê ya bê-koopîkirin a li ser bingeha byteyên serialîzekirî, ku `from_bytes`, `precision`, `estimate`, `as_bytes` û `is_empty` pêşkêş dike
- `merge_bytes`: fonksiyoneke cihî ya yekparekirina byteyên registeran bi fermanên vektorî
- `merge_bytes_scalar`, `merge_reg_scalar`: fonksiyonên referansa skaler ên yekparekirinê, ji bo kontrolkirina hevwatebûnê û nirxandinên berawirdkirinê
- `Error`: enumerasyona xeletiyê ku dema kontrolkirina parametreyan, yekparekirin an deserialîzasyon têk diçe vedigere; `Display` û `core::error::Error` pêk tîne
