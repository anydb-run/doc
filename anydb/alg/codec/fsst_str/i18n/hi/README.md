# fsst_str

FSST स्थिर सिम्बोल टेबल एल्गोरिदम पर आधारित छोटे स्ट्रिंग कंप्रेशन लाइब्रेरी, जिसमें एकल स्वतंत्र डिकंप्रेशन और स्टैंडर्ड लाइब्रेरी-रहित पर्यावरण का समर्थन है।

URL, फ़ाइल पथ, टेनेंट की और लॉग फ़ील्ड जैसे उच्च-पुनरावृत्ति वाले छोटे पाठ के लिए उपयुक्त।

[fearless_simd](https://crates.io/crates/fearless_simd) के ज़रिए एस्केप बाइट स्कैन की जाती है, बिना एस्केप डेटा ब्लॉक पर ब्रांच-रहित सिम्बोल कॉपी पथ अपनाया जाता है।

${ ./bench.md }

## विशेषताएँ

- एकल छोटे स्ट्रिंग का रैंडम डिकंप्रेशन, सम्पूर्ण डेटा ब्लॉक को डिकंप्रेस करने की आवश्यकता नहीं
- स्थिर सिम्बोल टेबल का समानांतर पुनरावृत्ति प्रशिक्षण, लाभ के आधार पर उच्च-आवृत्ति छोटे स्ट्रिंग का चयन
- निर्धारक सघन सिम्बोल टेबल सीरीलाइज़ेशन और कठोर फ़ॉर्मेट सत्यापन, क्षतिग्रस्त इनपुट पर त्रुटि लौटाई जाती है, क्रैश उत्पन्न नहीं होती
- एस्केप स्कैनिंग पोर्टेबल सुरक्षित SIMD का उपयोग करती है, डिफ़ॉल्ट रूप से रनटाइम इंस्ट्रक्शन सेट डिटेक्शन सक्षम, डिफ़ॉल्ट फीचर बंद करने के बाद स्टैंडर्ड लाइब्रेरी-रहित पर्यावरण में उपयोग संभव
- शून्य असुरक्षित कोड, शून्य अतिरिक्त रनटाइम निर्भरताएँ

## उपयोग प्रदर्शन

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

  // नमूनों से स्थिर सिम्बोल टेबल प्रशिक्षित करें
  let compressor = Compressor::train(&sample_li);
  // सिम्बोल टेबल को सीरीलाइज़ करें और कठोर सत्यापन के साथ डीसीरीलाइज़ करें
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // आउटपुट बफ़र का पुनः उपयोग करके कंप्रेशन और डिकंप्रेशन चलाएँ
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

## इंटरफ़ेस विवरण

### Compressor

- `train`: नमूना स्लाइस प्राप्त करती है, समानांतर पुनरावृत्ति प्रशिक्षण चलाकर कंप्रेशनर निर्मित करती है
- `compress`: आउटपुट बफ़र साफ़ करके कंप्रेस्ड बाइट स्ट्रीम लिखती है, पुनरावृत्ति पुनः-उपयोग के लिए सुविधाजनक
- `compress_vec`: कंप्रेस करती है और नवीनतम आवंटित बाइट एरे लौटाती है
- `decompressor`: समान सिम्बोल टेबल साझा करने वाला स्वतंत्र डिकंप्रेसर उत्पन्न करती है
- `symbol_count`: वर्तमान सिम्बोल टेबल में शामिल सिम्बोलों की संख्या लौटाती है

### Decompressor

- `to_bytes`: सिम्बोल टेबल को निर्धारक बाइट अनुक्रम के रूप में निर्यात करती है
- `from_bytes`: जादू संख्या, संस्करण, लंबाई और पेलोड सीमाओं का सत्यापन करके सिम्बोल टेबल लोड करती है
- `decompress`: आउटपुट बफ़र साफ़ करके एकल स्वतंत्र डिकंप्रेशन चलाती है
- `decompress_vec`: डिकंप्रेस करती है और नवीनतम आवंटित बाइट एरे लौटाती है
- `symbol_count`: वर्तमान सिम्बोल टेबल में शामिल सिम्बोलों की संख्या लौटाती है

### Error

- `InvalidFormat`: जादू संख्या, संस्करण या टेल बाइट लेआउट अमान्य
- `Truncated`: टेबल मेटाडेटा, टेबल पेलोड या एस्केप बाइट स्ट्रीम काट दी गई
- `InvalidSymbolCode`: कंप्रेस्ड स्ट्रीम ने वर्तमान सिम्बोल टेबल सीमा से बाहर कोड संदर्भित किया
- `InvalidTable`: सीरीलाइज़्ड सिम्बोल टेबल ने अमान्य सिम्बोल लंबाई घोषित की
