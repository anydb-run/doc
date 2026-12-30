# crc32c_simd

Een hardwareversnelde Castagnoli-checksumbibliotheek met ondersteuning voor stream-gebaseerde, toewijvrije incrementele berekeningen en een veilige tabelgestuurde fallback in omgevingen zonder standaardbibliotheek.

## Kernkenmerken

- Snelle hardware-instructiepaden: op aarch64 worden drie parallelle CRC-instructies gecombineerd met compile-time samenvouwen van verschuivingstabellen; op x86_64 worden drie SSE4.2-instructies gebruikt met runtime-functiedetectie voor automatische dispatch.
- Veilige compile-time fallback: op doelen zonder hardwareversnelling of met de std-functie uitgeschakeld, wordt automatisch teruggeschakeld naar een compile-time gegenereerde acht-kanale slice-lookup-tabelimplementatie.
- Toewijvrije stream-interface: biedt een enkele checksum-berekening via crc32c, incrementele voortzetting via crc32c_append en een herbruikbare statemachine Crc32cHasher.

## Gebruiksvoorbeeld

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Enkelvoudige berekening van een standaardtestvector
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Resultaten van gefragmenteerde voortzetting komen overeen met die van de stream-hasher
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
