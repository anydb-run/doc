# crc32c_simd

Vélbúnaðarhraðað Castagnoli-staðfestingarritgerð, sem styður streymislegan vaxandi reikning án minnisúthlutunar og öryggisvænt töflustýrt afturfall í umhverfi án staðlaðrar ritgerðar.

## Helstu eiginleikar

- Fljót leið með vélbúnaðarleiðbeiningum: Á aarch64 eru notaðar þrjár samhliða CRC-leiðbeiningar ásamt samanfestingu færslutöflu á þýðingartíma; á x86_64 eru notaðar þrjár SSE4.2-leiðbeiningar og sjálfvirk úthlutun byggð á eiginleikagreiningu á keyrslutíma.
- Öruggt afturfall á þýðingartíma: Á markkerfum sem eiga ekki vélbúnaðarhraðun eða þar sem std-eiginleikar eru óvirkir, er sjálfkrafa farið yfir í áttaleiða slísatöfluleit útfærslu sem er búin til á þýðingartíma.
- Streymisviðmót án minnisúthlutunar: Boðar crc32c fyrir eina staðfestingu, crc32c_append fyrir vaxandi viðbótareikning og endurnýtanlega ástandsvél Crc32cHasher.

## Notkunardæmi

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Staðlaðir prófunvektar fyrir einn útreikning
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Niðurstöður stökumáttaðs viðbótareiknings og streymishasharans samsvara
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
