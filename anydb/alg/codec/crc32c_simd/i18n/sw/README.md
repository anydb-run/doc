# crc32c_simd

Maktaba ya uthibitishaji ya Castagnoli yenye kuongezeka kwa kasi kwa vifaa, inayounga mkono ukokotoaji wa ziada wa mtiririko bila ugawaji na kurudi nyuma kwa usalama kunaoongozwa na jedwali katika mazingira yasiyo na maktaba sanifu.

## Sifa kuu

- Njia ya haraka ya maagizo ya vifaa: Kwenye aarch64, hutumia maagizo matatu ya CRC yanayofanya kazi kwa sambamba na kujipangia jedwali la uhamisho wakati wa uundaji; kwenye x86_64, hutumia maagizo matatu ya SSE4.2 pamoja na uchunguzi wa sifa wakati wa uendeshaji ili kugawia kazi kiotomatiki.
- Kurudi nyuma kwa usalama wakati wa uundaji: Kwenye malengo yasiyo na uwezo wa kuongezeka kwa kasi kwa vifaa au yaliyozima sifa za std, hurudi kiotomatiki kwenye utekelezaji wa kutafuta katika jedwali la vipande nane uliozalishwa wakati wa uundaji.
- Kiolesura cha mtiririko bila ugawaji: Hutoa crc32c ya uthibitishaji mara moja, crc32c_append ya kuendeleza ukokotoaji, na Crc32cHasher ya mashini ya hali inayoweza kutumiwa tena.

## Onyesho la matumizi

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Kukokotoa mara moja vekta sanifu ya majaribio
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Matokeo ya kuendeleza kwa vipande yanalingana na ya heshia ya mtiririko
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
