# anydb_int

Ein von der anydb-Engine gemeinsam genutzter Kern für Ganzzahlen mit fester Breite.

Abgedeckt werden `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` und `u128`. Alle Operationen sind überprüfbar: Überlauf, Division durch Null und ungültige Verschiebungen geben jeweils unterschiedliche Fehler zurück.

Die Namen der Wrapper-Typen orientieren sich an der Bitbreite; `Int16` bezeichnet eine 16-Bit-Ganzzahl mit Vorzeichen. In SQL-Dialekten werden `int2`, `int4` und `int8` nach der Byteanzahl benannt, was sich von der Bitbreitenbenennung dieses Moduls unterscheidet – bei der Abbildung über Schichten hinweg ist dieser Unterschied zu beachten.

Keine externen Laufzeitabhängigkeiten; wird mit `#![no_std]` kompiliert. Die dezimale Formatierung verwendet einen Stack-Buffer, dessen Ausgabeziel vom Aufrufer bestimmt wird.

## Verwendung

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Gibt bei Überlauf None zurück; try_* bewahrt die konkrete Fehlerursache auf.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Die binäre Kodierung/Dekodierung verwendet ein Big-Endian-Format fester Breite.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Dezimale Textausgabe erfolgt über Display, wobei im Hintergrund ein Stack-Buffer wiederverwendet wird.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: Von allen zehn Breiten geteilte geprüfte arithmetische Operationen, Bitoperationen, Verschiebungen sowie Text- und Binärkodierung/-dekodierung.
- `checked_*`: Gibt bei Überlauf oder Division durch Null `None` zurück, entsprechend dem Verhalten der Standardbibliothek.
- `try_*`: Addition, Subtraktion, Multiplikation, Division und Modulo geben einen `ExtIntError` zurück und unterscheiden zwischen `OutOfRange` und `DivisionByZero`.
- `parse_text`: Dezimales Parsing mit optionalem Vorzeichen; vorzeichenlose Typen lehnen ein Minuszeichen ab, führende und nachfolgende ASCII-Leerzeichen werden ignoriert.
- `ExtIntError`: `InvalidInput` (fehlerhaft formatierter Text), `OutOfRange` (außerhalb des Wertebereichs), `DivisionByZero` (Division durch Null), `InvalidShift` (ungültige Verschiebung) sowie `BufferTooSmall` (Zielbuffer zu klein).
- `encode_be` / `decode_be`: Big-Endian-Byte-Kodierung/-dekodierung fester Breite; bei nicht übereinstimmender Länge wird ein Fehler zurückgegeben.
- `encode_memcmp` / `decode_memcmp`: Big-Endian-Kodierung, die die Sortierreihenfolge beibehält und sich für Indexschlüssel und ähnliche Anwendungsfälle wiederverwenden lässt.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Konvertierung zwischen Breiten; bei Überschreiten des Wertebereichs wird `OutOfRange` zurückgegeben.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrete Typen.
