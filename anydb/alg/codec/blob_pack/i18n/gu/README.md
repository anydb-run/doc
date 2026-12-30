# blob_pack

વિશાળ સંખ્યામાં નાની ફાઇલોના ઑબ્જેક્ટ સ્ટોરેજ અને કી-વેલ્યુ લૉગ માટેની અપરિવર્તનીય પૅકેજ્ડ વોલ્યુમ લાઇબ્રેરી, સંપૂર્ણપણે સુરક્ષિત Rust અમલીકરણ અને `no_std` સમર્થન. [ptr_mph](https://crates.io/crates/ptr_mph) અને [eliasfano](https://crates.io/crates/eliasfano) ના સંયોજનથી સંકુચિત ટ્રેઇલર ઇન્ડેક્સ રચાય છે, અને ડબલ CRC32C દ્વારા એકવારના રેન્જ-રીડની અખંડિતતા અને શૂન્ય ગેરસાચા પોઝિટિવની ખાતરી થાય છે.

હજારો નાની ફાઇલોને એલાઇનમેન્ટ બાઉન્ડ્રી અનુસાર મિલાવીને રીડ-ઓનલી પૅકેજ્ડ વોલ્યુમ બનાવે છે, જેનાથી અંતર્ગત ફાઇલ સિસ્ટમના વિશાળ inode ખર્ચ દૂર થાય છે; સાથે જ સંપૂર્ણપણે સ્ટેટલેસ સ્પેસ-એમ્પ્લિફિકેશન રિસાયક્લિંગ વોલ્યુમ પ્લાનર પણ પૂરો પાડે છે.

## સુવિધાઓ

- એલાઇન્ડ એપેન્ડ રાઇટિંગ: `PackBuilder` 64 બાઇટથી 64 KiB સુધીના 2ના ઘાતવાળા એલાઇનમેન્ટને સપોર્ટ કરે છે, દરેક એન્ટ્રીને ક્રમાંક, લંબાઈ અને CRC32C ચેકસમ હેડર સાથે વ્યક્તિશું પૅક કરે છે
- સંકુચિત ટ્રેઇલર ઇન્ડેક્સ: [ptr_mph](https://crates.io/crates/ptr_mph) નું મિનિમમ પર્ફેક્ટ હેશિંગ અને [eliasfano](https://crates.io/crates/eliasfano) નું મોનોટોનિક ઓફસેટ એન્કોડિંગ ફરીથી વાપરે છે, 48 બાઇટના `PackTrailer` સાથે ડબલ સ્લાઇસિંગ-બાય-8 CRC32C ચેકસમ મૂકે છે
- એકવારના રેન્જ-રીડમાં શૂન્ય ગેરસાચા પોઝિટિવ: `PackIndexRef::locate` અને વેક્ટરાઇઝ્ડ બેચ ઇન્ટરફેસ `locate_batch` સ્થિર સમયમાં ઉમેદવાર રેન્જ-રીડ ઇન્ટરવલ આપે છે; `decode_needle_record` ક્રમાંક, લંબાઈ અને CRC32Cની કડક ચકાસણી કરે છે, તેથી અસ્તિત્વમાં ન હોય તેવી કી માટે કોઈ જાળ પોઝિટિવ પરિણામ મળતું નથી
- ઝીરો-કોપી પૂર્ણ વોલ્યુમ દૃષ્ટિ: `PackView` ક્રમાંક મુજબ વાંચવાની ક્ષમતા અને ક્રમિક ચકાસણી ઇટરેટર પૂરું પાડે છે
- નિશ્ચિત રિસાયક્લિંગ પ્લાનિંગ: `CompactionPicker` ઇવોલ્વેબલતા દરના ઊંચાઈ ક્રમ, રિસાયકલ કરી શકાય તેવા બાઇટના ઘટાડાના ક્રમ અને વોલ્યુમ નંબરના ઊંચાઈ ક્રમ મુજબ IO બજેટની અંદર વોલ્યુમ પસંદ કરે છે
- શૂન્ય `unsafe` અમલીકરણ, `no_std` સાથે `alloc` નો સમેલ સમર્થન

## ઉપયોગનું દૃષ્ટાંત

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 બાઇટ એલાઇનમેન્ટ મુજબ નાના ઑબ્જેક્ટ્સને પૅક કરો.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // મેમરીમાં ઝીરો-કોપી પૂર્ણ વોલ્યુમ દૃષ્ટિથી ક્વેરી કરો.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // ટ્રેઇલર બ્લોક અને ઇન્ડેક્સના આધારે રિમોટ એકવારના રેન્જ-રીડનું અનુકરણ કરો.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // રિસાયક્લિંગ અને કમ્પેક્શન માટેના પૅકેજ્ડ વોલ્યુમને નિશ્ચિત રીતે પસંદ કરો.
  let stat_li = [
    PackStat {
      pack_id: 1,
      total_bytes: 1000,
      live_bytes: 900,
    },
    PackStat {
      pack_id: 2,
      total_bytes: 1000,
      live_bytes: 200,
    },
    PackStat {
      pack_id: 3,
      total_bytes: 1000,
      live_bytes: 400,
    },
  ];
  let pick_li = CompactionPicker::pick(
    &stat_li,
    CompactionPolicy {
      min_live_ratio_bps: 5_000,
      min_reclaim_bytes: 500,
      max_batch_bytes: 2_000,
    },
  );
  assert_eq!(pick_li, vec![2, 3]);
  println!("pack_bytes={} entries={} pick_li={pick_li:?}", raw.len(), view.index().len());
}
```

## ઇન્ટરફેસ વર્ણન

- `PackBuilder`: નાના ઑબ્જેક્ટ્સ એપેન્ડ કરે છે અને મુખ્ય ડેટા, ટ્રેઇલર ઇન્ડેક્સ તથા ટ્રેઇલર બ્લોક ધરાવતી અપરિવર્તનીય બાઇટ સિક્વન્સ બનાવે છે
- `PackTrailer`: 48 બાઇટનું નિશ્ચિત ટ્રેઇલર બ્લોક એન્કોડ-ડિકોડ કરે છે; મેજિક નંબર, વર્ઝન, રિઝર્વ્ડ બિટ્સ, એલાઇનમેન્ટ અને CRC32Cની ચકાસણી કરે છે
- `PackIndexRef`: માત્ર ટ્રેઇલર બ્લોક અને ટ્રેઇલર ઇન્ડેક્સને બોરો કરતું ઝીરો-કોપી દૃષ્ટિ; `locate` અને `span_at_phys` પૂરા પાડે છે
- `PackView` અને `PackIter`: સંપૂર્ણ પૅકેજ્ડ વોલ્યુમનું ઝીરો-કોપી દૃષ્ટિ અને ક્રમિક ચકાસણી ઇટરેટર
- `decode_needle_record`: રિમોટ રેન્જ-રીડ દ્વારા પાછા મળેલા એક રેકોર્ડના ક્રમાંક, લંબાઈ અને CRC32Cની ચકાસણી કરે છે
- `CompactionPicker`, `CompactionPolicy` અને `PackStat`: સ્ટેટલેસ રિસાયક્લિંગ વોલ્યુમ પ્લાનર
- `Error`: બિલ્ડિંગ, પાર્સિંગ અને ચકાસણી ત્રુટિઓનું એન્યુમરેશન; `Display` અને `core::error::Error` ની અમલીકરણ
