# crc32c_simd

Bibliotecă de verificare Castagnoli cu accelerare hardware, care suportă calculul incremental în flux fără alocare și revenirea sigură bazată pe tabele în medii no_std.

## Caracteristici principale

- Fast path cu instrucțiuni hardware: pe aarch64 utilizează instrucțiuni CRC paralele pe trei căi cu împăturirea tabelelor de deplasare la compilare, iar pe x86_64 utilizează instrucțiuni SSE4.2 pe trei căi, cu detecție a caracteristicilor la rulare și despachetare automată.
- Revenire sigură la compilare: pe țintele fără accelerare hardware sau cu feature-ul std dezactivat, revine automat la implementarea cu căutare pe tabele în opt felii, generată la compilare.
- Interfață în flux fără alocare: oferă verificarea unică crc32c, continuarea incrementală crc32c_append și mașina de stare reutilizabilă Crc32cHasher.

## Demo de utilizare

```rust
use crc32c_simd::{Crc32cHasher, crc32c, crc32c_append};

fn main() {
  // Calcul unic pe vectorii de test standard
  let digest = crc32c(b"123456789");
  assert_eq!(digest, 0xe306_9283);

  // Rezultatele calculului continuu pe segmente și ale hash-ului în flux sunt în concordanță
  let appended = crc32c_append(crc32c(b"1234"), b"56789");
  let mut hasher = Crc32cHasher::new();
  hasher.update(b"1234");
  hasher.update(b"56789");
  assert_eq!(appended, digest);
  assert_eq!(hasher.finalize(), digest);
}
```
