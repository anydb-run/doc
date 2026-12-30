# ultra_loglog

UltraLogLog-kardinalitetsstimeringsbibliotek som støttar `no_std` og `alloc`, og implementerer den 8-bits registerkodinga og den lukka FGRA-estimatoren som Otmar Ertl presenterte på VLDB 2024.

Brukar [fearless_simd](https://crates.io/crates/fearless_simd) til vektorisert akselerasjon av registerkombinering, [libm](https://crates.io/crates/libm) for matematikk utan standardbiblioteket og [ihash](https://crates.io/crates/ihash) for standard bytehashing.

## Prestasjonsutveljing

Måleresultata frå benchmarkar køyrde med ein Apple Silicon-releasebygg er som følgjer.

Gjennomstrøyming for kombinering (samanlikning mellom vektorisert og skalar referanseimplementasjon):

- `p=10` (1024 byte register): vektorisert `91.5 ns` (`11.19 GB/s`), skalar `941.9 ns`, akselerasjon `10.30x`
- `p=12` (4096 byte register): vektorisert `370.9 ns` (`11.04 GB/s`), skalar `4150.9 ns`, akselerasjon `11.19x`
- `p=14` (16384 byte register): vektorisert `1488.4 ns` (`11.01 GB/s`), skalar `26190.1 ns`, akselerasjon `17.60x`

Gjennomstrøyming for enkelt- og firevegs-utpakka batch-innføying (1 million tilfeldige 64-bits hasjar):

- `p=10`: enkelt `1.75 ns/op` (`570.5 M/s`), batch `1.59 ns/op` (`630.5 M/s`)
- `p=12`: enkelt `2.32 ns/op` (`431.2 M/s`), batch `2.16 ns/op` (`463.4 M/s`)
- `p=14`: enkelt `3.79 ns/op` (`263.6 M/s`), batch `3.44 ns/op` (`290.7 M/s`)

Nøyaktigheitsutveljing (kardinalitet `100000`, 256 uavhengige forsøk):

- `p=10` (1024 byte minne): gjennomsnittleg avvik `-0.034%`, målt relativ standardfeil `2.304%`, teoretisk verdi `2.444%`, teoretisk verdi for HyperLogLog med like mykje minne `3.250%`
- `p=12` (4096 byte minne): gjennomsnittleg avvik `-0.162%`, målt relativ standardfeil `1.200%`, teoretisk verdi `1.222%`, teoretisk verdi for HyperLogLog med like mykje minne `1.625%`

## Funksjonalitet

- Nøyaktigheitsparameteren er avgrensa til `4..=20`; utanfor dette intervallet eller ved nøyaktigheitsmismatch blir ein feil returnert eksplisitt.
- Eitt-bytes register er kodet som `(k << 2) | h`, der `0` tyder ein tom plassering, dei seks øvste bitane registrerer hovudrang og dei to nedste bitane registrerer sekundærhistorikk.
- Innføying og kombinering deler dei same reglane for registeroverføring og oppfyller kommutativitet, assosiativitet og idempotens.
- Kombineringskjernen er implementert med forgreiningsfrie vektorinstruksjonar og er bytevis ekvivalent med den skalar referanseimplementasjonen.
- Innebygd serialiseringsformat med magisk tal, versjon, reserverte felt og validering av registergyldigheit; støttar direkte estimering via nullkopierte lånte visningar.
- Rein, trygg Rust-implementasjon utan noko `unsafe`.

## Brukardøme

```rust
use ultra_loglog::{UltraLogLog, UltraLogLogRef};

fn main() {
  let mut left = UltraLogLog::new(12).expect("valid precision");
  let mut right = UltraLogLog::new(12).expect("valid precision");

  // Skriv mengder med overlappande nøklar til to uavhengige skisser.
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

  // Serialiser og valider og les via ein nullkopiert lånt visning.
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

## Grensesnittspesifikasjon

- `MIN_PRECISION`, `MAX_PRECISION`, `HEADER_LEN`: konstantar for nøyaktigheitsgrenser og lengda på serialiseringshovudet.
- `UltraLogLog`: ein skisse for kardinalitetsstimering som tilbyr `new`, `add_hash`, `add_key`, `add_hash_batch`, `merge`, `estimate`, `precision`, `len`, `is_empty`, `clear`, `as_bytes`, `to_bytes`, `from_bytes` og `as_ref`.
- `UltraLogLogRef`: ein nullkopiert berre-les-visning basert på serialiserte byte som tilbyr `from_bytes`, `precision`, `estimate`, `as_bytes` og `is_empty`.
- `merge_bytes`: ein in-place-funksjon for bytekombinering av register basert på vektorinstruksjonar.
- `merge_bytes_scalar`, `merge_reg_scalar`: skalar referanseimplementasjon for kombinering, brukt til ekvivalensvalidering og samanliknande utveljing.
- `Error`: ein feilenummerisering som blir returnert ved feil i parametervalidering, kombinering eller deserialisering; implementerer `Display` og `core::error::Error`.
