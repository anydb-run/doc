# anydb_tuple

Codec-Schicht zwischen PostgreSQL-Werten und dem TiKV-9-Speicherformat: Row Format v2, vergleichbare Datum-Werte, `VectorFloat32` und relative logische Schlüssel.

Die lokale Ausführungs-Engine, der TiKV-Zeilenspeicher und der Coprocessor-DAG nutzen diese Schicht gemeinsam und gewährleisten bytegenaue Übereinstimmung beim Schreiben und Lesen. Schlüssel sind stets relative logische Schlüssel; das Präfix `x{keyspace}` wird ausschließlich von `kv/tikv` eingefügt oder entfernt.

## Verwendung

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Zeilenwerte verwenden eine kompakte v2-Nutzlast; NULL-Spalten zeichnen nur die Spalten-ID auf.
  let id = 7_i64.to_le_bytes();
  let text = b"hello";
  let row = encode_row(&[
    RowColumn::new(1, Some(&id)),
    RowColumn::new(2, Some(text)),
    RowColumn::new(3, None),
  ])?;
  let parsed = RowV2::parse(&row)?;
  assert_eq!(parsed.get(2)?, Some(text.as_slice()));
  assert_eq!(parsed.get(3)?, None);
  assert!(parsed.is_null(3));
  assert!(!parsed.is_null(4));

  // Distanzkerne akkumulieren gemäß TiKV mit f32.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Vergleichbare Datum-Werte: Vorzeichenbit invertiert; Gleitkomma-NaN wird nach Normalisierung über positiv unendlich einsortiert.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Schnittstellen

### Zeilenformat v2

- `RowColumn`: Spalten-ID und kompakte Nutzlast einer Spalte; `None` steht für NULL.
- `encode_row`: Für kleine Zeilen `u8`/`u16_le`; überschreitet die Spalten-ID 255 oder die Nutzlast 65535 Bytes, wird automatisch auf große Zeilen mit `u32_le` umgeschaltet.
- `encode_row_with_checksum_stream`: Schreibt normalisierte Spaltenwerte in aufsteigender Spalten-ID-Reihenfolge in einen Streaming-CRC32, hängt ein 5-Byte- oder 9-Byte-Suffix an und alloziert dabei durchgehend keine Zwischenpuffer.
- `RowV2`: Nach dem Parsen binäre Suche nach Spalten-ID; `get` und `is_null` deserialisieren keine anderen Spalten; `verify_checksum_stream` berechnet streamingmäßig neu und vergleicht mit dem Suffix.

### Vergleichbare Datum-Werte

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Erzeugen jeweils die vergleichbare Schlüsselcodierung und die kompakte Wertcodierung; `encode_key_li` kodiert mehrere Werte fortlaufend.
- Die Codierung vergleichbarer Schlüssel normalisiert zuerst `-0.0` auf `+0.0`, dann alle `NaN` (einschließlich negativer NaN) auf positives Standard-`NaN` und invertiert schließlich das Vorzeichenbit; daher ist `NaN` größer als positiv unendlich und gleich sich selbst. Die Wertcodierung behält das Vorzeichen von `-0.0` und die ursprüngliche NaN-Nutzlast bei und stimmt bytegenau mit TiKV überein.
- Die Länge von `COMPACT_BYTES` verwendet den vorzeichenbehafteten Zig-Zag-Varint von TiKV, nicht den vorzeichenlosen Varint.

### Vektoren

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le`-Dimension plus aufeinanderfolgende `f32_le`; leerer Vektor ist `[0, 0, 0, 0]`.
- Konstruktion und Dekodierung lehnen `NaN` sowie positiv/negativ unendlich strikt ab.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: Akkumulieren gemäß TiKV mit `f32`.
- `l2_norm`: Akkumuliert gemäß pgvector mit `f64`.
- `cosine_distance`: Gibt für den Nullvektor `NaN` zurück.

### Logische Schlüssel

- `encode_i64` / `decode_i64`: Big-Endian-Ganzzahl mit invertiertem höchstem Vorzeichenbit.
- Zeilenschlüssel: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indexschlüssel: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || Spaltenwerte || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(Länge) | handle`; bei einer Länge von höchstens 9 Bytes wird dies von TiKV fälschlich als alte Codierung interpretiert, daher werden zu kurze Handles abgelehnt.
- `encode_scope_datum`: Die `_scope_id` von Mode A wird als `[0x04, u64_be(scope_id)]` kodiert; `scope_range` / `scope_index_range` geben das halboffene Intervall dieses Scope an, die obere Grenze für `u64::MAX` ist `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: Bei TiKV im Speicher vergleichbare Strings, in 8-Byte-Gruppen, mit Nullauffüllung und dem Marker `0xFF - Anzahl der aufgefüllten Bytes`.
