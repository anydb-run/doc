# anydb_tuple

PostgreSQL મૂલ્યો અને TiKV 9 સ્ટોરેજ ફોર્મેટ વચ્ચેનું એન્કોડિંગ/ડિકોડિંગ સ્તર: Row Format v2, સરખામણીયોગ્ય Datum, `VectorFloat32` અને સાપેક્ષ તાર્કિક કીઓ.

સ્થાનિક એક્ઝિક્યુશન એન્જિન, TiKV રો સ્ટોરેજ અને Coprocessor DAG તમામ આ સ્તર શેર કરે છે, જે લખાણ અને વાંચન વચ્ચે બાઇટ-દર-બાઇટ સુસંગતતા સુનિશ્ચિત કરે છે. કીઓ હંમેશાં સાપેક્ષ તાર્કિક કીઓ હોય છે; `x{keyspace}` પ્રીફિક્સ માત્ર `kv/tikv` દ્વારા જ ઉમેરવામાં અથવા દૂર કરવામાં આવે છે.

## ઉપયોગ

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // રો મૂલ્યો કોમ્પેક્ટ v2 પેલોડનો ઉપયોગ કરે છે; NULL કૉલમો માત્ર કૉલમ ID રેકોર્ડ કરે છે.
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

  // TiKVની જેમ, ડિસ્ટન્સ કર્નેલો f32માં સંચિત થાય છે.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // સરખામણીયોગ્ય Datum: સાઇન બિટ ઊલટાવવામાં આવે છે; ફ્લોટિંગ-પોઇન્ટ NaNને ધન અનંતથી ઉપર સોર્ટ કરવા માટે સામાન્યીકૃત કરવામાં આવે છે.
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ઇન્ટરફેસ

### Row Format v2

- `RowColumn`: કૉલમની ID અને કોમ્પેક્ટ પેલોડ; `None` NULL દર્શાવે છે.
- `encode_row`: નાનાં રો `u8`/`u16_le`નો ઉપયોગ કરે છે; જ્યારે કૉલમ ID 255થી વધુ હોય અથવા પેલોડ 65535 બાઇટથી વધુ હોય, ત્યારે તે સ્વચાલિત રીતે મોટા-રો `u32_le`માં સ્વિચ થાય છે.
- `encode_row_with_checksum_stream`: સામાન્યીકૃત કૉલમ મૂલ્યોને વર્ધમાન કૉલમ-ID ક્રમમાં સ્ટ્રીમિંગ CRC32માં લખે છે, 5-બાઇટ અથવા 9-બાઇટ ટ્રેઇલર ઉમેરે છે અને સમગ્ર પ્રક્રિયા દરમિયાન કોઈ મધ્યવર્તી બફર ફાળવતું નથી.
- `RowV2`: પાર્સિંગ પછી કૉલમ-ID અનુસાર બાઇનરી સર્ચ કરે છે; `get` અને `is_null` અન્ય કૉલમોને ડીસિરિયલાઇઝ કરતા નથી. `verify_checksum_stream` સ્ટ્રીમિંગ રીતે ચેકસમ ફરીથી ગણે છે અને તેની તુલના ટ્રેઇલર સાથે કરે છે.

### સરખામણીયોગ્ય Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: અનુક્રમે સરખામણીયોગ્ય કી એન્કોડિંગ અને કોમ્પેક્ટ મૂલ્ય એન્કોડિંગ ઉત્પન્ન કરે છે; `encode_key_li` અનેક મૂલ્યોને સળંગ એન્કોડ કરે છે.
- કોમ્પેરેબલ કી એન્કોડિંગ સૌ પ્રથમ `-0.0` ને `+0.0` માં નોર્મલાઈઝ કરે છે, પછી તમામ `NaN` (નકારાત્મક NaN સહિત) ને કેનોનિકલ ધન `NaN` માં નોર્મલાઈઝ કરે છે, અને અંતે સાઈન બિટ ઊલટું કરે છે; તેથી `NaN` ધન અનંતથી મોટું અને પોતે પોતાની સાથે સમાન તુલનામાં આવે છે. વેલ્યૂ એન્કોડિંગ `-0.0` નો સાઈન અને મૂળભૂત NaN પેલોડ જાળવે છે, જેથી TiKV સાથે બાઈટ-બાય-બાઈટ સુસંગતતા સુનિશ્ચિત થાય છે.
- `COMPACT_BYTES` માં લંબાઈ TiKV ના સાઈન્ડ ઝિગ-ઝેગ વેરિન્ટનો ઉપયોગ કરે છે, અસાઈન્ડ વેરિન્ટ નહીં.

### વેક્ટર

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ડિમેન્શન બાદ સંતત `f32_le` મૂલ્યો; ખાલી વેક્ટર `[0, 0, 0, 0]` છે.
- કન્સ્ટ્રકશન અને ડિકોડિંગમાં `NaN` અને ધન/નકારાત્મક અનંતને કડકપણે રજેક્ટ કરવામાં આવે છે.
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: `f32` માં એક્રિયુલેટ થાય છે, TiKV માં થાય તે માફક.
- `l2_norm`: `f64` માં એક્રિયુલેટ થાય છે, pgvector માં થાય તે માફક.
- `cosine_distance`: શૂન્ય વેક્ટર માટે `NaN` રિટર્ન કરે છે.

### લોજિકલ કી

- `encode_i64` / `decode_i64`: બિગ-એન્ડિયાન ઇન્ટીજર, જેમાં સૌથી મહત્ત્વનો સાઈન બિટ ઊલટો થયેલો હોય.
- રો કી: `b't' || encode_i64(table_id) || b"_r" || handle`.
- ઇન્ડેક્સ કી: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, `tail_len | 125 | 1 | 127 | u16_be(length) | handle` તરીકે એન્કોડ કરવામાં આવે છે; જ્યારે લંબાઈ 9 બાઈટ અથવા ઓછી હોય ત્યારે TiKV તેને લેગસી એન્કોડિંગ તરીકે ખોટી રીતે વાંચી શકે છે, તેથી અત્યંત ટૂંકા હેન્ડલ્સને રજેક્ટ કરવામાં આવે છે.
- `encode_scope_datum`: મોડ A માં, `_scope_id` ને `[0x04, u64_be(scope_id)]` તરીકે એન્કોડ કરવામાં આવે છે; `scope_range` / `scope_index_range` તે સ્કોપ માટે અર્ધ-ખુલ્લો અંતરાલ આપે છે, જ્યાં ઉપરની સીમા `u64::MAX` ને `[0x05]` તરીકે એન્કોડ કરવામાં આવે છે.
- `encode_memcmp` / `decode_memcmp`: TiKV ઇન-મેમરી કોમ્પેરેબલ સ્ટ્રિંગ્સ, 8-બાઈટ બ્લોક્સમાં ગ્રુપ કરેલા, શૂન્ય-પેડેડ, અને પછી `0xFF - pad_bytes` માર્કર હોય છે.
