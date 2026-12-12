# anydb_tuple

PostgreSQL-ren balioen eta TiKV 9 biltegiratze-formatuaren arteko kodetu-deskodetu geruza: Row Format v2, alderagarriak diren Datum-ak, `VectorFloat32` eta logika-giltza erlatiboak.

Exekuzio-motor lokala, TiKV-ren ilara-biltegiratzea eta Coprocessor DAG-ak geruza hau partekatzen dute, idazketak eta irakurketak bytez byte koherenteak izan daitezen. Giltza guztiak logika-giltza erlatiboak dira, eta `x{keyspace}` prefijoa `kv/tikv`-k bakarrik sartzen edo kentzen du.

## Erabilera

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Ilararen balioek v2 zama trinkoa erabiltzen dute; NULL zutabek zutabearen IDa soilik erregistratzen dute.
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

  // Distantzia-nucleoek TiKV-k bezala f32 bidez metatzen dira.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Alderagarriak diren Datum-ak: zeinu-bita alderantzikatzen da, eta NaN flotatzaileak normalizatu ondoren infinitu positiboaren gainetik kokatzen dira.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfazeak

### Ilararen formatua v2

- `RowColumn`: zutabe baten zutabe-IDa eta zama trinkoa; `None`-k NULL adierazten du.
- `encode_row`: ilara txikietarako `u8`/`u16_le` erabiltzen ditu; zutabe-IDak 255etik gora bada edo zamak 65535 bytetik gora, automatikoki ilara handietarako `u32_le`-ra aldatzen da.
- `encode_row_with_checksum_stream`: zutabe-balio normalizatuak zutabe-IDaren goranzko ordenan CRC32 fluxu batera idazten ditu, 5 edo 9 byteko atal bat gehituz, eta ez du behin-behineko txandorik esleitzen prozesu osoan.
- `RowV2`: deskodetu ondoren, zutabe-IDaren arabera bilaketa binarioa egiten du; `get` eta `is_null`-k ez dute gainerako zutabeak desserializatzen; `verify_checksum_stream`-k checksum-a fluxu bidez berriz kalkulatzen eta amaierako atalarekin alderatzen du.

### Alderagarriak diren Datum-ak

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: hurrenez hurren, alderagarriak diren giltza-kodaketa eta balio-trinkoak sortzen dituzte; `encode_key_li`-k balio batzuk jarraian kodetzen ditu.
- Alderagarriak diren giltza-kodeketa lehenik `-0.0` balioa `+0.0` baliora normalizatzen du, gero `NaN` guztiak (NaN negatiboak barne) NaN estandar positibora normalizatzen ditu, eta azkenik zeinu-bita alderantzikatzen du; beraz, `NaN`-ak infinitu positiboa baino handiagoak dira eta beren berdinak dira. Balio-kodeketa `-0.0`-ren zeinua eta jatorrizko NaN zama gordetzen ditu, TiKV-rekin bytez byte bat etor dadin.
- `COMPACT_BYTES`-ren luzera TiKV-ren zig-zag varint sinatua erabiltzen du, ez varint sinatu gabea.

### Bektoreak

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` dimentsio bat eta `f32_le` jarraituak; bektore hutsa `[0, 0, 0, 0]` da.
- Egitura sortzeak eta deskodetzeak gogor baztertzen dituzte `NaN`-ak eta infinitu positiboa edo negatiboa.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV-k bezala, `f32` bidez metatzen dira.
- `l2_norm`: pgvector-k bezala, `f64` bidez metatzen da.
- `cosine_distance`: bektore zero baterako `NaN` itzultzen du.

### Logika-giltzak

- `encode_i64` / `decode_i64`: bitu goreneko zeinua alderantzikatutako mutur handiko zenbaki osoak.
- Ilararen giltza: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indizearen giltza: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || zutabe-balioak || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`; `tail_len | 125 | 1 | 127 | u16_be(luzera) | handle`; luzera 9 byte baino gutxiago bada, TiKV-k kodeatze zahar gisa oker interpretatuko luke; beraz, handle-rik laburregiak baztertzen dira.
- `encode_scope_datum`: A moduko `_scope_id`-a `[0x04, u64_be(scope_id)]` gisa kodetzen da; `scope_range` / `scope_index_range`-ek scope horren tartea irekia ematen du, eta `u64::MAX`-en goiko muga `[0x05]` da.
- `encode_memcmp` / `decode_memcmp`: TiKV-ren memorian alderagarriak diren kateak; 8 byteko multzoetan prozesatzen dira, zeroz betetzen dira eta `0xFF - betetze-byte kopurua` markatzen dute.
