# anydb_tuple

Strat de codificare/decodificare între valorile PostgreSQL și formatul de stocare TiKV 9 (format de rând v2, Comparable Datum, `VectorFloat32` și chei logice relative).

Motorul de execuție local, stocarea de rânduri TiKV și Coprocessor DAG partajează acest strat, asigurând coerența la nivel de byte între scriere și citire. Cheile sunt întotdeauna chei logice relative; prefixul `x{keyspace}` este injectat sau eliminat exclusiv de `kv/tikv`.

## Utilizare

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Valorile de rând folosesc o încărcătură utilă v2 compactă; coloanele NULL sunt înregistrate doar prin ID-ul coloanei.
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

  // Distanța este acumulată ca f32, în concordanță cu TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: bitul de semn este inversat; NaN-urile virgule mobile sunt normalizate pentru a se sorta după infinitul pozitiv.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfețe

### Formatul de rând v2

- `RowColumn`: ID-ul coloanei și încărcătura utilă compactă; `None` indică NULL.
- `encode_row`: Rândurile mici folosesc `u8`/`u16_le`; când ID-ul coloanei depășește 255 sau încărcătura utilă depășește 65535 de octeți, se comută automat la formatul de rând mare `u32_le`.
- `encode_row_with_checksum_stream`: Scrie valorile normalizate ale coloanelor în ordine crescătoare a ID-urilor coloanelor într-un CRC32 în flux, adăugând un sufix de 5 sau 9 octeți, fără a aloca niciun buffer intermediar.
- `RowV2`: După parsare, efectuează o căutare binară pe ID-urile coloanelor; `get` și `is_null` nu deserializează alte coloane. `verify_checksum_stream` recalculează checksum-ul în flux și îl compară cu checksum-ul din sufix.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: Generează, respectiv, codificarea comparabilă a cheii și codificarea compactă a valorii; `encode_key_li` poate codifica consecutiv mai multe valori.
- Codificarea cheilor comparabile normalizează mai întâi `-0.0` la `+0.0`, apoi normalizează toate NaN-urile (inclusiv NaN-urile negative) la un NaN pozitiv canonic și, în final, inversează bitul de semn; astfel, NaN este mai mare decât infinitul pozitiv și egal cu sine însuși. Codificarea valorilor păstrează semnul lui `-0.0` și încărcătura utilă originală a NaN-ului, asigurând coerența byte cu byte cu TiKV.
- Lungimea din `COMPACT_BYTES` folosește întregul variabil cu semn zig-zag al TiKV, nu întregul variabil fără semn.

### Vectori

- `VectorFloat32` / `VectorFloat32Ref`: Constă dintr-o dimensiune `u32_le` urmată de valori `f32_le` consecutive; un vector gol este `[0, 0, 0, 0]`.
- `NaN`-urile și infinitul pozitiv/negativ sunt respinse strict la construcție și decodificare.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: În concordanță cu TiKV, se folosește acumulare cu `f32`.
- `l2_norm`: În concordanță cu pgvector, se folosește acumulare cu `f64`.
- `cosine_distance`: Returnează `NaN` pentru vectorii nuli.

### Chei logice

- `encode_i64` / `decode_i64`: Numere întregi în format big-endian, cu bitul de semn cel mai semnificativ inversat.
- Cheie de rând: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Cheia de index: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, codificat ca `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; când lungimea este de 9 octeți sau mai puțin, TiKV poate interpreta greșit codificarea ca fiind una veche, deci handle-urile prea scurte sunt respinse.
- `encode_memcmp` / `decode_memcmp`: Șiruri de caractere comparabile în memorie pentru TiKV, împărțite în blocuri de 8 octeți; porțiunile incomplete sunt completate cu zerouri, urmate de marcajul `0xFF - pad_bytes`.
