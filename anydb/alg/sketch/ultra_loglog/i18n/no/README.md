# ultra_loglog

UltraLogLog-basistallsestimeringsbibliotek som støtter `no_std` og `alloc`, og implementerer 8-biters registerkoding og den lukkede FGRA-estimatoren som Otmar Ertl presenterte på VLDB 2024.

Bruker [fearless_simd](https://crates.io/crates/fearless_simd) for vektorisert akselerasjon av registerkombinering, [libm](https://crates.io/crates/libm) for matematikk uten standardbibliotek og [ihash](https://crates.io/crates/ihash) for standard bytehashing.

## Ytelsesvurdering

Følgende er de faktiske resultatene fra benchmarkkjøring i et Apple Silicon release-bygg.

Kombineringsgjennomstrømning (vektorisert vs. skalar referanseimplementasjon):

- `p=10` (1024 bytes register): vektorisert `91.5 ns` (`11.19 GB/s`), skalar `941.9 ns`, akselerasjon `10.30x`
- `p=12` (4096 bytes register): vektorisert `370.9 ns` (`11.04 GB/s`), skalar `4150.9 ns`, akselerasjon `11.19x`
- `p=14` (16384 bytes register): vektorisert `1488.4 ns` (`11.01 GB/s`), skalar `26190.1 ns`, akselerasjon `17.60x`

Gjennomstrømning for enkelt- og firevegsutpakkede batch-innføyninger (1 million tilfeldige 64-biters hasjer):

- `p=10`: enkelt `1.75 ns/op` (`570.5 M/s`), batch `1.59 ns/op` (`630.5 M/s`)
- `p=12`: enkelt `2.32 ns/op` (`431.2 M/s`), batch `2.16 ns/op` (`463.4 M/s`)
- `p=14`: enkelt `3.79 ns/op` (`263.6 M/s`), batch `3.44 ns/op` (`290.7 M/s`)

Nøyaktighetsvurdering (basistall `100000`, 256 uavhengige forsøk):

- `p=10` (1024 bytes minne): gjennomsnittlig avvik `-0.034%`, målt relativ standardfeil `2.304%`, teoretisk verdi `2.444%`, teoretisk verdi for HyperLogLog med samme minne `3.250%`
- `p=12` (4096 bytes minne): gjennomsnittlig avvik `-0.162%`, målt relativ standardfeil `1.200%`, teoretisk verdi `1.222%`, teoretisk verdi for HyperLogLog med samme minne `1.625%`

## Egenskaper

- Nøyaktighetsparameteren er begrenset til `4..=20`; verdier utenfor dette intervallet eller nøyaktighetsmismatch returnerer en eksplisitt feil
- Enkelbyte-registre kodes som `(k << 2) | h`, der `0` betyr en tom plassering, de seks øverste bitene registrerer hovedrang og de to nederste bitene registrerer sekundær historikk
- Innføyning og kombinering deler de samme registeroverføringsreglene og oppfyller kommutativitet, assosiativitet og idempotens
- Kombineringskjernen er implementert med forgreningsfrie vektorinstruksjoner og er bytevis ekvivalent med den skalar referanseimplementasjon
- Innebygd serialiseringsformat med magisk tall, versjon, reservert felt og validering av gyldige registre; støtter nullkopierte lånte visninger for direkte estimering
- Rent sikker Rust-implementasjon, null `unsafe`

## Brukseksempel

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Skriv inn en mengde nøkler med overlapping i to uavhengige skisser.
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

  // Bruk vektorisert registerkombinering.
  left.merge(&right).expect("matching precision");
  let est_merged = left.estimate();

  // Serialiser, og valider og les via en nullkopiert lånt visning.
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

## Grensesnittbeskrivelse

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: konstanter for nøyaktighetsgrenser og lengden på serialiseringshodet
- `UltraLogLog`: en skisse for variabel basistallsestimering som tilbyr `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes` og `as_ref`
- `UltraLogLogRef`: en nullkopiert bare-les-visning basert på serialiserte bytes som tilbyr `from_bytes`, `precision`, `estimate`, `as_bytes` og `is_empty`
- `merge_bytes`: en in-place-funksjon for å kombinere registerbytes med vektorinstruksjoner
- `merge_bytes_scalar`, `merge_reg_scalar`: skalar referanseimplementasjon for kombinering, brukt til ekvivalensvalidering og sammenlignende ytelsesvurdering
- `Error`: en feilenummerering som returneres ved feil i parametervalidering, kombinering eller deserialisering; implementerer `Display` og `core::error::Error`
