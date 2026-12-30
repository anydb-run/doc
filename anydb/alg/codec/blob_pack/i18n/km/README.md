# blob_pack

បណ្តុំសៀវភៅវ៉ូលុមប្រមូលផ្តុំដែលមិនអាចកែប្រែបាន សម្រាប់ផ្ទុកអូបជិចតូចៗជាច្រើន និងកំណត់ត្រាគន្លឹះ-តម្លៃ ដែលសរសេរទាំងស្រុងដោយ Rust ផ្នែកសុវត្ថិភាព និងគាំទ្រ `no_std`។ ការរួមបញ្ចូល [ptr_mph](https://crates.io/crates/ptr_mph) និង [eliasfano](https://crates.io/crates/eliasfano) បង្កើតបាននូវសន្ទស្សន៍បន្ថែមខាងក្រោយដែលរួមប្រមូល ហើយប្រើ CRC32C ពីរដងដើម្បីធានាថា ការអានតាមចន្លោះមួយដងមានភាពពេញលេញ និងគ្មានលទ្ធផលវិជ្ជមានក្លែងក្លាយ។

រួមបញ្ចូលឯកសារតូចៗរាប់ពាន់រាប់ម៉ឺនតាមព្រំដែនស្រប ដើម្បីបង្កើតវ៉ូលុមប្រមូលផ្តុំអានតែប៉ុណ្ណោះ ដែលកម្ចាត់ការចំណាយ inode ជាច្រើននៃប្រព័ន្ធកូនសៀវភៅ ហើយផ្តល់នូវកម្មវិធីរៀបចំផែនការជ្រើសរើសវ៉ូលុមដើម្បីបង្កើនទំហំ និងស្តារឡើងវិញដោយគ្មានស្ថានភាពទាំងស្រុង។

## លក្ខណៈពិសេស

- ការសរសេរបន្ថែមតាមការស្រប៖ `PackBuilder` គាំទ្រការស្របជាអំណាចនៃ 64 បៃតងរហូតដល់ 64 KiB ហើយបង្កប់ក្បាលដែលមានលេខកូដ ប្រវែង និងការផ្ទៀងផ្ទាត់ CRC32C មួយម្តងៗ
- សន្ទស្សន៍បន្ថែមខាងក្រោយដែលរួមប្រមូល៖ ប្រើប្រាស់ម្តងទៀតនូវហាសឌីក្រាមល្អបំផុតរបស់ [ptr_mph](https://crates.io/crates/ptr_mph) និងកូដកម្មអូហ្វសេតម៉ូណូតូនរបស់ [eliasfano](https://crates.io/crates/eliasfano) រួមជាមួយការផ្ទៀងផ្ទាត់ CRC32C ប្រើ slicing-by-8 ពីរដងនៅក្នុង `PackTrailer` ទំហំ 48 បៃតង
- គ្មានលទ្ធផលវិជ្ជមានក្លែងក្លាយក្នុងការអានតាមចន្លោះមួយដង៖ `PackIndexRef::locate` និងចំណុចចូលប្រើការអានជាក្រុមប្រភេទវ៉ិចទ័រ `locate_batch` ផ្តល់ចន្លោះអានដែលអាចជាបេក្ខភាពក្នុងពេលថេរ ខណៈដែល `decode_needle_record` ផ្ទៀងផ្ទាត់យ៉ាងតឹងរ៉ឹងលេខកូដ ប្រវែង និង CRC32C ដូច្នេះគន្លឹះដែលមិនមាននឹងមិនត្រូវបានបង្ហាញថាមានទេ
- ទិដ្ឋភាពវ៉ូលុមទាំងមូលដោយគ្មានការចម្លង៖ `PackView` ផ្តល់នូវអ៊ីតេរ៉ាទ័រសម្រាប់អានតាមលេខកូដ និងផ្ទៀងផ្ទាត់តាមលំដាប់
- ការរៀបចំផែនការស្តារឡើងវិញដែលកំណត់ជាក់លាក់៖ `CompactionPicker` ជ្រើសរើសវ៉ូលុមក្នុងក្របខណ្ឌថវិកា IO តាមលំដាប់កើននៃអត្រាសរសេរដែលនៅរស់ លំដាប់ចុះនៃបៃតងដែលអាចស្តារឡើងវិញ និងលំដាប់កើននៃលេខវ៉ូលុម
- សរសេរដោយគ្មាន `unsafe` ទាំងស្រុង ហើយគាំទ្រ `no_std` រួមជាមួយ `alloc`

## ឧទាហរណ៍ប្រើប្រាស់

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // ប្រមូលផ្តុំអូបជិចតូចៗតាមការស្រប 64 បៃតង។
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // ស្វែងរកទិដ្ឋភាពវ៉ូលុមទាំងមូលដោយគ្មានការចម្លងក្នុងអង្គចងចាំ។
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // ក្លែងធ្វើការអានតាមចន្លោះមួយដងពីចម្ងាយ ដោយផ្អែកលើប្លុកបញ្ចប់ និងសន្ទស្សន៍។
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // ជ្រើសរើសវ៉ូលុមប្រមូលផ្តុំដែលត្រូវស្តារឡើងវិញ និងបង្ហាប់ដោយការកំណត់ជាក់លាក់។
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

## ការពិពណ៌នាអំពីចំណុចចូលប្រើ

- `PackBuilder`៖ បន្ថែមអូបជិចតូចៗ និងបង្កើតលំដាប់បៃតងដែលមិនអាចកែប្រែបាន រួមមានខ្លឹមសារ សន្ទស្សន៍បន្ថែមខាងក្រោយ និងប្លុកបញ្ចប់
- `PackTrailer`៖ ការកូដ និងដេកូដប្លុកបញ្ចប់ថេរទំហំ 48 បៃតង ដែលផ្ទៀងផ្ទាត់លេខសម្គាល់ កំណែ ប៊ីតរក្សាទុក ការស្រប និង CRC32C
- `PackIndexRef`៖ ទិដ្ឋភាពដែលមិនចម្លងទិន្នន័យ ដោយខ្ចីតែប្លុកបញ្ចប់ និងសន្ទស្សន៍បន្ថែមខាងក្រោយ ហើយផ្តល់ `locate` និង `span_at_phys`
- `PackView` និង `PackIter`៖ ទិដ្ឋភាពដែលមិនចម្លងទិន្នន័យ និងអ៊ីតេរ៉ាទ័រផ្ទៀងផ្ទាត់តាមលំដាប់សម្រាប់វ៉ូលុមប្រមូលផ្តុំពេញលេញ
- `decode_needle_record`៖ ផ្ទៀងផ្ទាត់លេខកូដ ប្រវែង និង CRC32C របស់កំណត់ត្រាតែមួយដែលត្រូវបានបង្ហាញត្រឡប់មកពីការអានតាមចន្លោះពីចម្ងាយ
- `CompactionPicker` `CompactionPolicy` និង `PackStat`៖ កម្មវិធីរៀបចំផែនការជ្រើសរើសវ៉ូលុមស្តារឡើងវិញដោយគ្មានស្ថានភាព
- `Error`៖ ប្រភេទបញ្ជីកំហុសសម្រាប់ការបង្កើត ការវិភាគ និងការផ្ទៀងផ្ទាត់ ដែលអនុវត្ត `Display` និង `core::error::Error`
