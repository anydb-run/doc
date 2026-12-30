# crc32c_simd

Knjižnica za Castagnolijevo kontrolno vsoto s strojno pospešitvijo, ki podpira pretočno izračunavanje brez alokacij in varno pregledniško zamenjavo v okoljih brez standardne knjižnice.

## Ključne lastnosti

- Hitra pot s strojnimi navodili: na aarch64 uporablja tri vzporedna CRC navodila in zloženje premikalnih preglednic, sestavljenih v času prevajanja, na x86_64 pa tri SSE4.2 navodila v kombinaciji z zaznavanjem značilnosti v času izvajanja za samodejno razporejanje.
- Varne zamenjave v času prevajanja: na ciljih brez podpore za strojno pospešitev ali z onemogočenimi funkcijami std se samodejno preklopi na v času prevajanja sestavljeno izvedbo z osmimi preglednicami za rezine.
- Pretočni vmesnik brez alokacij: ponuja enkratno izračunavanje crc32c, inkrementalno nadaljevanje s crc32c_append in ponovno uporabno stanjsko mašino Crc32cHasher.

## Primer uporabe

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Enkratni izračun standardnega testnega vektorja
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Razdeljeno nadaljevanje in pretočni hasher podata enake rezultate
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
