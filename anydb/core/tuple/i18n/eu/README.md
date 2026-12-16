# anydb_tuple

PostgreSQL-ren balioen eta TiKV 9 biltegiratze-formatuaren arteko kodetze/deskodetze geruza: 2. bertsioko Errenkada Formatua, alderatzeko Datum-a, `VectorFloat32` eta erlatibo logikoak.

Exekuzio-motor lokala, TiKV-ren errenkada-biltegiratzea eta Coprocessor DAG geruza hau partekatzen dute, idazketen eta irakurketen arteko bytez-byteko koherentzia bermatuz. Giltzak beti erlatibo logikoak dira; `x{keyspace}` aurrizkia `kv/tikv`-k bakarrik txertatzen edo kentzen du.

## Erabilera

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Errenkadako balioek 2. bertsioko karga erabilgarri trinkoak erabiltzen dituzte; NULL zutabeek zutabearen IDa soilik gordetzen dute.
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

  // Distantzia-kernela f32-tan metatzen da, TiKV-n bezala.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Alderatzeko Datum-a: zeinu-bit-a alderantzikatzen da; flotagaitzeko NaN-a infinitu positiboaren gainetik ordenatzeko normalizatzen da.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfazeak

### 2. bertsioko Errenkada Formatua

- `RowColumn`: zutabe baten IDa eta karga erabilgarri trinkoa; `None`-k NULL adierazten du.
- `encode_row`: errenkada txikiek `u8`/`u16_le` erabiltzen dute; zutabe-ID bat 255etik gorakoa denean edo karga erabilgarria 65535 byte-tik gorakoa denean, automatikoki errenkada handietarako `u32_le`-ra aldatzen da.
- `encode_row_with_checksum_stream`: zutabe-balio normalizatuak zutabe-IDaren arabera goranzko ordenan idazten ditu CRC32 korronte batean, 5 edo 9 byteko azpibloke bat gehitzen du, eta ez du behin-behineko buferrik esleitzen prozesu osoan.
- `RowV2`: analizatu ondoren, zutabe-IDaren arabera bilaketa binarioa egiten du; `get` eta `is_null` funtzioek ez dituzte beste zutabe batzuk deskodetzen. `verify_checksum_stream`-k checksum-a korronte baten berriz kalkulatzen du eta azpiblokearekin alderatzen du.

### Alderatzeko Datum-a

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: hurrenez hurren, alderatzeko giltza-kodetzea eta balio trinkoaren kodetzea sortzen dituzte; `encode_key_li`-k hainbat balio jarraian kodetzen ditu.
- Kabe konparagarrien kodetzeak lehenik `-0.0` balioa `+0.0` baliora normalizatzen du, ondoren `NaN` guztiak (NaN negatiboak barne) `NaN` positibo kanonikora normalizatzen ditu, eta azkenik zeinu-bit-a alderantzikatzen du; horregatik, `NaN` balioa infinitu positiboa baino handiagoa da eta bere buruaren berdina. Balioen kodetzeak `-0.0` balioaren zeinua eta jatorrizko NaN payload-a gordetzen ditu, TiKV-rekin bytez-byteko koherentzia bermatuz.
- `COMPACT_BYTES`-eko luzerak TiKV-ren zig-zag varint sinatua erabiltzen du, ez varint sinatu gabea.

### Bektoreak

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` dimentsioa, eta haren ondoren `f32_le` balio jarraituak; bektore hutsa `[0, 0, 0, 0]` da.
- Konstruktzioak eta deskodetzeak gogor baztertzen dituzte `NaN` eta infinitu positiboa/negatiboa.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: `f32`-an metatzen dira, TiKV-n bezala.
- `l2_norm`: `f64`-an metatzen da, pgvector-en bezala.
- `cosine_distance`: `NaN` itzultzen du bektore zeroentzat.

### Klabe logikoak

- `encode_i64` / `decode_i64`: endi handiko zenbaki osoak, zeinu-bitik garrantzitsuena alderantzikatuta.
- Errenkada-klabea: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indize-klabea: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, honela kodetuta: `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; luzera 9 byte edo txikiagoa denean, TiKV-k baliteke ohiko kodetze gisa irakurtzea, eta, beraz, gehiegizko laburreko handle-ak baztertzen dira.
- `encode_scope_datum`: A moduan, `_scope_id` honela kodetzen da: `[0x04, u64_be(scope_id)]`; `scope_range` / `scope_index_range`-ek eskopetarako tartea ireki-eskuinekoa ematen du, eta goiko muga `u64::MAX` balioarekin `[0x05]` gisa kodetzen da.
- `encode_memcmp` / `decode_memcmp`: TiKV-ren memoria barruko kate konparagarriak, 8 byteko blokeetan multzokatuta, zeroz beteta, eta `0xFF - pad_bytes` markatzaile baten ondoren.
