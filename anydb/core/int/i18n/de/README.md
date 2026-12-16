# anydb_int

Ganzzahl-Kern mit fester Breite, der von der anydb-Engine gemeinsam genutzt wird.

Umfasst `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`, `i128` und `u128`. Alle Operationen werden überprüft: Überlauf, Division durch Null und ungültige Verschiebungen geben jeweils einen eigenen Fehler zurück.

Die Namen der Wrapper-Typen richten sich nach der Bitbreite; `Int16` ist eine 16-Bit-Ganzzahl mit Vorzeichen. In SQL-Dialekten werden `int2`, `int4` und `int8` nach der Byteanzahl benannt, was von der bitbreitenbasierten Benennung dieses Moduls abweicht – beachten Sie diesen Unterschied bei der Abbildung zwischen den Ebenen.

Keine externen Laufzeitabhängigkeiten; erstellt mit `#![no_std]`. Die Dezimalformatierung verwendet einen Stack-Puffer, wobei das Ausgabedestination vom Aufrufer gewählt wird.

## Verwendung

```rust
use anydb_int::{ExtInt, ExtIntError, Int8, Uint64};

fn main() -> Result<(), ExtIntError> {
  // Überlauf gibt None zurück; try_* bewahrt den spezifischen Grund.
  assert_eq!(Int8::new(127).checked_add(Int8::new(1)), None);
  assert_eq!(Int8::new(120).try_add(Int8::new(7))?, Int8::new(127));

  // Binäre Kodierung/Dekodierung verwendet Big-Endian mit fester Breite.
  let value = Uint64::new(18_446_744_073_709_551_615);
  let mut buf = [0_u8; 8];
  value.encode_be(&mut buf)?;
  assert_eq!(Uint64::decode_be(&buf)?, value);

  // Dezimaltext wird über Display ausgegeben, wobei im Hintergrund ein Stack-Puffer wiederverwendet wird.
  assert_eq!(value.to_string(), "18446744073709551615");
  assert_eq!(Uint64::parse_text("42")?, Uint64::new(42));
  Ok(())
}
```

## API

- `ExtInt`: überprüfte Arithmetik, bitweise Operationen, Verschiebungen sowie Text- und Binärkodierung/-dekodierung, die über alle zehn Breiten hinweg gemeinsam genutzt werden.
- `checked_*`: gibt bei Überlauf oder Division durch Null `None` zurück, im Einklang mit der Standardbibliothek.
- `try_*`: Addition, Subtraktion, Multiplikation, Division und Rest geben `ExtIntError` zurück und unterscheiden dabei zwischen `OutOfRange` und `DivisionByZero`.
- `parse_text`: Dezimalparse mit optionalem Vorzeichen; vorzeichenlose Typen lehnen ein Minuszeichen ab, und führende bzw. nachfolgende ASCII-Leerzeichen werden ignoriert.
- `ExtIntError`: `InvalidInput` (fehlgeformter Text), `OutOfRange` (außerhalb des Wertebereichs), `DivisionByZero`, `InvalidShift` und `BufferTooSmall` (Zielpuffer zu klein).
- `encode_be` / `decode_be`: Big-Endian-Bytekodierung/-dekodierung mit fester Breite; eine Längenabweichung führt zu einem Fehler.
- `encode_memcmp` / `decode_memcmp`: reihenfolgetreue Big-Endian-Kodierung, wiederverwendbar für Indexschlüssel und ähnliche Anwendungsfälle.
- `to_i128` / `to_u128` / `from_i128` / `from_u128`: Konvertierungen zwischen Breiten; außerhalb des Wertebereichs wird `OutOfRange` zurückgegeben.
- `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Int64`, `Uint64`, `Int128`, `Uint128`: konkrete Typen.
