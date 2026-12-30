# crc32c_simd

Leabharlann dhearbhaidh Castagnoli le luathachadh càraid, a' toirt taic do àireamhachadh meudachaidh sruthach gun stòradh agus tuairgeart saibhir dhraibhte le tabla ann an àrainneachd gun leabharlann stannardach.

## Feartan bhunaiteach

- Slighe luath òrdughan càraid: air aarch64, a' cleachdadh trì-ruth òrdughan CRC co-fhàrach le fùdarachadh taballan gluais aig ùine coimpiledh; air x86_64, a' cleachdadh trì-ruth òrdughan SSE4.2 còmhla ri sgrùdadh feartan aig ùine ruith le sgaoileadh fèin-ghluasadach.
- Tuairgeart saibhir aig ùine coimpiledh: air targaidhean nach eil a' cur taic ri luathachadh càraid no far a bheil am feart std air a dhìonadh, a' tuairgeart gu fèin-ghluasadach gu eadar-ghnàthachadh taballa-lorg ochd sleachd a chaidh a ghineadh aig ùine coimpiledh.
- Eadar-aghaidh sruthach gun stòradh: a' toirt dearbhadh aon-ùine crc32c, leanadh meudachaidh crc32c_append agus eileag staid Crc32cHasher a ghabhas a chleachdadh a-rithist.

## Sealladh cleachdadh

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // A' àireamhachadh aon-ùine de bheactairean deuchainn stannardaichte
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Tha toradh leanadh sreanta co-ionann ri toradh an srùdaiche sruthaidh
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
