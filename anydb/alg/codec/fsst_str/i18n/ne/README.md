# fsst_str

FSST स्थिर प्रतीक तालिका एल्गोरिथ्ममा आधारित छोटो स्ट्रिङ्ग सङ्कुचन पुस्तकालय, एकात्मक स्वतन्त्र विस्तारण र standard library नभएको वातावरण समर्थित।

URL, फाइल मार्ग, टेनेन्ट कुञ्जी र लग क्षेत्रजस्ता उच्च पुनरावृत्ति भएको छोटो पाठको लागि उपयुक्त।

[fearless_simd](https://crates.io/crates/fearless_simd) मार्फत escape बाइट स्क्यान गर्दछ, escape रहित डेटा ब्लकमा branchless प्रतीक प्रतिलिपि मार्ग अपनाउँछ।

${ ./bench.md }

## विशेषताहरू

- एकाध छोटो स्ट्रिङ्गको रैंडम विस्तारण, सम्पूर्ण डेटा ब्लक विस्तारण आवश्यक छैन
- बहु-चक्र पुनरावृत्ति प्रशिक्षणद्वारा स्थिर प्रतीक तालिका, लाभअनुसार उच्च-दर छोटो स्ट्रिङ्ग छान्छ
- निश्चित सङ्कीर्ण प्रतीक तालिका अनुक्रमण र कडा फरम्याट सत्यापन, क्षतिग्रस्त इनपुट त्रुटि फर्काउँछ र crash हुँदैन
- escape स्क्यानले सार्थक सुरक्षित SIMD प्रयोग गर्छ, डिफल्ट रूपमा runtime इन्स्ट्रक्सन सेट गहिराइ सञ्चालित हुन्छ, डिफल्ट विशेषताहरू बन्द गर्दा standard library नभएको वातावरणमा प्रयोग गर्न सकिन्छ
- शून्य unsafe कोड, शून्य अतिरिक्त runtime निर्भरता

## प्रयोग देखावट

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

  // नमूनाबाट स्थिर प्रतीक तालिका प्रशिक्षण
  let compressor = Compressor::train(&sample_li);
  // प्रतीक तालिका अनुक्रमण र कडा सत्यापनसहित प्रतियन्मार्जन
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // output बफर पुनर्प्रयोग गरी सङ्कुचन र विस्तारण सञ्चालन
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

## इन्टरफेस वर्णन

### Compressor

- `train`: नमूना खण्ड स्वीकार गर्छ, बहु-चक्र पुनरावृत्ति प्रशिक्षण सञ्चालन गर्छ र compressor बनाउँछ
- `compress`: output बफर खाली गरेपछि सङ्कुचित बाइट प्रवाह लेख्छ, चक्र पुनर्प्रयोगको लागि
- `compress_vec`: सङ्कुचन गरेर नवीन रूपमा आवंटित बाइट एरे फर्काउँछ
- `decompressor`: एउटै प्रतीक तालिका साझा गर्ने स्वतन्त्र decompressor उत्पन्न गर्छ
- `symbol_count`: वर्तमान प्रतीक तालिकामा समावेश प्रतीक संख्या फर्काउँछ

### Decompressor

- `to_bytes`: प्रतीक तालिकालाई निश्चित बाइट अनुक्रममा निर्यात गर्छ
- `from_bytes`: magic number, संस्करण, लम्बाइ र payload सीमा सत्यापन गरेपछि प्रतीक तालिका लोड गर्छ
- `decompress`: output बफर खाली गरेपछि एकात्मक स्वतन्त्र विस्तारण गर्छ
- `decompress_vec`: विस्तारण गरेर नवीन रूपमा आवंटित बाइट एरे फर्काउँछ
- `symbol_count`: वर्तमान प्रतीक तालिकामा समावेश प्रतीक संख्या फर्काउँछ

### Error

- `InvalidFormat`: magic number, संस्करण वा अन्तिम बाइट लेआउट वैध छैन
- `Truncated`: तालिका metadata, तालिका payload वा escape बाइट प्रवाह कट्टिएको छ
- `InvalidSymbolCode`: सङ्कुचित प्रवाहले वर्तमान प्रतीक तालिकाको दायराबाहिरको कोड सङ्केत गर्छ
- `InvalidTable`: अनुक्रमित प्रतीक तालिकाले अमान्य प्रतीक लम्बाइ घोषणा गर्छ
