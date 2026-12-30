# blob_pack

विशाल परिमाणका साना फाइलहरूको अब्जेक्ट स्टोरेज र कुञ्जी-मान लगका लागि अपरिवर्तनीय प्याकेज्ड भोल्यूम लाइब्रेरी; पूर्ण रूपमा सुरक्षित Rust कार्यान्वयन र `no_std` समर्थन। [ptr_mph](https://crates.io/crates/ptr_mph) र [eliasfano](https://crates.io/crates/eliasfano) लाई संयोजन गरेर सघन पछिल्लो सूचकी निर्माण गरिन्छ, जसले दोहोरो CRC32C मार्फत एकपटकको दायरा-पठनको अखण्डता र शून्य गलत सकारात्मक नतिजा सुनिश्चित गर्छ।

हजारौँ साना फाइललाई संरेखण सीमाअनुसार मिलाएर केवल-पढ्न मिल्ने प्याकेज्ड भोल्यूममा परिणत गर्छ, जसले आधारभूत फाइल सिस्टमको विशाल inode खर्च हटाउँछ र पूर्णतः अवस्थाविहीन स्थान-विस्तार तथा पुनर्प्राप्तिका लागि भोल्यूम चयनकर्ता प्रदान गर्छ।

## विशेषताहरू

- संरेखित पूरक लेखन: `PackBuilder` ले 64 बाइटदेखि 64 KiB सम्मका दुईका घात संरेखण समर्थन गर्छ र प्रत्येक रेकर्डलाई क्रमाङ्क, लम्बाइ तथा CRC32C सत्यापन हेडरसहित प्याक गर्छ
- सघन पछिल्लो सूचकी: [ptr_mph](https://crates.io/crates/ptr_mph) को न्यूनतम पूर्ण ह्यास र [eliasfano](https://crates.io/crates/eliasfano) को एकदिशीय अफसेट एन्कोडिङ पुनःप्रयोग गरिन्छ; यससँगै 48 बाइटको `PackTrailer` मा दोहोरो slicing-by-8 CRC32C सत्यापन गरिन्छ
- एकपटकको दायरा-पठनमा शून्य गलत सकारात्मक नतिजा: `PackIndexRef::locate` र भेक्टरीकृत थोक इन्टरफेस `locate_batch` ले स्थिर समयमा सम्भावित दायरा-पठन अन्तरालहरू दिन्छन्; `decode_needle_record` ले क्रमाङ्क, लम्बाइ र CRC32C को कडा सत्यापन गर्छ, जसले नभएको कुञ्जीलाई गलत सकारात्मक नतिजा फिर्ता गर्न दिँदैन
- शून्य-कपी सम्पूर्ण भोल्यूम दृश्य: `PackView` ले क्रमाङ्कअनुसार पढ्ने र क्रमिक सत्यापन गर्ने इटरेटरहरू प्रदान गर्छ
- नियतात्मक पुनर्प्राप्ति योजना: `CompactionPicker` ले जीवित रहने दरको आरोही क्रम, पुनर्प्राप्त गर्न सकिने बाइटको अवरोही क्रम र भोल्यूम नम्बरको आरोही क्रमअनुसार IO बजेटभित्र भोल्यूमहरू चयन गर्छ
- शून्य `unsafe` कार्यान्वयन, `no_std` सँगै `alloc` समर्थन

## प्रयोग प्रदर्शन

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 बाइट संरेखणअनुसार साना अब्जेक्टहरू प्याक गर्नुहोस्।
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // मेमोरीमा शून्य-कपी सम्पूर्ण भोल्यूम दृश्यबाट खोजी गर्नुहोस्।
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // पछिल्लो ब्लक र सूचकीका आधारमा टाढाबाट एकपटकको दायरा-पठन अनुकरण गर्नुहोस्।
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // पुनर्प्राप्ति र कम्प्याक्ट गर्न चाहिने प्याकेज्ड भोल्यूमहरू नियतात्मक रूपमा चयन गर्नुहोस्।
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

## इन्टरफेस विवरण

- `PackBuilder`: साना अब्जेक्टहरू पूरक रूपमा थपेर मूल सामग्री, पछिल्लो सूचकी र पछिल्लो ब्लक समावेश गर्ने अपरिवर्तनीय बाइट अनुक्रम उत्पन्न गर्छ
- `PackTrailer`: 48 बाइटको निश्चित पछिल्लो ब्लकको एन्कोडिङ र डिकोडिङ गर्छ; म्याजिक नम्बर, संस्करण, आरक्षित बिटहरू, संरेखण र CRC32C को सत्यापन गर्छ
- `PackIndexRef`: पछिल्लो ब्लक र पछिल्लो सूचकीलाई केवल उधार लिने शून्य-कपी दृश्य प्रदान गर्छ, साथै `locate` र `span_at_phys` उपलब्ध गराउँछ
- `PackView` र `PackIter`: सम्पूर्ण प्याकेज्ड भोल्यूमका शून्य-कपी दृश्य र क्रमिक सत्यापन इटरेटरहरू
- `decode_needle_record`: टाढाबाट दायरा-पठनमार्फत फिर्ता गरिएको एउटा रेकर्डको क्रमाङ्क, लम्बाइ र CRC32C को सत्यापन गर्छ
- `CompactionPicker`, `CompactionPolicy` र `PackStat`: अवस्थाविहीन पुनर्प्राप्ति भोल्यूम चयनकर्ता
- `Error`: निर्माण, विश्लेषण र सत्यापनसम्बन्धी त्रुटिहरूको गणना; `Display` र `core::error::Error` कार्यान्वयन गर्छ
