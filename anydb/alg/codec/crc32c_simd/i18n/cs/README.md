# crc32c_simd

Hardwarově akcelerovaná knihovna Castagnoliho kontrolního součtu, podporující proudový přírůstkový výpočet bez alokace i bezpečný tabulkový fallback v prostředí bez standardní knihovny.

## Klíčové vlastnosti

- Rychlá cesta s hardwarovými instrukcemi: Na aarch64 se využívají třícestné paralelní instrukce CRC se skládáním posuvných tabulek v čase kompilace, na x86_64 se využívají třícestné instrukce SSE4.2 ve spojení s detekcí funkcí v provozním čase pro automatické směrování.
- Bezpečný fallback v čase kompilace: Na cílech bez podpory hardwarové akcelerace nebo s vypnutou vlastností std se automaticky přepíná na implementaci s osemcestým slice-by-8 prohledáváním tabulky vygenerované v čase kompilace.
- Proudové rozhraní bez alokace: poskytuje jednorázový výpočet crc32c, přírůstkové pokračování crc32c_append a opakovatelný stavový automat Crc32cHasher.

## Příklad použití

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Jednorázový výpočet standardního testového vektoru
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Výsledky segmentovaného přírůstkového výpočtu i proudového hashovacího přístroje odpovídají
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
