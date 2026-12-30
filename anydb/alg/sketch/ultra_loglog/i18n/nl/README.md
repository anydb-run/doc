# ultra_loglog

UltraLogLog-cardinaliteitschattingbibliotheek die `no_std` en `alloc` ondersteunt, met implementatie van de 8-bit registercodering en de gesloten-vorm FGRA-schatser zoals voorgesteld door Otmar Ertl op VLDB 2024.

Gebruikt [fearless_simd](https://crates.io/crates/fearless_simd) voor vectorisatieversnelling van registercombinatie, [libm](https://crates.io/crates/libm) voor wiskundige berekeningen zonder standaardbibliotheek en [ihash](https://crates.io/crates/ihash) voor de standaard byte-hash.

## Prestatietesten

De gemeten benchmarkresultaten, uitgevoerd in een release-build op Apple Silicon, zijn als volgt.

Combinatiedoorvoer (vectorisatie versus scalair referentie):

- `p=10` (1024-byte registers): vectorisatie `91.5 ns` (`11.19 GB/s`), scalair `941.9 ns`, versnelling `10.30x`
- `p=12` (4096-byte registers): vectorisatie `370.9 ns` (`11.04 GB/s`), scalair `4150.9 ns`, versnelling `11.19x`
- `p=14` (16384-byte registers): vectorisatie `1488.4 ns` (`11.01 GB/s`), scalair `26190.1 ns`, versnelling `17.60x`

Doorvoer voor enkelvoudige en vierweg-unrolling batch-invoer (1 miljoen willekeurige 64-bit hashes):

- `p=10`: enkelvoudig `1.75 ns/op` (`570.5 M/s`), batch `1.59 ns/op` (`630.5 M/s`)
- `p=12`: enkelvoudig `2.32 ns/op` (`431.2 M/s`), batch `2.16 ns/op` (`463.4 M/s`)
- `p=14`: enkelvoudig `3.79 ns/op` (`263.6 M/s`), batch `3.44 ns/op` (`290.7 M/s`)

Nauwkeurigheidstest (cardinaliteit `100000`, 256 onafhankelijke experimenten):

- `p=10` (geheugen 1024 bytes): gemiddelde afwijking `-0.034%`, gemeten relatieve standaardafwijking `2.304%`, theorie `2.444%`, theorie voor HyperLogLog met hetzelfde geheugengebruik `3.250%`
- `p=12` (geheugen 4096 bytes): gemiddelde afwijking `-0.162%`, gemeten relatieve standaardafwijking `1.200%`, theorie `1.222%`, theorie voor HyperLogLog met hetzelfde geheugengebruik `1.625%`

## Functies

- Het bereik van de nauwkeurigheidsparameter is beperkt tot `4..=20`; bij een waarde buiten dit bereik of een ongelijke nauwkeurigheid wordt een fout expliciet teruggegeven
- Een byte register wordt gecodeerd als `(k << 2) | h`, waarbij `0` een lege slot aanduidt, de hoge 6 bits de hoofdrang registreren en de lage 2 bits de secundaire geschiedenisbits
- Invoeren en combineren delen dezelfde registerovergangsrules en voldoen aan de commutatieve, associatieve en idempotente wetten
- De combinatiekern is geïmplementeerd met branchvrije vectorinstructies en is byte-van-byte equivalent aan de scalair referentie
- Ingebouwde serialisatievormaat met magisch getal, versie, gereserveerde velden en registervalidatie, met ondersteuning voor directe schatting via een zero-copy leenweergave
- Puur veilige Rust-implementatie, zonder `unsafe`

## Gebruiksdemo

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Schrijf een sleutelset met onderling overlap naar twee onafhankelijke sketches.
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

  // Gebruik vectorisatie registercombinatie.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serialiseer en valideer en lees via een zero-copy leenweergave.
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

## Interfacedocumentatie

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: constanten voor de nauwkeurigheidsgrenzen en de lengte van de serialisatiekop
- `UltraLogLog`: mutabele cardinaliteitschattingssketch, met `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: zero-copy alleen-lezen weergave op basis van geserialiseerde bytes, met `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: in-place register-bytecombinatiefunctie op basis van vectorinstructies
- `merge_bytes_scalar`, `merge_reg_scalar`: scalair referentiecombinatiefuncties voor equivalentiecontrole en vergelijkingstests
- `Error`: foutenum dat wordt teruggegeven bij mislukte parametercontrole, combinatie of deserialisatie, implementeert `Display` en `core::error::Error`
