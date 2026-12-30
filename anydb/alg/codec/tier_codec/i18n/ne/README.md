# tier_codec

एकल-कोर स्टोरेज इन्जिनका लागि तहगत कम्प्रेसन कोडेक लाइब्रेरी। इनपुटका विशेषता र स्टोरेज तहका आधारमा जस्ताको तस्तै राख्ने, LZ4 वा Zstd कम्प्रेसन छनोट गरिन्छ।

## मुख्य विशेषताहरू

- `LocalTierCodec` लाई यसलाई सिर्जना गरिएको थ्रेडमा मात्र प्रयोग गर्न सकिन्छ। `with_local_tier_codec` ले पहिलोपटक बोरो गर्दा हिपमा अलाइन गरिएको कोडेक सिर्जना गर्छ, त्यही थ्रेडका पछिल्ला प्रयोगहरूमा त्यसैलाई पुनः प्रयोग गरिन्छ र थ्रेड सकिनेबेला मुक्त गरिन्छ। नेस्टेड बोरो गर्दा `CodecBusy` फर्किन्छ। मूल फ्रेम डिकम्प्रेसनका लागि कोडेक इनिसियलाइज गर्नुपर्दैन।
- म्याजिक नम्बर र उच्च-एन्ट्रोपी द्रुत छनोट: JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD जस्ता कम्प्रेस गरिएका म्याजिक नम्बरहरू स्वतः पहिचान गरी सिधै पासथ्रु गर्छ; ठूला इनपुटका लागि नमूना लिई FearlessSIMD सांख्यिकीय वितरण प्रयोग गर्छ, inherited_high_entropy पारदर्शी रूपमा पार गरेर पुनरावृत्ति खोजबाट बचाउँछ।
- लाभ र सुरक्षा सीमा: कम्प्रेसन दर लगभग 3.125% भन्दा कम वा इनपुट अत्यन्त सानो भएमा स्वतः Raw मा फर्किन्छ; डिकम्प्रेसन बम रोक्न डिकम्प्रेसन सीमा र डिकोड विन्डोलाई कडाइका साथ परीक्षण गर्छ।

## प्रयोग प्रदर्शन

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
