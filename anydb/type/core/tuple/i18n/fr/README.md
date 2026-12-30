# anydb_tuple

Couche d'encodage/décodage entre les valeurs PostgreSQL et le format de stockage TiKV 9 (format de ligne v2, Comparable Datum, `VectorFloat32` et clés logiques relatives).

Le moteur d'exécution local, le stockage de lignes TiKV et le DAG de coprocesseur partagent tous cette couche, garantissant une cohérence au niveau des octets entre écritures et lectures. Les clés sont toujours des clés logiques relatives ; le préfixe `x{keyspace}` n'est injecté ou retiré que par `kv/tikv`.

## Utilisation

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Les valeurs de ligne utilisent une charge utile compacte v2 ; les colonnes NULL ne conservent que l'ID de colonne.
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

  // Les noyaux de distance accumulent en f32, conformément à TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum : le bit de signe est inversé ; les NaN flottants sont normalisés pour se classer au-dessus de +∞.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaces

### Format de ligne v2

- `RowColumn` : ID de la colonne et charge utile compacte ; `None` indique NULL.
- `encode_row` : les petites lignes utilisent `u8`/`u16_le` ; lorsque l'ID de colonne dépasse 255 ou que la charge utile dépasse 65535 octets, le format de grande ligne `u32_le` est automatiquement utilisé.
- `encode_row_with_checksum_stream` : écrit les valeurs de colonnes normalisées dans un CRC32 en flux par ordre croissant d'ID de colonne, puis ajoute une terminaison de 5 ou 9 octets, sans allouer de tampon intermédiaire.
- `RowV2` : après analyse, recherche binaire par ID de colonne ; `get` et `is_null` ne désérialisent pas les autres colonnes. `verify_checksum_stream` recalcule la somme de contrôle en flux et la compare à celle de la terminaison.

### Comparable Datum

- `KeyDatum` : `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value` : génèrent respectivement un encodage de clé comparable et un encodage de valeur compact ; `encode_key_li` permet d'encoder plusieurs valeurs consécutivement.
- L'encodage de clé comparable normalise d'abord `-0.0` en `+0.0`, puis tous les `NaN` (y compris les NaN négatifs) en un `NaN` positif canonique, et inverse enfin le bit de signe ; les `NaN` sont donc supérieurs à +∞ et égaux à eux-mêmes. L'encodage de valeur conserve le signe de `-0.0` et la charge utile NaN originale, assurant une cohérence octet par octet avec TiKV.
- La longueur dans `COMPACT_BYTES` utilise l'entier à longueur variable signé zig-zag de TiKV, et non un entier à longueur variable non signé.

### Vecteurs

- `VectorFloat32` / `VectorFloat32Ref` : composés d'une dimension `u32_le` suivie de valeurs `f32_le` consécutives ; un vecteur vide est `[0, 0, 0, 0]`.
- `NaN` ainsi que l'infini positif/négatif sont strictement rejetés lors de la construction et du décodage.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product` : conformément à TiKV, accumulation en `f32`.
- `l2_norm` : conformément à pgvector, accumulation en `f64`.
- `cosine_distance` : renvoie `NaN` pour les vecteurs nuls.

### Clés logiques

- `encode_i64` / `decode_i64` : entiers big-endian dont le bit de signe de poids fort est inversé.
- Clé de ligne : `b't' || encode_i64(table_id) || b"_r" || handle`.
- Clé d'index : `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value` : `IndexValueForClusteredIndexVersion1`, encodé en `tail_len | 125 | 1 | 127 | u16_be(length) | handle` ; lorsque la longueur est de 9 octets ou moins, TiKV peut l'interpréter à tort comme un encodage ancien, les handles trop courts sont donc rejetés.
- `encode_memcmp` / `decode_memcmp` : chaînes comparables en mémoire de TiKV, divisées en blocs de 8 octets, complétées par des zéros si nécessaire, suivies du marqueur `0xFF - pad_bytes`.
