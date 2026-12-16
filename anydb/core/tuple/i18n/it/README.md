# anydb_tuple

Lo strato di codifica/decodifica tra i valori di PostgreSQL e il formato di archiviazione TiKV 9: Row Format v2, Datum comparabile, `VectorFloat32` e chiavi logiche relative.

Il motore di esecuzione locale, l'archiviazione delle righe di TiKV e il Coprocessor DAG condividono tutti questo strato, garantendo una coerenza byte per byte tra scritture e letture. Le chiavi sono sempre chiavi logiche relative; il prefisso `x{keyspace}` viene inserito o rimosso solo da `kv/tikv`.

## Utilizzo

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // I valori delle righe utilizzano payload compatti v2; le colonne NULL registrano solo l'ID della colonna.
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

  // I kernel di distanza si accumulano in f32, come in TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum comparabile: il bit del segno viene invertito; i NaN in virgola mobile vengono normalizzati per essere ordinati al di sopra dell'infinito positivo.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfacce

### Row Format v2

- `RowColumn`: l'ID di una colonna e il suo payload compatto; `None` indica NULL.
- `encode_row`: le righe piccole utilizzano `u8`/`u16_le`; quando l'ID di una colonna supera 255 o un payload supera 65535 byte, passa automaticamente a `u32_le` per le righe grandi.
- `encode_row_with_checksum_stream`: scrive i valori normalizzati delle colonne in ordine crescente di ID in un CRC32 in streaming, aggiunge un trailer di 5 o 9 byte e non alloca alcun buffer intermedio durante l'intero processo.
- `RowV2`: dopo l'analisi, esegue una ricerca binaria per ID colonna; `get` e `is_null` non deserializzano altre colonne. `verify_checksum_stream` ricalcola il checksum in modo streaming e lo confronta con il trailer.

### Datum comparabile

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generano rispettivamente la codifica della chiave comparabile e la codifica compatta del valore; `encode_key_li` codifica più valori consecutivamente.
- La codifica delle chiavi comparabili normalizza prima `-0.0` in `+0.0`, poi normalizza tutti i `NaN` (inclusi i NaN negativi) al `NaN` positivo canonico e infine inverte il bit del segno; pertanto un `NaN` risulta maggiore dell'infinito positivo ed uguale a se stesso. La codifica dei valori preserva il segno di `-0.0` e il payload originale del NaN, garantendo coerenza byte per byte con TiKV.
- La lunghezza in `COMPACT_BYTES` utilizza il varint zig-zag con segno di TiKV, non un varint senza segno.

### Vettori

- `VectorFloat32` / `VectorFloat32Ref`: dimensione `u32_le` seguita da valori `f32_le` contigui; un vettore vuoto è `[0, 0, 0, 0]`.
- La costruzione e la decodifica rifiutano rigorosamente `NaN` e l'infinito positivo/negativo.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: accumulano in `f32`, come in TiKV.
- `l2_norm`: accumula in `f64`, come in pgvector.
- `cosine_distance`: restituisce `NaN` per i vettori nulli.

### Chiavi logiche

- `encode_i64` / `decode_i64`: interi in big-endian con il bit del segno più significativo invertito.
- Chiave di riga: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Chiave di indice: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, codificato come `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; quando la lunghezza è di 9 byte o meno, TiKV potrebbe interpretarlo erroneamente come codifica legacy, pertanto i handle eccessivamente corti vengono rifiutati.
- `encode_scope_datum`: in Modalità A, `_scope_id` è codificato come `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` restituisce l'intervallo semiaperto per quello scope, con un limite superiore pari a `u64::MAX` codificato come `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: stringhe comparabili in memoria di TiKV, raggruppate in blocchi di 8 byte, riempite con zeri e seguite da un marcatore `0xFF - pad_bytes`.
