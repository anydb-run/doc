# anydb_int

Noyau d'entiers à largeur fixe partagé par le moteur anydb.

Couvre `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` et `u128`. Toutes les opérations sont vérifiées : dépassement, division par zéro et décalage invalide renvoient chacun une erreur distincte.

Les noms des types enveloppe sont basés sur la largeur en bits ; `Int16` désigne un entier signé sur 16 bits. Dans les dialectes SQL, `int2`, `int4` et `int8` sont nommés selon leur taille en octets, ce qui diffère de la nomenclature par largeur en bits de ce module — il convient de prêter attention à cette distinction lors de la mise en correspondance entre les couches.

Aucune dépendance d'exécution externe ; construction avec `#![no_std]`. Le formatage décimal utilise un tampon de pile, la destination de sortie étant spécifiée par l'appelant.

## Utilisation

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Renvoie None en cas de dépassement ; try_* conserve la cause exacte de l'erreur.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Le codage/décodage binaire utilise un format big-endian à largeur fixe.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Le texte décimal est émis via Display, en réutilisant un tampon de pile en sous-jacent.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt` : opérations arithmétiques vérifiées, opérations bit à bit, décalages, ainsi que codage/décodage textuel et binaire partagés par les dix largeurs.
- `checked_*` : renvoie `None` en cas de dépassement ou de division par zéro, conformément au comportement de la bibliothèque standard.
- `try_*` : l'addition, la soustraction, la multiplication, la division et le modulo renvoient un `ExtIntError`, en distinguant `OutOfRange` et `DivisionByZero`.
- `parse_text` : analyse décimale prenant en charge un signe optionnel ; les types non signés rejettent le signe négatif, et les espaces ASCII en début et fin de chaîne sont ignorés.
- `ExtIntError` : `InvalidInput` (texte au format incorrect), `OutOfRange` (valeur hors plage), `DivisionByZero` (division par zéro), `InvalidShift` (décalage invalide) et `BufferTooSmall` (tampon de destination trop petit).
- `encode_be` / `decode_be` : codage/décodage en octets big-endian à largeur fixe ; une erreur est renvoyée si les longueurs ne correspondent pas.
- `encode_memcmp` / `decode_memcmp` : codage big-endian préservant l'ordre, réutilisable pour les clés d'indexation et des cas analogues.
- `to_i128` / `to_u128` / `from_i128` / `from_u128` : conversions entre largeurs ; renvoie `OutOfRange` en cas de dépassement.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128` : types concrets.
