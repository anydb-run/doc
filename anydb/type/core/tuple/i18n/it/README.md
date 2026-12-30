# anydb_tuple

Strato di codifica/decodifica tra i valori di PostgreSQL e il formato di archiviazione di TiKV 9 (formato di riga v2, Comparable Datum, `VectorFloat32` e chiavi logiche relative).

Sia il motore di esecuzione locale, sia l'archiviazione delle righe di TiKV e il Coprocessor DAG condividono questo strato, garantendo la coerenza a livello di byte tra scrittura e lettura. Le chiavi sono sempre chiavi logiche relative; il prefisso `x{keyspace}` viene inserito o rimosso esclusivamente da `kv/tikv`.

## Utilizzo

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // I valori di riga utilizzano un payload v2 compatto; per le colonne NULL viene registrato solo l'ID della colonna.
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

  // La distanza viene accumulata in f32, in modo coerente con TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: il bit del segno viene invertito; i NaN in virgola mobile vengono normalizzati in modo da essere ordinati al di sopra di +∞.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfacce

### Row Format v2

- `RowColumn`: ID della colonna e payload compatto; `None` indica NULL.
- `encode_row`: per le righe piccole vengono utilizzati `u8`/`u16_le`; quando l'ID della colonna supera 255 o il payload supera 65535 byte, si passa automaticamente al formato per righe grandi `u32_le`.
- `encode_row_with_checksum_stream`: scrive i valori delle colonne normalizzati in ordine crescente di ID in un CRC32 in streaming, aggiungendo un finale di 5 o 9 byte, senza allocare alcun buffer intermedio.
- `RowV2`: dopo l'analisi, esegue una ricerca binaria per ID di colonna; `get` e `is_null` non deserializzano le altre colonne. `verify_checksum_stream` ricalcola la checksum in modo streaming e la confronta con quella finale.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generano rispettivamente la codifica confrontabile della chiave e la codifica compatta del valore; `encode_key_li` consente di codificare consecutivamente più valori.
- La codifica confrontabile della chiave normalizza prima `-0.0` in `+0.0`, poi normalizza tutti i NaN (inclusi i NaN negativi) in un NaN positivo canonico e infine inverte il bit del segno; pertanto, i NaN sono maggiori di +∞ e uguali a se stessi. La codifica del valore, invece, preserva il segno di `-0.0` e il payload originale del NaN, garantendo la coerenza byte per byte con TiKV.
- La lunghezza in `COMPACT_BYTES` utilizza l'intero a lunghezza variabile con segno zig-zag di TiKV, non l'intero a lunghezza variabile senza segno.

### Vettori

- `VectorFloat32` / `VectorFloat32Ref`: composti da una dimensione `u32_le` seguita da valori `f32_le` consecutivi; un vettore vuoto è `[0, 0, 0, 0]`.
- Durante la costruzione e la decodifica, `NaN` e gli infiniti positivi/negativi sono rigorosamente esclusi.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: coerenti con TiKV, utilizzano l'accumulo in `f32`.
- `l2_norm`: coerente con pgvector, utilizza l'accumulo in `f64`.
- `cosine_distance`: restituisce `NaN` per i vettori nulli.

### Chiavi logiche

- `encode_i64` / `decode_i64`: interi in big-endian, con il bit di segno più significativo invertito.
- Chiave di riga: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Chiave dell'indice: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, codificato come `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; quando la lunghezza è di 9 byte o meno, TiKV potrebbe interpretarla erroneamente come una codifica di vecchia versione, pertanto gli handle troppo corti vengono rifiutati.
- `encode_memcmp` / `decode_memcmp`: stringhe confrontabili in memoria di TiKV, suddivise in blocchi di 8 byte; le parti incomplete vengono riempite con zeri, seguite dal marcatore `0xFF - pad_bytes`.
