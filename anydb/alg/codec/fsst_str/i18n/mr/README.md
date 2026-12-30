# fsst_str

FSST स्थिर सिम्बोल-टेबल अल्गोरिदमवर आधारित लघु स्ट्रिंग कम्प्रेसन लायब्रेरी; एक-स्ट्रिंग स्वतंत्र डिकम्प्रेसन आणि नॉ-स्टँडर्ड-लायब्ररी पर्यावरणास समर्थन.

URL, फाईल पाठवे, किरायेदार की आणि लॉग फील्ड्स यांसारख्या उच्च पुनरावृत्ती असलेल्या लघु मजकुरासाठी योग्य.

[fearless_simd](https://crates.io/crates/fearless_simd) माध्यमातून escape बायट्स स्कॅन केल्या जातात, आणि escape-मुक्त डेटा ब्लॉक्सवर branch-मुक्त सिम्बॉल कॉपी मार्ग वापरला जातो.

${ ./bench.md }

## वैशिष्ट्ये

- एकिकृत लघु स्ट्रिंग यादृच्छिक डिकम्प्रेसन; संपूर्ण डेटा ब्लॉक डिकम्प्रेस करण्याची गरज नाही
- बहु-राउंड पुनरावृत्ती प्रशिक्षणाने स्थिर सिम्बोल-टेबल तयार करणे, लाभानुसार उच्च-वारंवार लघु स्ट्रिंग निवड
- निश्चित सघन सिम्बोल-टेबल सिरीयलायझेशन आणि कठोर फॉर्मेट तपासणी; त्रुटिवंत इनपुटला एरर परतवले जाते, क्रॅश टाळला जातो
- Escape स्कॅनकृतीस पोर्टेबल सुरक्षित SIMD वापरले जाते; सत्यांत रनटाइम इन्स्ट्रक्शन-सेट डिटेक्शन सुरू असते, डिफॉल्ट फीचर्स बंद केल्यावर नॉ-स्टँडर्ड-लायब्ररी पर्यावरणात वापर शक्य
- शून्य असुरक्षित कोड, शून्य अतिरिक्त रनटाइम dependencies

## वापर प्रदर्शन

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

  // नमुन्यांवरून स्थिर सिम्बोल-टेबल प्रशिक्षण
  let compressor = Compressor::train(&sample_li);
  // सिम्बोल-टेबल सिरीयलायझ करून कठोरपणे डीसिरियलायझेशन तपासणी
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // आउटपुट बफर पुनर्वापर करून कम्प्रेसन आणि डिकम्प्रेसन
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

## इंटरफेस स्पष्टीकरण

### Compressor

- `train`: नमुना स्लाइक्स स्वीकारून बहु-राउंड पुनरावृ
- `compress`：आउटपुट बफर सफा करून संकुचित बाईट प्रवाह लिहितो, पुनरवापरासाठी सोयी देतो
- `compress_vec`：संकुचित करून नवीन आवंटित बाईट मालिका परत देतो
- `decompressor`：त्याच प्रतीक तालिका सामायिक असलेला स्वतंत्र विकंप्रेसर तयार करतो
- `symbol_count`：सध्याच्या प्रतीक तालिकेत नोंदवलेल्या प्रतीकांची संख्या परत देतो

### Decompressor

- `to_bytes`：प्रतीक तालिका नक्की बाईट क्रमांतरात निर्याद करतो
- `from_bytes`：जादू क्रम, आवृत्ती, लांबी व भार सीमा तपासून प्रतीक तालिका लोड करतो
- `decompress`：आउटपुट बफर सफा करून एकमेव स्वतंत्र विकंप्रेषण करतो
- `decompress_vec`：विकंप्रेट करून नवीन आवंटित बाईट मालिका परत देतो
- `symbol_count`：सध्याच्या प्रतीक तालिकेत नोंदवलेल्या प्रतीकांची संख्या परत देतो

### Error

- `InvalidFormat`：जादू क्रम, आवृत्ती किंवा शेवटीची बाईट रचना बेवजदा आहे
- `Truncated`：तालिका मेटाडेटा, तालिका भार किंवा एस्केप बाईट प्रवाह कापलेला आहे
- `InvalidSymbolCode`：संकुचित प्रवाहाने सध्याच्या प्रतीक तालिकेच्या श्रेणीबाहेरील कोडचा संदर्भ घेतला
- `InvalidTable`：सिरेलाइझ केलेली प्रतीक तालिका बेवजदा प्रतीक लांबी जाहिर करते
