# anydb_tuple

Strato di codifica/decodifica tra i valori di PostgreSQL e il formato di archiviazione di TiKV 9: Row Format v2, Datum confrontabili, `VectorFloat32` e chiavi logiche relative.

Il motore di esecuzione locale, l'archiviazione delle righe di TiKV e il Coprocessor DAG condividono questo strato, garantendo coerenza byte per byte tra scrittura e lettura. Le chiavi sono sempre chiavi logiche relative; il prefisso `x{keyspace}` viene inserito o rimosso esclusivamente da `kv/tikv`.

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

  // La distanza dal nucleo viene calcolata tramite accumulazione in f32, come in TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum confrontabili: il bit del segno viene invertito e i NaN in virgola mobile, dopo la normalizzazione, vengono posizionati al di sopra del positivo infinito.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfacce

### Formato di riga v2

- `RowColumn`: ID della colonna e payload compatto per una singola colonna; `None` indica NULL.
- `encode_row`: per le righe piccole utilizza `u8`/`u16_le`; quando l'ID della colonna supera 255 o il payload supera 65535 byte, passa automaticamente alle righe grandi con `u32_le`.
- `encode_row_with_checksum_stream`: scrive i valori delle colonne normalizzati in ordine crescente di ID di colonna in un CRC32 a flusso, aggiungendo un finale di 5 o 9 byte, senza allocare buffer intermedi.
- `RowV2`: dopo l'analisi esegue una ricerca binaria per ID di colonna; `get` e `is_null` non deserializzano le altre colonne; `verify_checksum_stream` ricalcola in modo stream il checksum e lo confronta con il finale.

### Datum confrontabili

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generano rispettivamente la codifica della chiave confrontabile e quella del valore compatto; `encode_key_li` codifica in sequenza più valori.
- La codifica della chiave confrontabile normalizza prima `-0.0` in `+0.0`, poi normalizza tutti i NaN (inclusi i NaN negativi) nel NaN standard positivo, e infine inverte il bit del segno; di conseguenza, i NaN sono maggiori del positivo infinito e uguali a se stessi. La codifica del valore preserva il segno di `-0.0` e il payload NaN originale, garantendo la coerenza byte per byte con TiKV.
- La lunghezza di `COMPACT_BYTES` utilizza il varint con segno zig-zag di TiKV, non il varint senza segno.

### Vettori

- `VectorFloat32` / `VectorFloat32Ref`: dimensione in `u32_le` seguita da `f32_le` consecutivi; un vettore vuoto è `[0, 0, 0, 0]`.
- La costruzione e la decodifica rifiutano rigorosamente `NaN` e infinito positivo/negativo.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: calcolati tramite accumulazione in `f32`, come in TiKV.
- `l2_norm`: calcolato tramite accumulazione in `f64`, come in pgvector.
- `cosine_distance`: restituisce `NaN` per i vettori nulli.

### Chiavi logiche

- `encode_i64` / `decode_i64`: interi in big-endian con il bit del segno più significativo invertito.
- Chiave di riga: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Chiave di indice: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || valori_colonne || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(lunghezza) | handle`; se la lunghezza non supera 9 byte, verrebbe interpretata erroneamente da TiKV come codifica vecchia, pertanto i handle troppo brevi vengono rifiutati.
- `encode_scope_datum`: in Mode A, `_scope_id` viene codificato come `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` forniscono l'intervallo semiaperto per tale scope, con il limite superiore `u64::MAX` rappresentato da `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: stringhe confrontabili in memoria per TiKV, suddivise in blocchi di 8 byte, completati con zeri e seguiti dal marcatore `0xFF - numero_di_byte_di_completamento`.
