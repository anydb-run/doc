# crc32c_simd

Aparatinės įrangos spartinama Castagnoli kontrolės sumos biblioteka, palaikanti srautinį didėjančių skaičiavimų atlikimą be atskirimo ir saugą lentelėmis grindžiamą atsarginę tvarką be standartinės bibliotekos aplinkoje.

## Pagrindinės savybės

- Aparatinių instrukcijų greitas kelias: aarch64 platformoje naudojamos trijų kelių lygiagrečios CRC instrukcijos kartu su kompiliacijos metu atliekamu poslinkių lentelės sulenkimu, o x86_64 platformoje – trijų kelių SSE4.2 instrukcijos kartu su vykdomojo metu atliekamu funkcionalumo aptikimu ir automatiniu paskirstymu.
- Saugus atsarginis variantas kompiliacijos metu: taikiniuose, kuriuose nepalaikomas aparatinių įrangos spartinimas arba išjungta std savybė, automatiškai pereinama prie kompiliacijos metu sugeneruoto aštuonių skiltimių lentelės paieškos įgyvendinimo.
- Srautinė sąsaja be atskirimo: teikia vienkartinio apskaičiavimo kontrolės sumą crc32c, didėjančio tęsinio funkciją crc32c_append ir daugkartinio naudojimo būsenos mašiną Crc32cHasher.

## Naudojimo pavyzdys

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Vienkartinis standartinio testinio vektoriaus apskaičiavimas
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Dalinto tęsinio ir srautinio maišos skaičiuoklio rezultatai sutampa
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
