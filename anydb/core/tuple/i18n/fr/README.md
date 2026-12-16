# anydb_tuple

Couche d'encodage/décodage entre les valeurs PostgreSQL et le format de stockage TiKV 9 : Format de ligne v2, Datum comparable, `VectorFloat32` et clés logiques relatives.

Le moteur d'exécution local, le stockage de lignes TiKV et le DAG du Coprocessor partagent tous cette couche, garantissant une cohérence octet par octet entre les écritures et les lectures. Les clés sont toujours des clés logiques relatives ; le préfixe `x{keyspace}` n'est injecté ou supprimé que par `kv/tikv`.

## Utilisation

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Les valeurs de ligne utilisent des charges utiles compactes v2 ; les colonnes NULL n'enregistrent que l'ID de colonne.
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

  // Les noyaux de distance s'accumulent en f32, comme dans TiKV.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Datum comparable : le bit de signe est inversé ; le NaN flottant est normalisé pour se classer au-dessus de l'infini positif.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfaces

### Format de ligne v2

- `RowColumn` : l'ID d'une colonne et sa charge utile compacte ; `None` désigne NULL.
- `encode_row` : les petites lignes utilisent `u8`/`u16_le` ; lorsqu'un ID de colonne dépasse 255 ou qu'une charge utile dépasse 65535 octets, le format bascule automatiquement sur `u32_le` pour les grandes lignes.
- `encode_row_with_checksum_stream` : écrit les valeurs de colonnes normalisées par ID de colonne croissant dans un flux CRC32, ajoute une traîne de 5 ou 9 octets et n'alloue aucun tampon intermédiaire.
- `RowV2` : après analyse, effectue une recherche binaire par ID de colonne ; `get` et `is_null` ne désérialisent pas les autres colonnes. `verify_checksum_stream` recalcule la somme de contrôle de manière incrémentale et la compare à la traîne.

### Datum comparable

- `KeyDatum` : `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value` : génèrent respectivement un encodage de clé comparable et un encodage de valeur compact ; `encode_key_li` encode plusieurs valeurs consécutivement.
- L'encodage des clés comparables normalise d'abord `-0.0` en `+0.0`, puis normalise tous les `NaN` (y compris les NaN négatifs) en le `NaN` positif canonique, et inverse enfin le bit de signe ; ainsi, un `NaN` est considéré comme supérieur à l'infini positif et égal à lui-même. L'encodage des valeurs préserve le signe de `-0.0` ainsi que la charge utile d'origine du NaN, garantissant une cohérence octet par octet avec TiKV.
- La longueur dans `COMPACT_BYTES` utilise le varint zig-zag signé de TiKV, et non un varint non signé.

### Vecteurs

- `VectorFloat32` / `VectorFloat32Ref` : une dimension `u32_le` suivie de valeurs `f32_le` contiguës ; un vecteur vide vaut `[0, 0, 0, 0]`.
- La construction et le décodage rejettent strictement les `NaN` ainsi que l'infini positif et négatif.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product` : l'accumulation s'effectue en `f32`, comme dans TiKV.
- `l2_norm` : l'accumulation s'effectue en `f64`, comme dans pgvector.
- `cosine_distance` : renvoie `NaN` pour les vecteurs nuls.

### Clés logiques

- `encode_i64` / `decode_i64` : entiers en big-endian dont le bit de signe le plus significatif est inversé.
- Clé de ligne : `b't' || encode_i64(table_id) || b"_r" || handle`.
- Clé d'index : `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value` : `IndexValueForClusteredIndexVersion1`, encodé sous la forme `tail_len | 125 | 1 | 127 | u16_be(length) | handle` ; lorsque la longueur est de 9 octets ou moins, TiKV peut l'interpréter à tort comme l'encodage hérité, c'est pourquoi les handles trop courts sont rejetés.
- `encode_scope_datum` : en mode A, `_scope_id` est encodé sous la forme `[0x04, u64_be(scope_id)]` ; `scope_range` / `scope_index_range` produit l'intervalle semi-ouvert correspondant à ce scope, avec une borne supérieure égale à `u64::MAX` encodée sous la forme `[0x05]`.
- `encode_memcmp` / `decode_memcmp` : chaînes comparables en mémoire de TiKV, regroupées par blocs de 8 octets, complétées par des zéros et suivies d'un marqueur `0xFF - pad_bytes`.
