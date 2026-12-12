# anydb_tuple

Stratul de codificare/decodificare între valorile PostgreSQL și formatul de stocare TiKV 9: Row Format v2, Datum comparabil, `VectorFloat32` și chei logice relative.

Motorul de execuție local, stocarea de rânduri TiKV și DAG-ul Coprocessor partajează acest strat, garantând consistență octet cu octet la scriere și citire. Toate cheile sunt chei logice relative; prefixul `x{keyspace}` este injectat sau eliminat exclusiv de `kv/tikv`.

## Utilizare

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Valorile de rând folosesc o încărcătură v2 compactă; pentru coloanele NULL se înregistrează doar ID-ul coloanei.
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

  // Distanța față de nucleu se acumulează cu f32, conform TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum comparabil: bitul de semn este inversat, iar NaN-urile virgule mobile sunt normalizate și plasate după infinitul pozitiv.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfețe

### Format de rând v2

- `RowColumn`: ID-ul unei coloane și încărcătura sa compactă; `None` indică NULL.
- `encode_row`: pentru rânduri mici se folosesc `u8`/`u16_le`; când ID-ul coloanei depășește 255 sau încărcătura depășește 65535 de octeți, se trece automat la rânduri mari `u32_le`.
- `encode_row_with_checksum_stream`: scrie valorile normalizate ale coloanelor în ordine crescătoare a ID-urilor într-un CRC32 în flux, adăugând un sufix de 5 sau 9 octeți, fără a aloca niciun buffer intermediar.
- `RowV2`: după parsare, efectuează o căutare binară după ID-ul coloanei; `get` și `is_null` nu deserializează alte coloane; `verify_checksum_stream` recalculează în flux și compară sufixul.

### Datum comparabil

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: generează respectiv codificarea cheii comparabile și codificarea valorii compacte; `encode_key_li` codifică secvențial mai multe valori.
- Codificarea cheii comparabile normalizează mai întâi `-0.0` la `+0.0`, apoi normalizează toate NaN-urile (inclusiv NaN-urile negative) la NaN-ul standard pozitiv și, în final, inversează bitul de semn; astfel, `NaN` este mai mare decât infinitul pozitiv și egal cu sine însuși. Codificarea valorii păstrează semnul lui `-0.0` și încărcătura NaN originală, fiind consistentă octet cu octet cu TiKV.
- Lungimea `COMPACT_BYTES` folosește varint-ul cu semn zig-zag al TiKV, nu un varint fără semn.

### Vectori

- `VectorFloat32` / `VectorFloat32Ref`: dimensiune `u32_le` urmată de `f32_le` consecutive; un vector gol este `[0, 0, 0, 0]`.
- Construcția și decodificarea resping strict `NaN`-ul și infinitul pozitiv/negativ.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: se acumulează cu `f32`, conform TiKV.
- `l2_norm`: se acumulează cu `f64`, conform pgvector.
- `cosine_distance`: returnează `NaN` pentru vectori nuli.

### Chei logice

- `encode_i64` / `decode_i64`: întregi big-endian cu cel mai semnificativ bit de semn inversat.
- Cheia de rând: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Cheia de index: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || valori_de_coloană || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(lungime) | handle`; când lungimea nu depășește 9 octeți, TiKV ar putea interpreta greșit codificarea ca fiind veche, prin urmare handle-urile prea scurte sunt respinse.
- `encode_scope_datum`: în Modul A, `_scope_id` este codificat ca `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` specifică intervalul semi-deschis al acestui scope, iar limita superioară `u64::MAX` este `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: șiruri comparabile în memorie TiKV, grupate în secvențe de 8 octeți, completate cu zerouri și urmate de marcajul `0xFF - numărul_de_octeți_completați`.
