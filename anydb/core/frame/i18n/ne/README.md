# anydb_frame

अनुकूली सङ्कुचन फ्रेमहरू, जसले रेकर्ड, पेज र स्पिल फाइलहरूका लागि CRC32 अखण्डता जाँचसहित LZ4 एन्कोडिङ प्रदान गर्छन्।

छोटा पेलोड र सङ्कुचन गर्न नसकिने पेलोडहरू जस्ताको तस्तै भण्डारण गरिन्छ; सङ्कुचनले वास्तवमै लाभ दिँदा मात्र फ्रेम थपिन्छ। फ्रेम हेडरले मूल लम्बाइ र IEEE CRC-32 दर्ज गर्छ। अनप्याक गर्दा म्याजिक नम्बर, संस्करण, लम्बाइ र चेकसम सबै जाँचिन्छन्, जसले कटौती र क्षति पत्ता लगाउँछ। डिकम्प्रेस गरिएको आउटपुटका लागि डिफल्ट अधिकतम सीमा 64 MiB हो।

## प्रयोग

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

उच्च-आवृत्ति कलहरूका लागि उही बफर पुनःप्रयोग गर्नुहोस्:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## अन्तरफलक

- `Frame::pack_adaptive`: छोटा पेलोड र सङ्कुचन गर्न नसकिने पेलोडहरू जस्ताको तस्तै फिर्ता गरिन्छ; फ्रेमको म्याजिक नम्बरबाट सुरु हुने रा पेलोडहरूलाई सधैं फ्रेम गरिन्छ, जसले दुवै रूपलाई छुट्याउन सकिन्छ।
- `Frame::pack_adaptive_into`: कलरको बफरमा लेख्छ र छुट्टै `scratch` मार्फत सङ्कुचन बफर पुनःप्रयोग गर्छ; समान आकारको डेटालाई बारम्बार सङ्कुचन गर्दा बफरलाई फेरि शून्य पार्दैन।
- `Frame::unpack`: फ्रेम नगरिएको इनपुटलाई सिधै उधारो लिइन्छ; फ्रेम गरिएको इनपुटलाई डिकम्प्रेस गरी स्वामित्वमा रहेका बाइट्सका रूपमा फिर्ता गरिन्छ।
