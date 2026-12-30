# ultra_loglog

UltraLogLog-baztaksada biblioteko subtenanta `no_std` kaj `alloc`, efektiviganta la 8-bitan registaran kodadon kaj fermit-forman FGRA-taksilon proponitajn de Otmar Ertl en VLDB 2024.

Uzante [fearless_simd](https://crates.io/crates/fearless_simd) por vektoriga akcelo de registara kunfandiĝo, [libm](https://crates.io/crates/libm) por matematikaj kalkuloj sen norma biblioteko, kaj [ihash](https://crates.io/crates/ihash) por defaŭlta bajta haŝado.

## Rendimentaj testoj

Jen la mezuritaj rezultoj de la bazliniaj testoj rultaj en la publikigita konstruo por Apple Silicon.

Kunfandiĝa trapoŝto (kompare al la skalarreferenca efektivigo):

- `p=10` (1024-bajta registro): vektorige `91.5 ns` (`11.19 GB/s`), skalarce `941.9 ns`, akcelo `10.30x`
- `p=12` (4096-bajta registro): vektorige `370.9 ns` (`11.04 GB/s`), skalarce `4150.9 ns`, akcelo `11.19x`
- `p=14` (16384-bajta registro): vektorige `1488.4 ns` (`11.01 GB/s`), skalarce `26190.1 ns`, akcelo `17.60x`

Trapoŝto de unuopa kaj kvarvoje malvolva amasa enmeto (1 miliono da hazardaj 64-bitaj haŝoj):

- `p=10`: unuopa `1.75 ns/op` (`570.5 M/s`), amasa `1.59 ns/op` (`630.5 M/s`)
- `p=12`: unuopa `2.32 ns/op` (`431.2 M/s`), amasa `2.16 ns/op` (`463.4 M/s`)
- `p=14`: unuopa `3.79 ns/op` (`263.6 M/s`), amasa `3.44 ns/op` (`290.7 M/s`)

Precizecaj testoj (bazo `100000`, 256 sendependaj provoj):

- `p=10` (memoro 1024 bajtoj): averaĝa devio `-0.034%`, mezurita relativa norma eraro `2.304%`, teoria valoro `2.444%`, teoria valoro de HyperLogLog kun sama memoro `3.250%`
- `p=12` (memoro 4096 bajtoj): averaĝa devio `-0.162%`, mezurita relativa norma eraro `1.200%`, teoria valoro `1.222%`, teoria valoro de HyperLogLog kun sama memoro `1.625%`

## Trajtoj

- La precizeca parametro estas limigita al `4..=20`; kiam ĝi estas ekster la intervalo aŭ la precizeco ne kongruas, eksplicite estas redonata eraro
- Unubajtaj registroj estas koditaj per `(k << 2) | h`; `0` indikas malplenan sloton, la supraj 6 bitoj registras la ĉefan rangon, kaj la malsupraj 2 bitoj registras la sekundaran historian biton
- Enmeto kaj kunfandiĝo uzas la saman aron da reguloj por registara transdono, kiuj plenumas la komutecan, asociacian kaj idempotentan leĝojn
- La kunfandiĝa kerno estas efektivigita per senbranĉaj vektoraj instrukcioj kaj estas bajto-post-bajto ekvivalenta al la skalarreferenca efektivigo
- Ĝi havas enkonstruitan serigilan formaton kun magia nombro, versio, rezervitaj kampoj kaj kontrolo de registroj; ĝi subtenas taksadon rekte per senkopia pruntvido
- Pura sekura Rust-efektivigo, sen `unsafe`

## Ekzemplo de uzo

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Skribu en du sendependajn skizojn arojn de ŝlosiloj kun intersekcio.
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

  // Uzadu vektorigan kunfandiĝon de registroj.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serigilu kaj kontrolu kaj legu per senkopia pruntvido.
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

## Interfaca priskribo

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: konstantoj por la precizecaj limoj kaj la longo de la serigila kapo
- `UltraLogLog`: ŝanĝebla baztaksada skizo, kiu provizas `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: senkopia nur-lega vido bazita sur serigilitaj bajtoj, kiu provizas `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: funkcio por surloka kunfandiĝo de registaraj bajtoj per vektoraj instrukcioj
- `merge_bytes_scalar`, `merge_reg_scalar`: skalarreferencaj kunfandiĝaj funkcioj por ekvivalenta kontrolo kaj kompara taksado
- `Error`: erara enumo redonata ĉe malsukceso de parametrokontrolo, kunfandiĝo aŭ malserigilo; ĝi efektivigas `Display` kaj `core::error::Error`
