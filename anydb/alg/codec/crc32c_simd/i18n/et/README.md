# crc32c_simd

Riistvarakiirendatud Castagnoli kontrollsumma teek, mis toetab voogpõhist null-eraldusega inkrementaalset arvutust ja ohutut tabelipõhist tagasivõtet no-std keskkonnas.

## Põhilised omadused

- Riistvaraliste juhiste kiirtee: aarch64 puhul kasutatakse kolme paralleelset CRC-juhist koos kompilaatoriaegse nihetabelite voltimisega, x86_64 puhul aga kolme paralleelset SSE4.2-juhist koos käitusajalise omaduste tuvastusega automaatseks jaotuseks.
- Koodiajamise ohutu varurežiim: sihtidel, mis ei toeta riistvaralist kiirendust või millel on std-omadused keelatud, toimub automaatselt tagasivajumine koodiajamisel genereeritud kaheksa-tee lõikude tabelipõhisele implementatsioonile.
- Null-allokatsiooniga vooluliides: pakub ühekordset crc32c kontrolli, inkrementaalset jätkuarvutust crc32c_append ja uuesti kasutatavat olekumasina Crc32cHasher.

## Kasutuse näide

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Ühekorraga standardsete testvektorite arvutamine
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Segmenteeritud jätkuarvutuse ja vooluhasheeri tulemused ühtivad
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
