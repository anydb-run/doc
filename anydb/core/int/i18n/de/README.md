# anydb_int

Der gemeinsame, festbreite Ganzzahlkern für alle anydb-Engines.

Deckt `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128`, `u128` ab. Alle Operationen sind prüfend: Überlauf, Division durch Null und ungültige Verschiebungen geben jeweils einen eindeutigen Fehler zurück.

Die Namen der Wrapper-Typen richten sich nach der Bitbreite; `Int16` bezeichnet eine 16-Bit-Zahl mit Vorzeichen. Die SQL-Dialekttypen `int2`, `int4`, `int8` werden nach Byteanzahl benannt und unterscheiden sich von der Bitbreitenbenennung dieses Moduls; bei der schichtenübergreifenden Zuordnung ist auf den Unterschied zu achten.

Keine externen Laufzeitabhängigkeiten, Verwendung von `#![no_std]`. Die dezimale Formatierung nutzt einen Stackpuffer, das Ausgabeziel wird vom Aufrufer bestimmt.

## Verwendung

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Bei Überlauf wird None zurückgegeben; try_* bewahrt den konkreten Fehlergrund.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Die binäre Kodierung und Dekodierung erfolgt in festem Big-Endian-Format.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Der dezimale Text wird über Display ausgegeben, die unterliegende Schicht verwendet denselben Stackpuffer.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## Schnittstelle

- `ExtInt`: Prüfungs- und arithmetische Operationen, Bitoperationen, Verschiebungen sowie Text- und Binärkodierung/-dekodierung für alle zehn Breiten.
- `checked_*`: Gibt bei Überlauf oder Division durch Null `None` zurück, entsprechend der Standardbibliothek.
- `try_*`: Addition, Subtraktion, Multiplikation, Division und Restoperation geben `ExtIntError` zurück und unterscheiden zwischen `OutOfRange` und `DivisionByZero`.
- `parse_text`: Dezimales Parsen, mit optionalem Vorzeichen; bei vorzeichenlosen Typen wird ein Minuszeichen abgelehnt, führende und nachfolgende ASCII-Leerzeichen werden ignoriert.
- `ExtIntError`: `InvalidInput` (ungültiger Text), `OutOfRange` (außerhalb des Bereichs), `DivisionByZero`, `InvalidShift` und `BufferTooSmall` (Zielpuffer zu klein).
- `encode_be` / `decode_be`: Festbreite Big-Endian-Bytekodierung/-dekodierung; bei abweichender Länge wird ein Fehler zurückgegeben.
- `encode_memcmp` / `decode_memcmp`: Reihenfolgeerhaltende Big-Endian-Kodierung, wiederverwendbar für Indexpfade usw.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Konvertierung zwischen Breiten; bei Überlauf wird `OutOfRange` zurückgegeben.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: Konkrete Typen.
