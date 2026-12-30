# crc32c_simd

Hardware-azeleratutako Castagnoli egiaztapen-liburutegia; fluxu bidezko zero-eskudiruko kalkulu inkrementala eta no-std inguruneetan segurtasunezko taula-bidezko atzera-biratzea eskaintzen ditu.

## Ezaugarri nagusiak

- Hardware-instrukzioen bide azkarra: aarch64-n, hiru bideetako CRC instrukzio paraleloak eta konpilazio-momentuko desplazamendu-taulen konbinazioa erabiltzen dira; x86_64-n, hiru bideetako SSE4.2 instrukzioak exekuzio-momentuko ezaugarri-detekzioarekin konbinatuta automatikoki banatzen dira.
- Konpilazio-momentuko atzera-biratze segurua: hardware-azeleraziorik gabeko edo std ezaugarria desgiratuta dagoen helburuetan, automatikoki itzultzen da konpilazioan sortutako zortzi tarteetako taula-bilaketa-errealizaziora.
- Zero-eskudiruko fluxu-interfazea: crc32c behin-kalkulua, crc32c_append inkrementalki jarraitzeko funtzioa eta Crc32cHasher berrerabilgarriko egoera-makina eskaintzen ditu.

## Erabilera-adibidea

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Test-bektore estandarraren behin-kalkulua
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Atalaka jarraitzeko emaitzak fluxu-hashatzailearenak bera dira
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
