# anydb_frame

અનુકૂલી સંકોચન ફ્રેમો, જે રેકોર્ડ્સ, પેજો અને સ્પિલ ફાઇલો માટે CRC32 અખંડતા ચકાસણીઓ સાથે LZ4 એન્કોડિંગ પૂરું પાડે છે.

ટૂંકા પેલોડ અને સંકોચન-અયોગ્ય પેલોડને જેમના તેમ સંગ્રહિત કરવામાં આવે છે; ફ્રેમ ત્યારે જ ઉમેરવામાં આવે છે જ્યારે સંકોચનથી ખરેખર લાભ થાય. ફ્રેમ હેડરમાં મૂળ લંબાઈ અને IEEE CRC-32 નોંધાય છે. અનપૅક કરતી વખતે મેજિક નંબર, વર્ઝન, લંબાઈ અને ચેકસમ – તમામની ચકાસણી થાય છે, જેનાથી ટ્રંકેશન અને બગાડનો પતો લાગે છે. ડીકમ્પ્રેસ્ડ આઉટપુટ માટેની ડિફૉલ્ટ મહત્તમ મર્યાદા 64 MiB છે.

## ઉપયોગ

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

ઊંચી આવૃત્તિવાળા કૉલ્સ માટે, એક જ બફરનો પુનઃઉપયોગ કરો:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## ઇન્ટરફેસ

- `Frame::pack_adaptive`: ટૂંકા પેલોડ અને સંકોચન-અયોગ્ય પેલોડને જેમના તેમ પાછા આપવામાં આવે છે; ફ્રેમ મેજિક નંબરથી શરૂ થતા રૉ પેલોડને હંમેશાં ફ્રેમ કરવામાં આવે છે, જેથી બંને સ્વરૂપો વચ્ચે તફાવત કરી શકાય.
- `Frame::pack_adaptive_into`: કૉલરના બફરમાં લખે છે અને અલગ `scratch` દ્વારા સંકોચન બફરનો પુનઃઉપયોગ કરે છે; સમાન કદ ધરાવતા ડેટાને વારંવાર સંકોચતી વખતે, તે બફર ફરીથી શૂન્ય કરતું નથી.
- `Frame::unpack`: અફ્રેમ્ડ ઇનપુટને સીધું જ બોરો કરવામાં આવે છે; ફ્રેમ્ડ ઇનપુટને ડીકમ્પ્રેસ કરીને ઓન્ડ બાઇટ્સ તરીકે પાછું આપવામાં આવે છે.
