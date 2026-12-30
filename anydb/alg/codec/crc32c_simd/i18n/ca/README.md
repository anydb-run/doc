# crc32c_simd

Biblioteca de sumes de verificació Castagnoli amb acceleració per hardware, que admet el càlcul incremental per flux sense assignacions i una retroacció segura basada en taules en entorns sense biblioteca estàndard.

## Característiques principals

- Camí ràpid d'instruccions de hardware: a aarch64 s'usen instruccions CRC en tres camins en paral·lel amb plegat de taules de desplaçament en temps de compilació; a x86_64 s'usen instruccions SSE4.2 en tres camins amb detecció de característiques en temps d'execució i despatx automàtic.
- Retroacció segura en temps de compilació: en objectius que no admeten acceleració per hardware o que tenen la característica std desactivada, es retorna automàticament a una implementació de consulta de taules per retalls de vuit generada en temps de compilació.
- Interfície per flux sense assignacions: proporciona la verificació en un sol pas crc32c, la continuació incremental crc32c_append i el mecanisme d'estat reutilitzable Crc32cHasher.

## Demostració d'ús

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Càlcul únic dels vectors de prova estàndard
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // El resultat de la continuació per segments coincideix amb el de l'hasher per flux
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
