# anydb_int

Noyau d'entiers à largeur fixe partagé par le moteur anydb.

Couvre `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128`. Toutes les opérations sont vérifiées : le dépassement, la division par zéro et les décalages invalides renvoient respectivement une erreur explicite.

Les noms des types enveloppes sont basés sur la largeur en bits : `Int16` est un entier signé de 16 bits. Dans les dialectes SQL, `int2`, `int4` et `int8` sont nommés d'après le nombre d'octets, ce qui diffère de la nomenclature par largeur en bits de ce module ; il faut veiller à les distinguer lors du mappage entre couches.

Aucune dépendance externe à l'exécution, utilise `#![no_std]`. Le formatage décimal utilise un tampon sur la pile ; la destination de sortie est déterminée par l'appelant.

## Utilisation

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // En cas de dépassement, renvoie None ; try_* conserve la raison précise.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Le codage/décodage binaire est en big-endian à largeur fixe.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Le texte décimal est produit via Display, en réutilisant en interne le tampon sur la pile.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Interfaces

- `ExtInt` : opérations vérifiées, opérations bit à bit, décalages, codage/décodage textuel et binaire communs aux dix largeurs.
- `checked_*` : renvoie `None` en cas de dépassement ou de division par zéro, conformément à la bibliothèque standard.
- `try_*` : l'addition, la soustraction, la multiplication, la division et le modulo renvoient un `ExtIntError`, en distinguant `OutOfRange` et `DivisionByZero`.
- `parse_text` : analyse décimale, avec signe optionnel ; les types non signés rejettent le signe négatif, et les espaces ASCII en début et fin sont ignorés.
- `ExtIntError` : `InvalidInput` (texte invalide), `OutOfRange` (hors plage), `DivisionByZero`, `InvalidShift` et `BufferTooSmall` (tampon de destination insuffisant).
- `encode_be` / `decode_be` : codage/décodage d'octets big-endian à largeur fixe ; une longueur non conforme renvoie une erreur.
- `encode_memcmp` / `decode_memcmp` : codage big-endian préservant l'ordre, réutilisable pour des cas tels que les clés d'index.
- `to_i128` / `to_u128` / `from_i128` / `from_u128` : conversions entre largeurs ; un dépassement renvoie `OutOfRange`.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128` : types concrets.
