# blob_pack

वैजमीक लहान फाइल ऑब्जेक्ट स्टोरेज आणि की-व्हॅल्यू लॉग्ससाठी अपरिवर्तनीय पैक व्हॉल्यूम लाइब्ररी, शुद्ध सुरक्षित Rust अंमलबजावणी आणि `no_std` सपोर्ट. [ptr_mph](https://crates.io/crates/ptr_mph) आणि [eliasfano](https://crates.io/crates/eliasfano) यांचे एकत्रीकरण करून संक्षिप्त ट्रेलर इंडेक्स तयार केला जातो, डबल CRC32C द्वारे एका रेंज रीडची पूर्णता आणि शून्य फॉलझ पॉझिटिव्ह सुनिश्चित केली जाते.

हजारहजार लहान फाइल्सला जुळवलेल्या सीमांनुसार रिड-ओनली पैक व्हॉल्यूम्समध्ये एकत्रीकरण केले जाते, तळाशील फाइल सिस्टममधील वैजमीक inode खर्च निरसला जातो, आणि शुद्ध स्टेटलेस स्पेस अ‍ॅम्पलिफिकेशन रिकव्हरी व्हॉल्यूम निवडा प्लॅनर उपलब्ध करून देला जातो.

## फीचर्स

- जुळवलेली अ‍ॅपेंड लेखन: `PackBuilder` 64 बाइट ते 64 KiB यांच्या दरम्यानच्या घातांक जुळवणीस मदत करते, प्रत्येकीला क्रमांक, लांबी आणि CRC32C पडताळणी हेडर कॅप्सूलेशन
- संक्षिप्त ट्रेलर इंडेक्स: [ptr_mph](https://crates.io/crates/ptr_mph) न्यूनतम परिपूर्ण हॅश आणि [eliasfano](https://crates.io/crates/eliasfano) एकसंध ऑफसेट कोडिंगचा पुनर्र्वहन, 48 बाइट `PackTrailer` डबल slicing-by-8 CRC32C पडताळणीसह
- एका रेंज रीडमध्ये शून्य फॉलझ पॉझिटिव्ह: `PackIndexRef::locate` आणि व्हेक्टरीकृत बॅच इंटरफेस `locate_batch` स्थिर काळात उमेदवार रेंज रीड इंटरव्हल देतात, `decode_needle_record` क्रमांक, लांबी आणि CRC32C ची कडकी पडताळणी करते, अस्तित्वात नसलेली की खो पॉझिटिव्ह परत देत नाही
- शून्य कॉपी फुल-व्हॉल्यूम व्ह्यू: `PackView` क्रमांकानुसार वाचनासाठी आणि अनुक्रमिक पडताळणी इटरेटर उपलब्ध करून देते
- निश्चित रिकव्हरी योजना: `CompactionPicker` सजीव दर चढत्या, रिकव्हर केले जाऊ शकतील बाइट उतरत्या आणि व्हॉल्यूम क्रमांक चढत्या क्रमाने IO बजेटमध्ये व्हॉल्यूम निवडा करते
- शून्य `unsafe` अंमलबजावणी, `no_std` आणि `alloc` सपोर्ट

## वापर प्रात्यक्षिक

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 बाइट जुळवणीनुसार लहान ऑब्जेक्ट्सचे पैक करणे.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // मेमरी शून्य कॉपी फुल-व्हॉल्यूम व्ह्यू चौकशी.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // ट्रेलर ब्लॉक आणि इंडेक्सवर आधारित रिमोट एकदा रेंज रीडची नोंद.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // रिकव्हर करायच्या कंपॅक्शनसाठी निश्चितपणे पैक व्हॉल्यूम निवड.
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

## इंटरफेस स्पष्टीकरण

- `PackBuilder`: लहान ऑब्जेक्ट्स अ‍ॅपेंड करून शरीर, ट्रेलर इंडेक्स आणि ट्रेलर ब्लॉक समाविष्ट असलेली अपरिवर्तनीय बाइट मालिका तयार करणे
- `PackTrailer`: 48 बाइट निश्चित ट्रेलर ब्लॉक एन्कोड-डेकोड, मॅजिक नंबर, आवृत्ती, रिझर्व्ह्ड बिट्स, जुळवणी आणि CRC32C पडताळणी
- `PackIndexRef`: फक्त ट्रेलर ब्लॉक आणि ट्रेलर इंडेक्सचा उधार घेणारी शून्य कॉपी व्ह्यू, `locate` आणि `span_at_phys` उपलब्ध करून देते
- `PackView` आणि `PackIter`: पूर्ण पैक व्हॉल्यूमची शून्य कॉपी व्ह्यू आणि अनुक्रमिक पडताळणी इटरेटर
- `decode_needle_record`: एका रिमोट रेंज रीडने परत केलेला क्रमांक, लांबी आणि CRC32C पडताळणी
- `CompactionPicker`, `CompactionPolicy` आणि `PackStat`: स्टेटलेस रिकव्हरी व्हॉल्यूम निवडा प्लॅनर
- `Error`: बिल्ड, पार्स आणि पडताळणी त्रुटी इनॉम, `Display` आणि `core::error::Error` अंमलबजावणी
