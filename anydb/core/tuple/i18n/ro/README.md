# anydb_tuple

Stratul de codificare/decodificare dintre valorile PostgreSQL și formatul de stocare TiKV 9: Formatul de rând v2, Datum comparabil, `VectorFloat32` și chei logice relative.

Motorul local de execuție, stocarea de rânduri TiKV și Coprocessor DAG partajează toate acest strat, garantând consistență octet cu octet între scrieri și citiri. Cheile sunt întotdeauna chei logice relative; prefixul `x{keyspace}` este inserat sau eliminat doar de `kv/tikv`.

## Utilizare

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Valorile rândului folosesc payload-uri compacte v2; coloanele NULL înregistrează doar ID-ul coloanei.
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

  // Kernel-urile de distanță se acumulează în f32, ca în TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum comparabil: bitul de semn este inversat; NaN-ul în virgulă mobilă este normalizat pentru a se sorta deasupra infinitului pozitiv.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfețe

### Formatul de rând v2

- `RowColumn`: ID-ul unei coloane și payload-ul compact; `None` denotă NULL.
- `encode_row`: rândurile mici folosesc `u8`/`u16_le`; când ID-ul unei coloane depășește 255 sau un payload depășește 65535 de octeți, comută automat la `u32_le` pentru rânduri mari.
- `encode_row_with_checksum_stream`: scrie valorile normalizate ale coloanelor în ordine crescătoare a ID-urilor coloanelor într-un flux CRC32, adaugă un trailer de 5 sau 9 octeți și nu alocă niciun buffer intermediar pe parcurs.
- `RowV2`: după parsare, efectuează o căutare binară după ID-ul coloanei; `get` și `is_null` nu deserializează alte coloane. `verify_checksum_stream` recalculează checksum-ul în mod streaming și îl compară cu trailerul.

### Datum comparabil

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generează respectiv codificarea cheii comparabile și codificarea valorii compacte; `encode_key_li` codifică mai multe valori consecutiv.
- Codificarea cheilor comparabile normalizează mai întâi `-0.0` la `+0.0`, apoi normalizează toate valorile `NaN` (inclusiv NaN-ul negativ) la `NaN`-ul canonic pozitiv și, în final, inversează bitul de semn; astfel, `NaN` se compară ca fiind mai mare decât infinitul pozitiv și egal cu el însuși. Codificarea valorilor păstrează semnul lui `-0.0` și încărcătura NaN originală, asigurând consistența octet cu octet cu TiKV.
- Lungimea din `COMPACT_BYTES` utilizează varint-ul zig-zag cu semn al TiKV, nu un varint fără semn.

### Vectori

- `VectorFloat32` / `VectorFloat32Ref`: dimensiune `u32_le` urmată de valori `f32_le` contigue; un vector gol este `[0, 0, 0, 0]`.
- Construcția și decodarea resping strict `NaN` și infinitul pozitiv/negativ.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: acumulare în `f32`, ca în TiKV.
- `l2_norm`: acumulează în `f64`, ca în pgvector.
- `cosine_distance`: returnează `NaN` pentru vectorii nuli.

### Chei logice

- `encode_i64` / `decode_i64`: întregi big-endian cu bitul de semn cel mai semnificativ inversat.
- Cheie de rând: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Cheie de index: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, codificat ca `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; când lungimea este de 9 octeți sau mai puțin, TiKV o poate interpreta greșit ca fiind codificarea legacy, astfel încât handle-urile prea scurte sunt respinse.
- `encode_scope_datum`: în Modul A, `_scope_id` este codificat ca `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` produce intervalul semi-deschis pentru acel scope, cu o limită superioară de `u64::MAX` codificată ca `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: șiruri comparabile în memorie ale TiKV, grupate în blocuri de 8 octeți, completate cu zerouri și urmate de un marker `0xFF - pad_bytes`.
