# anydb_int

Cœur entier à largeur fixe partagé par le moteur anydb.

Prend en charge `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` et `u128`. Toutes les opérations sont vérifiées : les dépassements, les divisions par zéro et les décalages invalides renvoient chacun une erreur distincte.

Les noms des types enveloppes indiquent la largeur en bits ; `Int16` est un entier signé sur 16 bits. Dans les dialectes SQL, `int2`, `int4` et `int8` sont nommés selon le nombre d'octets, ce qui diffère de la dénomination par largeur en bits de ce module — gardez cette distinction à l'esprit lors du mappage entre les couches.

Aucune dépendance externe au moment de l'exécution ; compilé avec `#![no_std]`. Le formatage décimal utilise un tampon de pile, dont la destination de sortie est choisie par l'appelant.

## Utilisation

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Un dépassement renvoie None ; try_* préserve la raison spécifique.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // L'encodage/décodage binaire utilise le format big-endian à largeur fixe.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Le texte décimal est généré via Display, en réutilisant un tampon de pile en interne.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt` : opérations arithmétiques vérifiées, opérations bit à bit, décalages et encodage/décodage texte/binaire partagés par les dix largeurs.
- `checked_*` : renvoie `None` en cas de dépassement ou de division par zéro, conformément à la bibliothèque standard.
- `try_*` : l'addition, la soustraction, la multiplication, la division et le reste renvoient `ExtIntError`, en distinguant `OutOfRange` de `DivisionByZero`.
- `parse_text` : analyse décimale avec un signe optionnel ; les types non signés rejettent le signe moins, et les espaces blancs ASCII en début et fin de chaîne sont ignorés.
- `ExtIntError` : `InvalidInput` (texte mal formé), `OutOfRange` (valeur hors plage), `DivisionByZero`, `InvalidShift` et `BufferTooSmall` (tampon de destination trop petit).
- `encode_be` / `decode_be` : encodage/décodage d'octets en big-endian à largeur fixe ; une incompatibilité de longueur renvoie une erreur.
- `encode_memcmp` / `decode_memcmp` : encodage big-endian préservant l'ordre, réutilisable pour les clés d'index et cas d'usage similaires.
- `to_i128` / `to_u128` / `from_i128` / `from_u128` : conversions entre largeurs ; une valeur hors plage renvoie `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128` : types concrets.
