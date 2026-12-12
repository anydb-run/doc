# anydb_tuple

PostgreSQL મૂલ્યો અને TiKV 9 સ્ટોરેજ ફોર્મેટ વચ્ચેનું એન્કોડિંગ-ડિકોડિંગ સ્તર: Row Format v2, તુલના કરી શકાય તેવા Datum, `VectorFloat32` અને સાપેક્ષ લૉજિકલ કીઓ.

લોકલ એક્ઝિક્યુશન એન્જિન, TiKV રો સ્ટોરેજ અને Coprocessor DAG આ સ્તર વાપરે છે, જેથી લખાણ અને વાંચણ બાઇટ-દર-બાઇટ સુસંગત રહે. તમામ કીઓ સાપેક્ષ લૉજિકલ કીઓ છે; `x{keyspace}` પ્રીફિક્સ માત્ર `kv/tikv` દ્વારા જ ઉમેરવામાં અથવા હટાવવામાં આવે છે.

## ઉપયોગ

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // રો મૂલ્યો સંકુચિત v2 પેલોડનો ઉપયોગ કરે છે; NULL કૉલમ માટે માત્ર કૉલમ ID રેકોર્ડ કરવામાં આવે છે.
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

  // અંતર ન્યુક્લિયસ TiKV મુજબ f32 વડે સરવાળવામાં આવે છે.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // તુલના કરી શકાય તેવા Datum: સાઇન બિટ ઊલટાવવામાં આવે છે અને ફ્લોટિંગ-પોઇન્ટ NaNને નોર્મલાઇઝ કર્યા પછી તે ધન અનંતથી ઉપર જાય છે.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ઇન્ટરફેસ

### રો ફોર્મેટ v2

- `RowColumn`: એક કૉલમની કૉલમ ID અને સંકુચિત પેલોડ; `None`નો અર્થ NULL છે.
- `encode_row`: નાના રો માટે `u8`/`u16_le`નો ઉપયોગ કરે છે; કૉલમ ID 255થી વધુ અથવા પેલોડ 65535 બાઇટથી વધુ હોય ત્યારે સ્વચાલિત રીતે મોટા રો માટે `u32_le`માં સ્વિચ કરે છે.
- `encode_row_with_checksum_stream`: કૉલમ IDના આરોહી ક્રમ મુજબ નોર્મલાઇઝ કરેલા કૉલમ મૂલ્યોને સ્ટ્રીમિંગ CRC32માં લખે છે, ત્યારબાદ 5 અથવા 9 બાઇટનો ટેલ જોડે છે; આખી પ્રક્રિયા દરમિયાન કોઈ મધ્યવર્તી બફર ફાળવતું નથી.
- `RowV2`: પાર્સિંગ પછી કૉલમ ID અનુસાર બાઇનરી સર્ચ કરે છે; `get` અને `is_null` બંને અન્ય કૉલમોને ડીસીરિયલાઇઝ કરતા નથી; `verify_checksum_stream` સ્ટ્રીમિંગ રીતે ચેકસમ ફરી ગણે છે અને ટેલ સાથે તેની તુલના કરે છે.

### તુલના કરી શકાય તેવા Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: અનુક્રમે તુલના કરી શકાય તેવી કી એન્કોડિંગ અને સંકુચિત મૂલ્ય એન્કોડિંગ બનાવે છે; `encode_key_li` સતત અનેક મૂલ્યોને એન્કોડ કરે છે.
- તુલના કરી શકાય તેવી કી એન્કોડિંગ પહેલાં `-0.0`ને `+0.0`માં નોર્મલાઇઝ કરે છે, ત્યારબાદ તમામ `NaN` (ઋણ NaN સહિત)ને ધન સ્ટાન્ડર્ડ `NaN`માં નોર્મલાઇઝ કરે છે અને અંતે સાઇન બિટ ઊલટાવે છે; તેથી `NaN` ધન અનંતથી મોટું અને પોતાના જાત સાથે સમાન રહે છે. મૂલ્ય એન્કોડિંગ `-0.0`નું સાઇન અને મૂળ NaN પેલોડ જાળવી રાખે છે, જે TiKV સાથે બાઇટ-દર-બાઇટ સુસંગત છે.
- `COMPACT_BYTES`ની લંબાઈ માટે TiKVનું સાઇન્ડ zig-zag varint વાપરવામાં આવે છે, અનસાઇન્ડ varint નહીં.

### વેક્ટર

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ડાયમેન્શન સાથે સતત `f32_le`; ખાલી વેક્ટર `[0, 0, 0, 0]` છે.
- નિર્માણ અને ડિકોડિંગ દરમિયાન `NaN` તથા ધન અથવા ઋણ અનંતને કડકતાથી નકારવામાં આવે છે.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV મુજબ `f32` વડે સરવાળવામાં આવે છે.
- `l2_norm`: pgvector મુજબ `f64` વડે સરવાળામાં આવે છે.
- `cosine_distance`: શૂન્ય વેક્ટર માટે `NaN` પરત કરે છે.

### લૉજિકલ કીઓ

- `encode_i64` / `decode_i64`: સૌથી ઊંચી સાઇન બિટ ઊલટાવેલી બિગ-એન્ડિયન પૂર્ણાંક.
- રો કી: `b't' || encode_i64(table_id) || b"_r" || handle`.
- ઇન્ડેક્સ કી: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || કૉલમ મૂલ્યો || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(લંબાઈ) | handle`; લંબાઈ 9 બાઇટથી ઓછી હોય તો TiKV તેને ભૂલથી જૂની એન્કોડિંગ તરીકે વાંચી શકે છે, તેથી અતિ ટૂંકા handleને નકારવામાં આવે છે.
- `encode_scope_datum`: Mode Aનો `_scope_id` એન્કોડિંગ `[0x04, u64_be(scope_id)]` છે; `scope_range` / `scope_index_range` આ scopeનો અર્ધ-ખુલ્લો અંતરાળ આપે છે, અને `u64::MAX`ની ઉપરની સીમા `[0x05]` છે.
- `encode_memcmp` / `decode_memcmp`: TiKV મેમરીમાં તુલના કરી શકાય તેવી સ્ટ્રિંગ્સ; દરેક 8 બાઇટના સમૂહમાં શૂન્ય ભરીને `0xFF - પૂરક બાઇટ્સની સંખ્યા` માર્કર લખવામાં આવે છે.
