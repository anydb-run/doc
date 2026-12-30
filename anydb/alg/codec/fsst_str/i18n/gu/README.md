# fsst_str

FSST સ્થિર સિમ્બલ ટેબલ એલ્ગોરિધમ પર આધારિત ટૂંકા સ્ટ્રિંગ કમ્પ્રેશન લાઇબ્રેરી, જે એકલી સ્વતંત્ર ડીકમ્પ્રેશન અને કોઈ સ્ટાન્ડર્ડ લાઇબ્રેરી વિનાના વાતાવરણને સપોર્ટ કરે છે.

URL, ફાઇલ પાથ, ટેનન્ટ કી અને લૉગ ફિલ્ડ જેવા ઊંચી પુનરાવૃત્તિ ધરાવતા ટૂંકા ટેક્સ્ટ માટે યોગ્ય.

[fearless_simd](https://crates.io/crates/fearless_simd) દ્વારા એસ્કેપ્ડ બાઇટ્સને સ્કેન કરીને, વિના-એસ્કેપ ડેટા બ્લોક્સ પર વિના-બ્રાન્ચ સિમ્બલ કોપી પાથ અપનાવે છે.

${ ./bench.md }

## સુવિધાઓ

- એકલા ટૂંકા સ્ટ્રિંગની યાદૃચ્છિક ડીકમ્પ્રેશન, સમગ્ર ડેટા બ્લોક ડીકમ્પ્રેસ કરવાની જરૂર નથી
- સ્થિર સિમ્બલ ટેબલને અનેક રાઉન્ડના ઇટરેટિવ ટ્રેનિંગ દ્વારા તૈયાર કરે છે અને લાભના આધારે ઊંચી આવૃત્તિવાળા ટૂંકા સ્ટ્રિંગ્સને પસંદ કરે છે
- નિર્ધારિત અને કોમ્પેક્ટ સિમ્બલ ટેબલ સીરિયલાઇઝેશન તથા કડક ફોર્મેટ ચકાસણી; બગડેલું ઇનપુટ ક્રેશ ટ્રિગર કર્યા વિના ત્રુટિ પાછી આપે છે
- એસ્કેપ સ્કેનિંગ માટે પોર્ટેબલ અને સુરક્ષિત SIMDનો ઉપયોગ કરે છે; ડિફૉલ્ટ રીતે રનટાઇમ ઇન્સ્ટ્રક્શન સેટ ડિટેક્શન સક્રિય રહે છે, અને ડિફૉલ્ટ સુવિધાઓ બંધ કર્યા પછી કોઈ સ્ટાન્ડર્ડ લાઇબ્રેરી વિનાના વાતાવરણમાં પણ ઉપયોગ કરી શકાય છે
- શૂન્ય અસુરક્ષિત કોડ, શૂન્ય વધારાની રનટાઇમ નિર્ભરતાઓ

## ઉપયોગનું પ્રદર્શન

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // નમૂનાઓ પરથી સ્થિર સિમ્બલ ટેબલને ટ્રેન કરો
  let compressor = Compressor::train(&sample_li);
  // સિમ્બલ ટેબલને સીરિયલાઇઝ કરો અને ડીસીરિયલાઇઝેશનની કડક ચકાસણી કરો
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // કમ્પ્રેશન અને ડીકમ્પ્રેશન માટે આઉટપુટ બફરનો પુનઃઉપયોગ કરો
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## ઇન્ટરફેસ વિવરણી

### Compressor

- `train`: નમૂના સ્લાઇસ સ્વીકારીને અનેક રાઉન્ડનું ઇટરે
- `compress`：આઉટપુટ બફરને ખાલી કર્યા પછી કમ્પ્રેસ્ડ બાઇટ સ્ટ્રીમ લખે છે, જેથી લૂપમાં ફરી વાપરી શકાય
- `compress_vec`：કમ્પ્રેસ કરીને નવું ફાળવેલ બાઇટ એરે પરત કરે છે
- `decompressor`：એક જ સિમ્બલ ટેબલ શેર કરતા સ્વતંત્ર ડિકમ્પ્રેસર બનાવે છે
- `symbol_count`：વર્તમાન સિમ્બલ ટેબલમાં નોંધાયેલ સિમ્બલની સંખ્યા પરત કરે છે

### Decompressor

- `to_bytes`：સિમ્બલ ટેબલને નિર્ધારિત બાઇટ અનુક્રમમાં એક્સપોર્ટ કરે છે
- `from_bytes`：મૅજિક નંબર, વર્ઝન, લંબાઈ અને પેલોડ સીમાની ચકાસણી કર્યા પછી સિમ્બલ ટેબલ લોડ કરે છે
- `decompress`：આઉટપુટ બફરને ખાલી કર્યા પછી એક સ્વતંત્ર ડિકમ્પ્રેશન ચલાવે છે
- `decompress_vec`：ડિકમ્પ્રેસ કરીને નવું ફાળવેલ બાઇટ એરે પરત કરે છે
- `symbol_count`：વર્તમાન સિમ્બલ ટેબલમાં નોંધાયેલ સિમ્બલની સંખ્યા પરત કરે છે

### Error

- `InvalidFormat`：મૅજિક નંબર, વર્ઝન અથવા પૂછાના બાઇટનું લેઆઉટ અમાન્ય છે
- `Truncated`：ટેબલ મેટાડેટા, ટેબલ પેલોડ અથવા એસ્કેપ્ડ બાઇટ સ્ટ્રીમ કાપી નાખવામાં આવી છે
- `InvalidSymbolCode`：કમ્પ્રેસ્ડ સ્ટ્રીમ વર્તમાન સિમ્બલ ટેબલની સીમાઓની બહારના કોડિંગનો સંદર્ભ લે છે
- `InvalidTable`：સિરિયલાઇઝ્ડ સિમ્બલ ટેબલ અમાન્ય સિમ્બલ લંબાઈ જાહેર કરે છે
