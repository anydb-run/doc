# anydb_tuple

PostgreSQL મૂલ્યો અને TiKV 9 સ્ટોરેજ ફોર્મેટ (રો ફોર્મેટ v2, Comparable Datum, `VectorFloat32` તથા સાપેક્ષ લૉજિકલ કી) વચ્ચેનું એન્કોડિંગ/ડિકોડિંગ સ્તર.

લોકલ એક્ઝિક્યુશન એન્જિન, TiKV રો સ્ટોરેજ અને Coprocessor DAG તમામ આ સ્તરનો સામાન્ય ઉપયોગ કરે છે, જેથી લખાણ અને વાંચન વચ્ચે બાઇટ-સ્તરીય સુસંગતતા સુનિશ્ચિત થાય છે. કી હંમેશાં સાપેક્ષ લૉજિકલ કી હોય છે; `x{keyspace}` પ્રીફિક્સ માત્ર `kv/tikv` દ્વારા જ ઉમેરવામાં અથવા હટાવવામાં આવે છે.

## ઉપયોગ

```rust
use anydb_tuple::{KeyDatum, RowColumn, RowV2, VectorFloat32Ref, encode_key, encode_row};

fn main() -> Result<(), anydb_tuple::Error> {
  // રો મૂલ્યો સંકુચિત v2 પેલોડનો ઉપયોગ કરે છે; NULL કૉલમ માત્ર કૉલમ ID રેકોર્ડ કરે છે.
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

  // અંતર કોર f32 વડે સંચિત કરવામાં આવે છે, TiKV સાથે સુસંગત છે.
  let left = VectorFloat32Ref::from_f32(&[1.0, 2.0])?;
  let right = VectorFloat32Ref::from_f32(&[4.0, 6.0])?;
  assert_eq!(left.l2_distance(right)?, 5.0);

  // Comparable Datum: સાઈન બિટ ઇનવર્ટ થાય છે; ફ્લોટિંગ-પોઇન્ટ NaN ને પોઝિટિવ ઇન્ફિનિટી પાસે રેન્ક કરવા માટે નોર્મલાઈઝ કરવામાં આવે છે।
  let mut key = Vec::new();
  encode_key(&KeyDatum::Int(-1), &mut key)?;
  assert_eq!(key, vec![0x03, 0x7F, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]);
  Ok(())
}
```

## ઇન્ટરફેસ

### Row Format v2

- `RowColumn`: કૉલમનું ID અને કંપેક્ટ પેલોડ; `None` એ NULL દર્શાવે છે।
- `encode_row`: નાની રોઆ્સ માટે `u8`/`u16_le` વાપરવામાં આવે છે; જ્યારે કૉલમ ID 255 થી વધુ અથવા પેલોડ 65535 બાઇટથી વધુ હોય ત્યારે, આટોમેટિકલી બિગ રો ફોર્મેટ `u32_le` પર સ્વિચ કરવામાં આવે છે।
- `encode_row_with_checksum_stream`: કૉલમ ID ના અસ્કંદ ક્રમમાં નોર્મલાઈઝ્ડ કૉલમ વેલ્યુઝને સ્ટ્રીમિંગ CRC32 માં લખે છે, 5 અથવા 9 બાઇટનું ટેલ ઉમેરે છે, આખી પ્રક્રિયા દરમિયાન કોઈ મિડલ બફર અલોકેટ થતું નથી।
- `RowV2`: પાર્સ કર્યા પછી કૉલમ ID પ્રમાણે બાઇનરી સર્ચ કરવામાં આવે છે; `get` અને `is_null` અન્ય કૉલમ્સની ડીસિરીયલાઇઝેશન કરતા નથી। `verify_checksum_stream` સ્ટ્રીમિંગ માઈમ ચેકસમ ફરીથી ગણે છે અને તેની ટેલ ચેકસમ સાથે સરખામણી કરે છે।

### Comparable Datum

- `KeyDatum`: `Null`, `Bytea`, `Int`, `Uint`, `Float`, `Decimal`, `Duration`, `Json`, `Vector`, `Min`, `Max`.
- `encode_key` / `encode_value`: અનુક્રમે કંપેરેબલ કી એન્કોડિંગ અને કંપેક્ટ વેલ્યુ એન્કોડિંગ બનાવે છે; `encode_key_li` એ ક્રમિક રીતે અનેક વેલ્યુઝનું એન્કોડિંગ કરી શકે છે।
- કંપેરેબલ કી એન્કોડિંગ પહેલાં `-0.0` ને `+0.0` તરફ નોર્મલાઈઝ કરે છે, ત્યારબાદ બધા `NaN` (નેગેટિવ NaN સહિત)ને સ્ટાન્ડર્ડ પોઝિટિવ `NaN` તરફ નોર્મલાઈઝ કરે છે, અને છેલ્લે સાઈન બિટ ઇનવર્ટ કરે છે; તેથી `NaN` પોઝિટિવ ઇન્ફિનિટી થી મોટું છે અને પોતાનાથી સમાન છે। વેલ્યુ એન્કોડિંગ `-0.0` નું સાઈન અને ઓરિજિનલ NaN પેલોડ જાળવે છે, જેથી TiKV સાથે બાઇટ-બાય-બાઇટ સુસંગતતા ખાતરી કરવામાં આવે છે।
- `COMPACT_BYTES` માં લેન્થ TiKV ના સાઈન્ડ ઝિગઝેગ વેરિએબલ-લેન્થ ઇન્ટિજર વાપરે છે, અનસાઈન્ડ વેરિએબલ-લેન્થ ઇન્ટિજર નહીં।

### વેક્ટર

- `VectorFloat32` / `VectorFloat32Ref`: `u32_le` ડાયમેન્શન પછી ક્રમિક `f32_le` વેલ્યુઝથી બને છે; ખાલી વેક્ટર `[0, 0, 0, 0]` છે।
- કન્સ્ટ્રક્ટિંગ અને ડીકોડિંગ દરમિયાન `NaN` અને પોઝિટિવ/નેગેટિવ ઇન્ફિનિટી ને કડકતાથી રિજેક્ટ કરવામાં આવે છે।
- `l1_distance`, `l2_distance`, `inner_product`, `negative_inner_product`: TiKV સાથે સુસંગત રીતે, `f32` અકમ્યુલેશન વાપરે છે।
- `l2_norm`: pgvector સાથે સુસંગત રીતે, `f64` અકમ્યુલેશન વાપરે છે।
- `cosine_distance`: ઝેરો વેક્ટર માટે `NaN` રિટર્ન કરે છે।

### લોજિકલ કી

- `encode_i64` / `decode_i64`: બિગ-એન્ડિયન ઇન્ટિજર, અને MSB (સાઈન બિટ) ઇનવર્ટ થાય છે।
- રો કી: `b't' || encode_i64(table_id) || b"_r" || handle`.
- ઇન્ડેક્સ કી: `b't' || encode_i64(table_id) || b"_i" || encode_i64(index_id) || column_values || [handle]`.
- `encode_common_handle_index_value`: `IndexValueForClusteredIndexVersion1`, જેનું એન્કોડિંગ `tail_len | 125 | 1 | 127 | u16_be(length) | handle` છે; જ્યારે લંબાઈ 9 બાઇટ અથવા તેથી ઓછી હોય, ત્યારે TiKV તેને જૂના સંસ્કરણના એન્કોડિંગ તરીકે ભૂલભર્યા રીતે વાંચી શકે, તેથી ખૂબ ટૂંકા હેન્ડલ નકારવામાં આવે છે.
- `encode_memcmp` / `decode_memcmp`: TiKV મેમરીમાં તુલના કરી શકાય તેવા સ્ટ્રિંગ, 8 બાઇટના ખંડોમાં વહેંચાય છે, ઓછા ભાગને શૂન્યથી ભરવામાં આવે છે, તેના પછી `0xFF - pad_bytes` માર્કર જોડાય છે.
