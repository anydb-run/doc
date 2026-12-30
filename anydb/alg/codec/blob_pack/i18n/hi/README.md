# blob_pack

प्रचुर सङ्कीर्ण फ़ाइल ऑब्जेक्ट स्टोरेज तथा की-वैल्यू लॉग के लिए अपरिवर्तनीय पैक्ड वॉल्यूम लाइब्रेरी, पूर्णतः सुरक्षित Rust कार्यान्वयन जो `no_std` का समर्थन करता है। [ptr_mph](https://crates.io/crates/ptr_mph) तथा [eliasfano](https://crates.io/crates/eliasfano) का संयोजन संक्षिप्त प्रत्यंकी अनुक्रमणिका निर्मित करता है, द्वि CRC32C द्वारा एकल दायरा-पठन की अखंडता एवं शून्य भ्रम सुनिश्चित करता है।

हज़ारों-लाखों सङ्कीर्ण फ़ाइलों को संरेखित सीमाओं पर केवल-पठन पैक्ड वॉल्यूम में मर्जर करता है, नीचे की फ़ाइल-प्रणाली का प्रचुर inode व्यय समाप्त करता है, तथा शुद्ध अवस्थारहित स्थान-वर्धन पुनर्प्राप्ति वॉल्यूम-चयन नियोजक प्रदान करता है।

## विशेषताएँ

- संरेखित अनुबद्ध लेखन: `PackBuilder` 64 बाइट से 64 KiB तक के 2-के-घात संरेखन का समर्थन करता है, प्रत्येक अभिलेख की संख्या, लंबाई और CRC32C जाँच-शीर्षक को क्रमशः लपेटता है
- संक्षिप्त प्रत्यंकी अनुक्रमणिका: [ptr_mph](https://crates.io/crates/ptr_mph) न्यूनतम-पूर्ण हैश तथा [eliasfano](https://crates.io/crates/eliasfano) एकतर्फी विचलन कोडिंग का पुनः-उपयोग करता है, 48 बाइट `PackTrailer` द्वि slicing-by-8 CRC32C जाँच के साथ
- एकल दायरा-पठन शून्य भ्रम: `PackIndexRef::locate` तथा सदिशीय बैच इंटरफ़ेस `locate_batch` स्थिर समय में संभाव्य दायरा-पठन अंतराल प्रदान करते हैं, `decode_needle_record` संख्या, लंबाई तथा CRC32C की कठोर जाँच करता है, अस्तित्वगत न होने वाली की कोई भ्रम-सकारात्मक नहीं लौटती
- शून्य-कॉपी पूर्ण-वॉल्यूम दृश्य: `PackView` संख्या-प्रति पठन तथा अनुक्रमिक जाँच पुनरावर्तक प्रदान करता है
- निश्चित पुनर्प्राप्ति नियोजन: `CompactionPicker` IO बजट के भीतर संरेखन-दर आरोही, पुनर्प्राप्य-बाइट अवरोही तथा वॉल्यूम-संख्या आरोही क्रम में वॉल्यूम चुनता है
- शून्य `unsafe` कार्यान्वयन, `no_std` तथा `alloc` का समर्थन

## उपयोग प्रदर्शन

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 बाइट संरेखन पर सङ्कीर्ण ऑब्जेक्ट को पैक करें।
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // मेमोरी शून्य-कॉपी पूर्ण-वॉल्यूम दृश्य प्रश्नोत्तरी।
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // प्रत्यंक-ब्लॉक तथा अनुक्रमणिका पर आधारित दूरस्थ एकल दायरा-पठन अनुकरण।
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // पुनर्प्राप्य संपीड़न पैक्ड वॉल्यूम का निश्चित चयन।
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

## इंटरफ़ेस विवरण

- `PackBuilder`: सङ्कीर्ण ऑब्जेक्ट को अनुबद्ध करता है तथा शरीर, प्रत्यंकी अनुक्रमणिका एवं प्रत्यंक-ब्लॉक सहित अपरिवर्तनीय बाइट-अवरोहण उत्पन्न करता है
- `PackTrailer`: 48 बाइट निश्चित प्रत्यंक-ब्लॉक संकोडन-विकोडन, जादू-संख्या, संस्करण, संचित-स्थान, संरेखन तथा CRC32C की जाँच
- `PackIndexRef`: केवल प्रत्यंक-ब्लॉक तथा प्रत्यंकी अनुक्रमणिका को उधार लेने वाला शून्य-कॉपी दृश्य, `locate` तथा `span_at_phys` प्रदान करता है
- `PackView` तथा `PackIter`: पूर्ण पैक्ड वॉल्यूम का शून्य-कॉपी दृश्य तथा अनुक्रमिक जाँच पुनरावर्तक
- `decode_needle_record`: एकल दूरस्थ दायरा-पठन द्वारा लौटने वाली संख्या, लंबाई तथा CRC32C की जाँच करता है
- `CompactionPicker`, `CompactionPolicy` तथा `PackStat`: अवस्थारहित पुनर्प्राप्ति वॉल्यूम-चयन नियोजक
- `Error`: निर्माण, विश्लेषण तथा जाँच त्रुटि सूची-गणक, `Display` तथा `core::error::Error` कार्यान्वयन करता है
