# vacuum_filter

ડાઇનમિક વેક્યુમ ફિલ્ટર, ઉચ્ચ-લોડ લેખન, ક્વેરી અને નિષ્ક્રિયતા સમર્થિત, `no_std` અને પોર્ટેબલ વેક્ટરિઝેશન સ્કેનો માટે.

Wang & Zhou (VLDB) ના Alternate Range એડ્રેસિંગ અને સિમેટ્રિક ઇન્વોલ્યુટિવ મેપિંગ પર આધારિત, લોકાલિટી જાળવતાં ઉચ્ચ સ્લોટ ઉપયોગકારતા સમર્થિત. એવિક્શન ચેઇન મર્યાદા પાર પડે ત્યારે વ્યસ્ત ક્રમે બધી રિપ્લેસમેન્ટ્સ રિવર્ટ કરી `Error::Full` પરત કરે છે, જેથી લખેલી કીઓ ગુમાવાતી નથી.

`Vf8` અને `Vf16` અલગ ફિંગરપ્રિન્ટ પહોળાઈ પ્રદાન કરે છે, બંનેમાં શૂન્ય `unsafe` વેક્ટર બકેટ મેચિંગ કોર ઇનબિલ્ટ છે; `no_std` સેટિંગમાં ટાર્ગેટ પ્લેટફોર્મ બેઝલાઇન બેકેન્ડ આપોઆપ વાપરવામાં આવે છે.

${ ./bench.md }

## ઉપયોગ

```rust
use vacuum_filter::{Error, Vf8, Vf16};

fn main() -> Result<(), Error> {
  let mut vf8 = Vf8::with_capacity(1_024);
  for key in [b"alpha".as_slice(), b"beta", b"gamma", b"delta"] {
    vf8.insert_key(key)?;
  }
  assert!(vf8.contains_key(b"beta"));
  assert!(!vf8.contains_key(b"epsilon"));

  // એક કી ડિલીટ કરો, બાકીની લખેલી કીઓ રીચેબલ રહે છે.
  assert!(vf8.delete_key(b"beta"));
  assert!(!vf8.contains_key(b"beta"));
  assert!(vf8.contains_key(b"alpha"));

  // બેચ ક્વેરી પ્રિ-હેશ કરેલિ નિબ્બેહો રિયુઝ કરે છે અને ઇન્ટરલિવેડ વેક્ટર મેચિંગ વાપરે છે.
  let probe_li = [
    ihash::hash64(b"alpha"),
    ihash::hash64(b"gamma"),
    ihash::hash64(b"epsilon"),
  ];
  let mut out = [false; 3];
  vf8.contains_batch(&probe_li, &mut out);
  assert_eq!(out, [true, true, false]);

  // Vf16 ફોલ્સ પોઝિટિવ દર ઘટાડે છે, ઇન્ટરફેસ Vf8 સાથે સિમેટ્રિક રહે છે.
  let mut vf16 = Vf16::with_capacity(1_024);
  let h = ihash::hash64(b"omega");
  vf16.insert_hash(h)?;
  assert!(vf16.contains_hash(h));

  println!(
    "vf8 len={} load={:.4} bytes={}, vf16 len={} bytes={}",
    vf8.len(),
    vf8.load_factor(),
    vf8.bytes(),
    vf16.len(),
    vf16.bytes()
  );
  Ok(())
}
```

## ઇન્ટરફેસ

`Vf8` અને `Vf16` સિમેટ્રિક મેથડ સેટ એક્સપોઝ કરે છે:

- `with_capacity(item_n)`: ટાર્ગેટ કેપેસિટી પ્રમાણે બકેટ એરે અલોકેટ કરે, ખાલી કેપેસિટી અને અત્યંત નાના કેપેસિટી બોર્ડર કેસ આપોઆપ હેન્ડલ કરે છે.
- `insert_hash(hash)` / `insert_key(key)`: પ્રિ-હેશ કરેલિ નિબ્બેહો અથવા મૂળ કી લખે છે; એવિક્શન મર્યાદા પાર પડે ત્યારે સંપૂર્ણ રોલબેક કરી `Error::Full` પરત કરે છે.
- `contains_hash(hash)` / `contains_key(key)`: મુખ્ય બકેટ અને બેકઅપ બકેટના ફિંગરપ્રિન્ટ સ્લોટ્સનું સમાંતર મેચિંગ કરે છે.
- `contains_batch(hash_li, out)`: ઇનપુટ અને આઉટપુટ સ્લાઇસનું સામાન્ય પ્રિફિક્સ પ્રમાણે બેચ ક્વેરી કરે છે.
- `delete_hash(hash)` / `delete_key(key)`: એક મેચિંગ ફિંગરપ્રિન્ટ કૉપિ હટાવે છે, ડિલીટ સફળ થઈ કે નહીં તે પરત કરે છે.
- `len()` / `is_empty()` / `capacity()` / `load_factor()` / `bytes()`: હાલની સ્ટેટ અને ફિંગરપ્રિન્ટ સ્ટોરેજ ઓવરહેડ વાંચે છે.
- `clear()`: બધા સ્લોટ્સ સાફ કરે છે અને અલોકેટ કરેલ મેમરી જાળવે છે.

## એરર પ્રકારો

- `Error::Full`: એવિક્શન મર્યાદા પહોંચી ગઈ, વધુ ઇન્સર્ટ અસાધ્ય છે, સંપૂર્ણ રોલબેક પૂર્ણ થયું છે.
- `Error::CapacityOverflow`: કેપેસિટી ગણતરી એડ્રેસેબલ મેમરી રેન્જની પાર ચલ્યા.

## ટ્રિટ્સ અને ડિપેન્ડન્સીઝ

ડિફોલ્ટ રૂપથી `std` ટ્રિટ સેવને ચાલુ રાખવામાં આવે છે જેથી રનટાઇમ વેક્ટર ઇન્સ્ટ્રક્શન ડિસ્પેચિંગ શરૂ થાય; ડિફોલ્ટ ટ્રિટ્સ બંધ કર્યા પછી ફક્ત `alloc` પર આધાર રાખે છે.

- [ihash](https://crates.io/crates/ihash): મૂળ કી હેશિંગ ગણતરી.
- [fearless_simd](https://crates.io/crates/fearless_simd): સેફ, પોર્ટેબલ વેક્ટર મેચિંગ.
