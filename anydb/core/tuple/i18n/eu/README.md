# anydb_tuple

PostgreSQL-ren balioak eta TiKV 9ren biltegiratze-formatua (lerro-formatu v2, Comparable Datum, `VectorFloat32` eta logika-klabe erlatiboak) arteko kodetze-/deskodetze-geruza.

Exekuzio-motor lokala, TiKVren lerro-biltegiratzea eta Coprocessor DAGak geruza hau partekatzen dute, idazketa eta irakurketa arteko byte-mailako koherentzia bermatzeko. Klabeak beti logika-klabe erlatiboak dira; `x{keyspace}` aurrizkia `kv/tikv` moduluk baino ez du sartzen edo kentzen.

## Erabilera

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // Lerro-balioek v2 zama erabilgarri trinkoa erabiltzen dute; NULL zutabeek zutabearen IDa baino ez dute erregistratzen.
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

  // Distantziak f32 bidez metatzen dira, TiKVrekin bat etorriz.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: zeinu-bit alderantzikatzen da; flotatzaile NaNak infinitu positiboaren gaineko ordenatzeko normalizatzen dira.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## Interfazeak

### 2. bertsioko Errenkada Formatua

- `RowColumn`: zutabearen IDa eta zama erabilgarri trinkoa; `None` balioak NULL adierazten du.
- `encode_row`: lerro txikiek `u8`/`u16_le` erabiltzen dute; zutabearen IDak 255etik gorakoa bada edo zama erabilgarriak 65535 byte baino gehiago baditu, automatikoki lerro handien `u32_le` formatura aldatzen da.
- `encode_row_with_checksum_stream`: zutabe-balio normalizatuak zutabe-IDaren goranzko ordenan CRC32 fluxu batera idazten ditu, 5 edo 9 byteko atala gehituz, eta ez du behin-behineko buferrik esleitzen prozesu osoan.
- `RowV2`: deskodetu ondoren, zutabe-IDen arabera bilaketa binarioa egiten du; `get` eta `is_null` ez dute gainerako zutabeak deskodetzen. `verify_checksum_stream` funtzioak egiaztapen-batura fluxu bidez berrkalkulatzen du, eta amaierako egiaztapen-baturarekin alderatzen du.

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: ordenagarriko klabe-kodetzeak eta balio-kodetze trinkoak sortzen dituzte, hurrenez hurren; `encode_key_li` funtzioak balio batzuk jarraian kodetu ditzake.
- Klabe ordenagarrien kodetzeak lehenik `-0.0` balioa `+0.0` baliora normalizatzen du, ondoren `NaN` guztiak (NaN negatiboak barne) `NaN` positibo estandar batera normalizatzen ditu, eta azkenik zeinu-bit alderantzikatzen du; beraz, `NaN` balioak infinitu positiboa baino handiagoa da eta bere berarekin berdina. Balioen kodetzeak, berriz, `-0.0` balioaren zeinua eta jatorrizko NaN zama erabilgarria gordetzen ditu, TiKVrekin bytez byteko koherentzia bermatzeko.
- `COMPACT_BYTES` barruko luzerak TiKVren zenbaki oso aldizkako zeinudunak erabiltzen ditu zig-zag kodetzea, ez zenbaki oso aldizkako zeinurik gabekoak.

### Bektoreak

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` dimentsio batek osatzen du, eta haren ondoren `f32_le` balio jarraituak datoz; bektore hutsa `[0, 0, 0, 0]` da.
- Egiturazioan eta deskodetzean, `NaN` balioak eta infinitu positiboak edo negatiboak erabat baztertzen dira.
- `l1_distance`, `l2_distance`, `inner_product` eta `negative_inner_product`: TiKVrekin bat etorriz, `f32` bidez metatzen dira.
- `l2_norm`: pgvectorrekin bat etorriz, `f64` bidez metatzen da.
- `cosine_distance`: bektore zero bati `NaN` itzultzen dio.

### Klabe logikoak

- `encode_i64` / `decode_i64`: big-endian zenbaki osoak dira, eta bit eraginkorren handiena den zeinu-bit alderantzikatuta dago.
- Errenkada-klabea: `b't' || encode_i64(table_id) || b"_r" || handle`.
- Indize-klabea: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1` da, eta honela kodetzen da: `tail_len | 125 | 1 | 127 | u16_be(length) | handle`; luzera 9 bytekoa edo txikiagoa denean, TiKVk Zaharreko kodetze gisa interpretatu lezake; beraz, laburregien handleak baztertzen dira.
- `encode_memcmp` / `decode_memcmp`: TiKVren memoria-konparagarriko kateak dira; 8 byteko bloketan banatzen dira, falta diren byteak zeroz betez, eta ondoren `0xFF - pad_bytes` markatzailea gehitzen da.
