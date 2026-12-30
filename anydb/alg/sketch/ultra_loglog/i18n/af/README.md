# ultra_loglog

UltraLogLog-grondtalberamingsbibliooteek wat `no_std` en `alloc` ondersteun, wat Otmar Ertl se 8-bit-registerkodering en geslote-vorm FGRA-skatter implementeer, soos voorgestel by VLDB 2024.

Gebruik [fearless_simd](https://crates.io/crates/fearless_simd) om register-samenvoeging deur vektoriëring te versnel, [libm](https://crates.io/crates/libm) vir wiskundige berekeninge sonder die standaardbibliotheek, en [ihash](https://crates.io/crates/ihash) vir die verstek-bajthasj.

## Prestasie-evaluering

Die volgende is die werklike resultate van benchmarks wat uitgevoer is met 'n Apple Silicon-release-opbou.

Samenvoegingsdeurset (vergeliking tussen die vektoriëerde en skalêre verwysingsimplementasies):

- `p=10` (1024-bajitregisters): vektoriëerd `91.5 ns` (`11.19 GB/s`), skalêr `941.9 ns`, versnelling `10.30x`
- `p=12` (4096-bajitregisters): vektoriëerd `370.9 ns` (`11.04 GB/s`), skalêr `4150.9 ns`, versnelling `11.19x`
- `p=14` (16384-bajitregisters): vektoriëerd `1488.4 ns` (`11.01 GB/s`), skalêr `26190.1 ns`, versnelling `17.60x`

Deurset vir enkele en vierpad-uitgevoue batch-invoegings (1 miljoen ewekansige 64-bit-hashe):

- `p=10`: enkel `1.75 ns/op` (`570.5 M/s`), batch `1.59 ns/op` (`630.5 M/s`)
- `p=12`: enkel `2.32 ns/op` (`431.2 M/s`), batch `2.16 ns/op` (`463.4 M/s`)
- `p=14`: enkel `3.79 ns/op` (`263.6 M/s`), batch `3.44 ns/op` (`290.7 M/s`)

Akkuraatheidsevaluering (grondsgetal `100000`, 256 onafhanklike proewe):

- `p=10` (1024 bajit geheue): gemiddelde afwyking `-0.034%`, gemete relatiewe standaardfout `2.304%`, teoretiese waarde `2.444%`, teoretiese waarde van HyperLogLog met dieselfde geheue `3.250%`
- `p=12` (4096 bajit geheue): gemiddelde afwyking `-0.162%`, gemete relatiewe standaardfout `1.200%`, teoretiese waarde `1.222%`, teoretiese waarde van HyperLogLog met dieselfde geheue `1.625%`

## Kenmerke

- Die akkuraatheidsparameter is beperk tot `4..=20`; buitestaande waardes of 'n akkuraatheidsmismatch lewer 'n eksplisiete fout
- Enkelbajitregisters word volgens `(k << 2) | h` gekodeer; `0` dui 'n leë gleuf aan, die boonste 6 bite aanteken die hoofrang en die onderste 2 bite die sekondêre geskiedenisbitte
- Invoeging en samenvoeging gebruik dieselfde stel registeroordragreëls en voldoen aan die kommutatiewe, assosiatiewe en idempotente wette
- Die samenvoegingskern word met vertakkingsvrye vektorinstruksies geïmplementeer en is bajit vir bajit ekwivalent aan die skalêre verwysingsimplementasie
- Ingeboude geserialiseerde formaat met magiese nommers, weergawes, voorbehoude velde en registergeldigheidskontrole; ondersteun direkte skattings deur nul-kopieënde leenbeskouings
- Suiwere veilige Rust-implementasie, sonder enige `unsafe`

## Gebruiksdemonstrasie

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Skryf 'n versameling sleutels met 'n deursnee na twee onafhanklike sketse.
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

  // Gebruik vektoriëerde registersamenvoeging.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serialiseer en verifieer en lees deur middel van 'n nul-kopieënde leenbeskouing.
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

## Invoerbeskrywing

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: konstantes vir akkuraatheidsperke en die lengte van die serialiseringskoptekening
- `UltraLogLog`: 'n veranderlike grondtalberamingskets wat `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes` en `as_ref` bied
- `UltraLogLogRef`: 'n nul-kopieënde, skryfbeskermde beskouing gebaseer op geserialiseerde bajite, wat `from_bytes`, `precision`, `estimate`, `as_bytes` en `is_empty` bied
- `merge_bytes`: 'n in-plaaslike funksie vir registerbajit-samenvoeging met behulp van vektorinstruksies
- `merge_bytes_scalar`, `merge_reg_scalar`: skalêre verwysingsfunksies vir samenvoeging, gebruik vir ekwivalensieverifikasie en vergelykende evaluering
- `Error`: 'n foutenum wat teruggegee word wanneer parameterkontrole, samenvoeging of deserialisering misluk; implementeer `Display` en `core::error::Error`
