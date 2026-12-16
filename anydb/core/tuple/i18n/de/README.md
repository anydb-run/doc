# anydb_tuple

Die Kodierungs- und Dekodierungsschicht zwischen PostgreSQL-Werten und dem TiKV-9-Speicherformat: Zeilenformat v2, vergleichbare Datumswerte, `VectorFloat32` und relative logische Schlüssel.

Die lokale Ausführungsumgebung, der TiKV-Zeilenspeicher und der Coprocessor-DAG teilen sich alle diese Schicht und gewährleisten eine bytegenaue Konsistenz zwischen Schreib- und Lesevorgängen. Schlüssel sind stets relative logische Schlüssel; das Präfix `x{keyspace}` wird ausschließlich von `kv/tikv` eingefügt oder entfernt.

## Verwendung

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Zeilenwerte verwenden kompakte v2-Nutzdaten; NULL-Spalten speichern nur die Spalten-ID.
  let id = 7_i64.to_le_bytes();
  let text = b"hello";
  let row = encode_row(&[
    RowColumn::new(1, Some(&id)),
    RowColumn::new(2, Some(text)),
    RowColumn::new(3, None),
  ])?;
  parsed = RowV2::parse(&row)?;
  assert_eq!(parsed.get(2)?, Some(text.as_slice()));
  assert_eq!(parsed.get(3)?, None);
  assert!(parsed.is_null(3));
  assert!(!parsed.is_null(4));

  // Distanzkernel werden in f32 akkumuliert, wie in TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Vergleichbares Datum: Vorzeichenbit wird invertiert; Gleitkommazahlen mit NaN werden so normalisiert, dass sie über positiver Unendlichkeit sortiert werden.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Schnittstellen

### Zeilenformat v2

- `RowColumn`: die ID einer Spalte und eine komprimierte Nutzlast; `None` steht für NULL.
- `encode_row`: Kleine Zeilen verwenden `u8`/`u16_le`; wenn eine Spalten-ID 255 überschreitet oder eine Nutzlast größer als 65535 Bytes ist, wechselt sie automatisch zu `u32_le` für große Zeilen.
- `encode_row_with_checksum_stream`: Schreibt normalisierte Spaltenwerte in aufsteigender Spalten-ID-Reihenfolge in einen Streaming-CRC32, fügt einen 5- oder 9-Byte-Trailer hinzu und verwendet während des gesamten Vorgangs keinen Zwischenpuffer.
- `RowV2`: Führt nach dem Parsen eine binäre Suche nach Spalten-ID durch; `get` und `is_null` deserialisieren keine anderen Spalten. `verify_checksum_stream` berechnet die Prüfsumme erneut im Streaming-Modus und vergleicht sie mit dem Trailer.

### Vergleichbares Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Erzeugen jeweils eine vergleichbare Schlüsselkodierung und eine komprimierte Wertekodierung; `encode_key_li` kodiert mehrere Werte nacheinander.
- Die Kodierung vergleichbarer Schlüssel normalisiert zunächst `-0.0` zu `+0.0`, normalisiert anschließend alle `NaN`-Werte (einschließlich negativer NaN) in den kanonischen positiven `NaN` und kehrt zuletzt das Vorzeichenbit um; dadurch wird `NaN` als größer als positive Unendlichkeit und gleich sich selbst eingeordnet. Die Wertekodierung bewahrt das Vorzeichen von `-0.0` sowie die ursprüngliche NaN-Payload und gewährleistet so eine byteweise Übereinstimmung mit TiKV.
- Die Länge in `COMPACT_BYTES` verwendet das signierte Zig-Zag-Varint von TiKV, kein unsigned Varint.

### Vektoren

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le`-Dimension, gefolgt von aufeinanderfolgenden `f32_le`-Werten; ein leerer Vektor ist `[0, 0, 0, 0]`.
- Konstruktion und Dekodierung lehnen `NaN` sowie positive/negative Unendlichkeit strikt ab.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: Akkumulation in `f32`, wie in TiKV.
- `l2_norm`: Akkumulation in `f64`, wie in pgvector.
- `cosine_distance`: liefert `NaN` für Nullvektoren zurück.

### Logische Schlüssel

- `encode_i64` / `decode_i64`: Big-Endian-Ganzzahlen mit invertiertem höchstwertigem Vorzeichenbit.
- Zeilen-Schlüssel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Index-Schlüssel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodiert als `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; wenn die Länge 9 Byte oder weniger beträgt, kann TiKV sie fälschlich als die Legacy-Kodierung einlesen, daher werden übermäßig kurze Handles verworfen.
- `encode_scope_datum`: In Modus A wird `_scope_id` als `[0x04, u64_be(scope_id)]` kodiert; `scope_range` / `scope_index_range` ergibt das halboffene Intervall für diesen Scope, wobei eine Obergrenze von `u64::MAX` als `[0x05]` kodiert wird.
- `encode_memcmp` / `decode_memcmp`: TiKV-intern vergleichbare Strings, gruppiert in 8-Byte-Blöcke, null-aufgefüllt und gefolgt von einem `0xFF - pad_bytes`-Marker.
