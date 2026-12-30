# crc32c_simd

Libreria di checksum Castagnoli con accelerazione hardware, che supporta il calcolo incrementale in streaming senza allocazioni e un fallback sicuro basato su tabelle in ambienti senza libreria standard.

## Caratteristiche principali

- Percorso rapido tramite istruzioni hardware: su aarch64 utilizza tre istruzioni CRC in parallelo e la fusione delle tabelle di spostamento a tempo di compilazione; su x86_64 impiega tre istruzioni SSE4.2, integrate con il rilevamento delle funzionalità a runtime per la distribuzione automatica.
- Fallback sicuro a tempo di compilazione: sui target senza accelerazione hardware o con la feature std disabilitata, passa automaticamente a un'implementazione a tabelle a otto vie generata a tempo di compilazione.
- Interfaccia in streaming senza allocazioni: offre la checksum singola crc32c, il calcolo incrementale crc32c_append e il hasher di stato riutilizzabile Crc32cHasher.

## Esempio d'uso

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Calcolo singolo sul vettore di test standard
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Il risultato del calcolo incrementale a blocchi coincide con quello dell'hasher in streaming
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
