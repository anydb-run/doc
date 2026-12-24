# anydb_tuple

Die Kodierungs-/Dekodierungsschicht zwischen PostgreSQL-Werten und dem TiKV-9-Speicherformat (Zeilenformat v2, Comparable Datum, `VectorFloat32` sowie relative logische Schlüssel).

Sowohl die lokale Ausführungsebene als auch die TiKV-Zeilenspeicherung und der Coprocessor DAG teilen sich diese Schicht, wodurch eine bytegenaue Konsistenz beim Schreiben und Lesen gewährleistet wird. Die Schlüssel sind stets relative logische Schlüssel; das Präfix `x{keyspace}` wird ausschließlich von `kv/tikv` eingefügt oder entfernt.

## Verwendung

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Zeilenwerte verwenden eine kompakte v2-Nutzlast; bei NULL-Spalten wird nur die Spalten-ID aufgezeichnet.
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

  // Die Distanzkerne akkumulieren in f32, konsistent mit TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: Vorzeichenbit invertiert; Gleitkomma-NaN werden so normalisiert, dass sie oberhalb von positiver Unendlichkeit einsortiert werden.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Schnittstellen

### Zeilenformat v2

- `RowColumn`: Spalten-ID und kompakte Nutzlast; `None` steht für NULL.
- `encode_row`: Kleine Zeilen verwenden `u8`/`u16_le`; wenn die Spalten-ID 255 überschreitet oder die Nutzlast 65535 Bytes überschreitet, wird automatisch auf das große Zeilenformat `u32_le` umgeschaltet.
- `encode_row_with_checksum_stream`: Schreibt die normalisierten Spaltenwerte in aufsteigender Spalten-ID-Reihenfolge in einen Streaming-CRC32, hängt einen 5- oder 9-Byte-Anhang an und allokiert dabei durchgehend keine Zwischenpuffer.
- `RowV2`: Nach dem Parsen erfolgt eine binäre Suche nach Spalten-ID; `get` und `is_null` deserialisieren keine anderen Spalten. `verify_checksum_stream` berechnet die Prüfsumme erneut im Streaming-Verfahren und vergleicht sie mit der Prüfsumme im Anhang.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Erzeugen jeweils eine vergleichbare Schlüsselkodierung und eine kompakte Wertkodierung; `encode_key_li` kann mehrere Werte fortlaufend kodieren.
- Die vergleichbare Schlüsselkodierung normalisiert zunächst `-0.0` zu `+0.0`, dann alle `NaN` (einschließlich negativer NaN) zu einem kanonischen positiven `NaN` und invertiert schließlich das Vorzeichenbit; daher ist `NaN` größer als positive Unendlichkeit und gleich sich selbst. Die Wertkodierung hingegen bewahrt das Vorzeichen von `-0.0` und die ursprüngliche NaN-Nutzlast, um byteweise Übereinstimmung mit TiKV sicherzustellen.
- Die Längen in `COMPACT_BYTES` verwenden vorzeichenbehaftete Zig-Zag-Varints gemäß TiKV, nicht vorzeichenlose Varints.

### Vektoren

- `VectorFloat32` / `VectorFloat32Ref`: Bestehen aus einer `u32_le`-Dimension, gefolgt von aufeinanderfolgenden `f32_le`-Werten; ein leerer Vektor ist `[0, 0, 0, 0]`.
- Bei Konstruktion und Dekodierung werden `NaN` sowie positive/negative Unendlichkeit strikt abgelehnt.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: Wie bei TiKV wird mit `f32` akkumuliert.
- `l2_norm`: Wie bei pgvector wird mit `f64` akkumuliert.
- `cosine_distance`: Gibt für Nullvektoren `NaN` zurück.

### Logische Schlüssel

- `encode_i64` / `decode_i64`: Big-Endian-Ganzzahlen, bei denen das höchstwertige Vorzeichenbit invertiert wird.
- Zeilen-Schlüssel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indexschlüssel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodiert als `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; bei einer Länge von 9 Bytes oder weniger könnte TiKV dies fälschlich als Legacy-Kodierung lesen, daher werden zu kurze Handles abgelehnt.
- `encode_memcmp` / `decode_memcmp`: TiKV-memcomparable Strings, in 8-Byte-Blöcke aufgeteilt, wobei unvollständige Teile mit Nullen aufgefüllt werden, gefolgt vom Marker `0xFF - pad_bytes`.
