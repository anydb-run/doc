# anydb_tuple

Couche de codage/décodage entre les valeurs PostgreSQL et le format de stockage TiKV 9 : Row Format v2, Datum comparable, `VectorFloat32` et clé logique relative.

Le moteur d'exécution local, le stockage par ligne de TiKV et le DAG Coprocessor partagent cette couche, garantissant une identité octet par octet entre l'écriture et la lecture. Les clés sont systématiquement des clés logiques relatives ; le préfixe `x{keyspace}` n'est injecté ou retiré que par `kv/tikv`.

## Utilisation

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Les valeurs de ligne utilisent une charge v2 compacte ; les colonnes NULL ne font que référencer l'ID de colonne.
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

  // Les noyaux de distance s'accumulent en f32 conformément à TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum comparable : inversion du bit de signe, les NaN flottants normalisés se placent au-dessus de +∞.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interface

### Format de ligne v2

- `RowColumn` : l'ID de colonne et la charge compacte d'une colonne ; `None` représente NULL.
- `encode_row` : les petites lignes utilisent `u8`/`u16_le` ; le passage automatique au format de grande ligne `u32_le` s'effectue lorsque l'ID de colonne dépasse 255 ou que la charge dépasse 65 535 octets.
- `encode_row_with_checksum_stream` : écrit les valeurs de colonnes normalisées dans un CRC32 en flux trié par ID de colonne croissant, en appendant une fin de 5 ou 9 octets, sans allocation de tampon intermédiaire.
- `RowV2` : après analyse, recherche binaire par ID de colonne ; `get` et `is_null` ne désérialisent pas les autres colonnes ; `verify_checksum_stream` recalcule en flux et compare la fin.

### Datum comparable

- `KeyDatum` : `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value` : génèrent respectivement un encodage de clé comparable et un encodage de valeur compact ; `encode_key_li` encode de manière continue plusieurs valeurs.
- L'encodage de clé
- La longueur de `COMPACT_BYTES` utilise le varint zig-zag signé de TiKV, et non le varint non signé.

### Vecteurs

- `VectorFloat32` / `VectorFloat32Ref` : dimension en `u32_le` suivie de `f32_le` consécutifs ; un vecteur vide vaut `[0, 0, 0, 0]`.
- La construction et le décodage rejettent strictement `NaN` ainsi que les infinis positif et négatif.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product` : accumulation en `f32`, comme dans TiKV.
- `l2_norm` : accumulation en `f64`, comme dans pgvector.
- `cosine_distance` : un vecteur nul renvoie `NaN`.

### Clés logiques

- `encode_i64` / `decode_i64` : entier big-endian dont le bit de signe le plus significatif est inversé.
- Clé de ligne : `b't' || encode_i64(table_id) || b"_r" || handle`.
- Clé d'index : `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || valeur_de_colonne || [handle]`.
- `encode_common_handle_index_value` : `IndexValueForClusteredIndexVersion1`, soit `tail_len | 125 | 1 | 127 | u16_be(longueur) | handle` ; si la longueur n'excède pas 9 octets, TiKV l'interprète à tort comme un ancien encodage, d'où le rejet des handles trop courts.
- `encode_scope_datum` : le `_scope_id` du mode A est encodé sous la forme `[0x04, u64_be(scope_id)]` ; `scope_range` / `scope_index_range` donne l'intervalle semi-ouvert de ce scope, la borne supérieure `u64::MAX` étant `[0x05]`.
- `encode_memcmp` / `decode_memcmp` : chaînes comparables en mémoire de TiKV, regroupées par blocs de 8 octets, complétées par des zéros avec marqueur `0xFF - nombre_d'octets_de_comblement`.
