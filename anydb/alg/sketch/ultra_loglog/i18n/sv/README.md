# ultra_loglog

UltraLogLog-basuppskattningsbibliotek som stöder `no_std` och `alloc`, implementerar den 8-bitars registerkodning och den slutna FGRA-estimatorn som Otmar Ertl föreslog i VLDB 2024.

Använder [fearless_simd](https://crates.io/crates/fearless_simd) för vektoriserad acceleration av registerfusion, [libm](https://crates.io/crates/libm) för matematiska beräkningar utan standardbibliotek och [ihash](https://crates.io/crates/ihash) för standardbyteshash.

## Prestanda

Nedan följer de faktiska resultaten från prestandatester körda i en release-build för Apple Silicon.

Genomströmning för fusion (jämförelse mellan vektoriserad och skalär referensimplementation):

- `p=10` (1024 bytes register): vektoriserad `91.5 ns` (`11.19 GB/s`), skalär `941.9 ns`, acceleration `10.30x`
- `p=12` (4096 bytes register): vektoriserad `370.9 ns` (`11.04 GB/s`), skalär `4150.9 ns`, acceleration `11.19x`
- `p=14` (16384 bytes register): vektoriserad `1488.4 ns` (`11.01 GB/s`), skalär `26190.1 ns`, acceleration `17.60x`

Genomströmning för enskilda insättningar respektive batchinsättningar med fyra vägar (1 miljon slumpmässiga 64-bitars hashvärden):

- `p=10`: enskild `1.75 ns/op` (`570.5 M/s`), batch `1.59 ns/op` (`630.5 M/s`)
- `p=12`: enskild `2.32 ns/op` (`431.2 M/s`), batch `2.16 ns/op` (`463.4 M/s`)
- `p=14`: enskild `3.79 ns/op` (`263.6 M/s`), batch `3.44 ns/op` (`290.7 M/s`)

Noggrannhetstest (bas `100000`, 256 oberoende försök):

- `p=10` (1024 bytes minne): genomsnittlig avvikelse `-0.034%`, uppmätt relativt standardfel `2.304%`, teoretiskt värde `2.444%`, HyperLogLog-teoretiskt värde vid samma minnesmängd `3.250%`
- `p=12` (4096 bytes minne): genomsnittlig avvikelse `-0.162%`, uppmätt relativt standardfel `1.200%`, teoretiskt värde `1.222%`, HyperLogLog-teoretiskt värde vid samma minnesmängd `1.625%`

## Funktioner

- Noggrannhetsparametern är begränsad till `4..=20`; vid värden utanför intervallet eller vid matchningsfel returneras ett explicit fel
- Enbytesregister kodas enligt `(k << 2) | h`, där `0` representerar en tom slot, de övre 6 bitarna registrerar huvudrang och de nedre 2 bitarna registrerar sekundära historikbitar
- Insättning och fusion delar samma regelverk för registerövergångar och uppfyller kommutativitet, associativitet samt idempotens
- Fusionskärnan implementeras med förgreningsfria vektorinstruktioner och är bytevis ekvivalent med den skalära referensimplementationen
- Inbyggt serialiseringsformat med magiskt nummer, version, reserverade fält samt validering av registergiltighet, stödjer nollkopierade lånevyer för direkt uppskattning
- Ren säker Rust-implementation, noll `unsafe`

## Användningsexempel

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Skriv en mängd nycklar med överlappning till två oberoende skisser.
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

  // Använd vektoriserad registerfusion.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serialisera och validera samt läs via en nollkopierad lånevyn.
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

## Gränssnitt

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: konstanter för noggrannhetsgränser och längden på serialiseringshuvudet
- `UltraLogLog`: en skiss för variabel basuppskattning som tillhandahåller `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: en nollkopierad skrivskyddad vy baserad på serialiserade bytes som tillhandahåller `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: en in-place-fusionsfunktion för registerbytes baserad på vektorinstruktioner
- `merge_bytes_scalar`, `merge_reg_scalar`: skalära referensfunktioner för fusion, används för ekvivalensvalidering och jämförande testning
- `Error`: en feluppräkning som returneras vid fel i parametervalidering, fusion eller deserialisering, implementerar `Display` och `core::error::Error`
