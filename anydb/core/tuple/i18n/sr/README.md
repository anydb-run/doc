# anydb_tuple

Слој за кодирање/декодирање између вредности PostgreSQL-а и формата складишта TiKV 9: Row Format v2, упоредив Datum, `VectorFloat32` и релативни логички кључеви.

Локални извршни мотор, TiKV складиште редова и Coprocessor DAG деле овај слој, гарантујући потпуну конзистентност по бајтовима између писања и читања. Кључеви су увек релативни логички кључеви; префикс `x{keyspace}` се убацива или уклања искључиво у `kv/tikv`.

## Употреба

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Вредности редова користе компактне v2 оптерећења; NULL колоне забележавају само ID колоне.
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

  // Језгре растојања акумулирају у f32, као у TiKV-у.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Упоредив Datum: бит знака се инвертује; плавајући NaN се нормализује тако да се сортира изнад позитивне бесконачности.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Интерфејси

### Row Format v2

- `RowColumn`: ID колоне и компактно оптерећење; `None` означава NULL.
- `encode_row`: мали редови користе `u8`/`u16_le`; када ID колоне прескочи 255 или оптерећење прескочи 65535 бајтова, аутоматски прелази на формат великих редова `u32_le`.
- `encode_row_with_checksum_stream`: уписује нормализоване вредности колона у растућем редоследу ID-а колона у стриминг CRC32, додаје траилер од 5 или 9 бајтова и не алокује ниједан интермедијарни буфер у целом процесу.
- `RowV2`: након парсирања извршава бинарну претрагу према ID-у колоне; `get` и `is_null` не декодирају друге колоне. `verify_checksum_stream` поново израчунава контролну суму стриминг методом и поређује је са траилером.

### Упоредив Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: генеришу, респективно, упоредиво кодирање кључа и компактно кодирање вредности; `encode_key_li` кодира више вредности узастопно.
- Kodiranje uporedivih ključeva prvo normalizuje `-0.0` u `+0.0`, zatim normalizuje sve `NaN` (uključujući negativni NaN) u kanonski pozitivni `NaN`, a na kraju menja bit znaka; tako vrednost `NaN` je veća od pozitivne beskonačnosti i jednaka sama sebi. Kodiranje vrednosti čuva znak od `-0.0` i originalne NaN podatke, čime se obezbeđuje usklađivanje po bajtovima sa TiKV.
- Duljina u `COMPACT_BYTES` koristi TiKV zig-zag varint sa znakom, a ne varint bez znaka.

### Vektori

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` dimenzija praćena uzastopnim `f32_le` vrednostima; prazan vektor je `[0, 0, 0, 0]`.
- Konstrukcija i dekodiranje strogo odbacuju `NaN` i pozitivnu/negativnu beskonačnost.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: akumulacija u `f32`, kao u TiKV.
- `l2_norm`: akumulacija u `f64`, kao u pgvector.
- `cosine_distance`: vraća `NaN` za nulte vektore.

### Logički ključevi

- `encode_i64` / `decode_i64`: celobrojne vrednosti velikog kraja sa izmenjenim najstarijim bitom znaka.
- Ključ reda: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Ključ indeksa: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, kodiran kao `tail_len | 125 | 1 | 127 | u16_be(duljina) | handle`; kada je dužina 9 bajtova ili manje, TiKV može pogrešno da protumači kao staro kodiranje, pa se previše kratki handle odbacuju.
- `encode_scope_datum`: u Režimu A, `_scope_id` se kodira kao `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range` daje polumotavi interval za taj opseg, sa gornjom granicom `u64::MAX` kodiranom kao `[0x05]`.
- `encode_memcmp` / `decode_memcmp`: TiKV stringovi u memoriji za upoređivanje, grupisani u blokove od 8 bajtova, dopunjeni nulama, praćeni oznakom `0xFF - pad_bytes`.
