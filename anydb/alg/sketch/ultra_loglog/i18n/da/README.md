# ultra_loglog

UltraLogLog-basistællingsbibliotek, der understøtter `no_std` og `alloc`, og implementerer Otmar Ertls 8-bit registerkodning og estimator med lukket form for FGRA fra VLDB 2024.

Bruger [fearless_simd](https://crates.io/crates/fearless_simd) til vektoriseret acceleration af registerfusion, [libm](https://crates.io/crates/libm) til matematik uden standardbibliotek og [ihash](https://crates.io/crates/ihash) som standard byte-hash.

## Ydeevneevaluering

Følgende er de målte resultater fra benchmarkkørsler i release-bygget på Apple Silicon.

Gennemstrømning ved fusion (vektoriseret vs. skalarisk referenceimplementering):

- `p=10` (1024 bytes registre): vektoriseret `91.5 ns` (`11.19 GB/s`), skalarisk `941.9 ns`, acceleration `10.30x`
- `p=12` (4096 bytes registre): vektoriseret `370.9 ns` (`11.04 GB/s`), skalarisk `4150.9 ns`, acceleration `11.19x`
- `p=14` (16384 bytes registre): vektoriseret `1488.4 ns` (`11.01 GB/s`), skalarisk `26190.1 ns`, acceleration `17.60x`

Gennemstrømning ved enkelt- og firevejs udfoldet batchindsættelse (1 million tilfældige 64-bit hashes):

- `p=10`: enkelt `1.75 ns/op` (`570.5 M/s`), batch `1.59 ns/op` (`630.5 M/s`)
- `p=12`: enkelt `2.32 ns/op` (`431.2 M/s`), batch `2.16 ns/op` (`463.4 M/s`)
- `p=14`: enkelt `3.79 ns/op` (`263.6 M/s`), batch `3.44 ns/op` (`290.7 M/s`)

Præcisionsevaluering (basis `100000`, 256 uafhængige forsøg):

- `p=10` (hukommelse 1024 byte): gennemsnitlig afvigelse `-0.034%`, målt relativ standardfejl `2.304%`, teoretisk værdi `2.444%`, HyperLogLog teoretisk værdi ved samme hukommelse `3.250%`
- `p=12` (hukommelse 4096 byte): gennemsnitlig afvigelse `-0.162%`, målt relativ standardfejl `1.200%`, teoretisk værdi `1.222%`, HyperLogLog teoretisk værdi ved samme hukommelse `1.625%`

## Egenskaber

- Præcisionsparameterets interval er begrænset til `4..=20`, ud over interval eller ved præcisionsmismatch returneres eksplicit fejl
- Enkeltbytes registre kodder som `(k << 2) | h`, hvor `0` angiver tomt slot, de øverste 6 bits registrerer primær rang, de nederste 2 bits registrerer sekundære historiske bits
- Indsættelse og fletning deler samme sæt registerovergangsuregler og opfylder kommutativitet, associativitet og idempotens
- Fletningskerne implementeret med grenløse vektorinstruktioner, byte-for-byte ækvivalent med skalar referenceimplementering
- Indbygget serialiseringsformat med magisk værdi, version, reserverede felter og registervalidering, understøtter direkte estimering via nul-kopierings lånevisu
- Udeligt sikker Rust-implementation, nul `unsafe`

## Demonstration af brug

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Skriv en nøglesamling med overlap til to uafhængige skitser.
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

  // Sammenføj ved brug af vektoriserede registre.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serialiser, valider og læs via nullkopieringslånevisninger.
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

## Grænsefladebeskrivelse

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: Præcisionsgrænser og headerlængdekonstanter for serialisering
- `UltraLogLog`: Mutabel kardinalitetsestimationsskitse, der tilbyder `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes`, `as_ref`
- `UltraLogLogRef`: Read-only-visning med nullkopiering baseret på serialiserede bytes, der tilbyder `from_bytes`, `precision`, `estimate`, `as_bytes`, `is_empty`
- `merge_bytes`: In-place register-bytesammenføjningsfunktion baseret på vektorinstruktioner
- `merge_bytes_scalar`, `merge_reg_scalar`: Skalarreferencesammenføjningsfunktioner til ækvivalensvalidering og sammenligningsbenchmarking
- `Error`: Fejl-enum, der returneres ved fejl i paramervalidering, sammenføjning eller deserialisering; implementerer `Display` og `core::error::Error`
