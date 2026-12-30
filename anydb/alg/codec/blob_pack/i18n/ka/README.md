# blob_pack

მასშტაბური მცირე ფაილების ობიექტური სტორაჟისა და ღილაკ-მნიშვნელობის ჟურნალისთვის შექმნილი ირიმავლელი პაკეტირებული ტომის ბიბლიოთეკა, სრულიად უსაფრთხო Rust რეალიზაცია `no_std` მხარდასავსებით. კომბინირებული [ptr_mph](https://crates.io/crates/ptr_mph) და [eliasfano](https://crates.io/crates/eliasfano) კომპაქტური ბოლო ინდექსის შესაქმნელად, ორმაგი CRC32C-ით ერთი დიაპაზონის კითხვის მთლიანობისა და ნულოვანი მცდარი შედეგების უზრუნველყოფა.

ათასობით მცირე ფაილი გასწორებული საზღვრების მიხედვით შეერთებული მხოლოდ-კითხვადი პაკეტირებული ტომებისში, აღმოფარმულია ქვედა ფაილის სისტემის მასშტაბური inode გადახდი, და შექმნილია სრულიად მდგარეული სივრცის გაგუზვასა და ტომის ამაჩუქებაზე მუშა პლანირება.

## მახასიათებლები

- გასწორებული დამატებითი ჩაწერა: `PackBuilder` მხარდასავსობს 64 ბატიდან 64 KiB-მდე ხარისხის გასწორებას, თითოეულ ჩანაწერში ჩაწეული ნომრის, სიგრძისა და CRC32C შემოწმებითი თავის ჩასმას
- კომპაქტური ბოლო ინდექსი: ხსოვნიან [ptr_mph](https://crates.io/crates/ptr_mph) მინიმალური სრული ჰეშისა და [eliasfano](https://crates.io/crates/eliasfano) მონოტონური გადახრის კოდირების, შესწევს 48 ბატიანი `PackTrailer` ორმაგი slicing-by-8 CRC32C შემოწმებით
- ერთი დიაპაზონის კითხვის ნულოვანი მცდარი შედეგი: `PackIndexRef::locate` და ვექტორიზებული მასური ინტერფეისი `locate_batch` მუდმივ დროში წარმოადგენს კანდიდატურ დიაპაზონის კითხვის ინტერვალებს, `decode_needle_record` სრულად შემოწმებს ნომერს, სიგრძესა და CRC32C-ს, არარსებელი ღილაკი არ დაუბრუნებს მცდარი დადებითს
- ნულოვანი კოპირების სრული ტომის ხედვა: `PackView` გთავაზობთ ნომრით კითხვასა და თანმიმდევრობით შემოწმებით იტერატორს
- დეტერმინისტული გათავისუფლების დაგეგმვა: `CompactionPicker` ირჩევს ტომს IO ბიუჯეტში გადარჩენის მაჩვენებლის ზრდითი, აღდგენადი ბაიტების კლებითი და ტომის ნომრის ზრდითი წესით
- ნულოვანი `unsafe` რეალიზაცია, მხარდასავსო `no_std` + `alloc`

## გამოყენების დემონსტრაცია

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 ბატი გასწორებულად მცირე ობიექტების პაკეტირება.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // მეხსიერის ნულოვანი კოპირების სრული ტომის ხედვის მოთხოვნა.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // ბოლო ბლოკისა და ინდექსის მიხედვით დისტანციური ერთი დიაპაზონის კითხვის სიმულაცია.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // დეტერმინისტული შერჩევა გათავისუფლებადი დასქმედების პაკეტირებული ტომისთვის.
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

## ინტერფეისის აღწერა

- `PackBuilder`: მცირე ობიექტების დამატება და ირიმავლელი ბაიტების მიმდებარობის შექმნა, რომელიც მოიცავს მთავარ მონაცემებს, ბოლო ინდექსს და ბოლო ბლოკს
- `PackTrailer`: 48 ბატიანი ფიქსირებული ბოლო ბლოკის კოდირება-დეკოდირება, შემოწმებს მაგიის რიცხვს, ვერსიას, დაცულ ბიტებს, გასწორებას და CRC32C-ს
- `PackIndexRef`: მხოლოდ ბოლო ბლოკსა და ბოლო ინდექსზე დაყრდნობილი ნულოვანი კოპირების ხედვა, გთავაზობთ `locate` და `span_at_phys`
- `PackView` და `PackIter`: სრული პაკეტირებული ტომის ნულოვანი კოპირების ხედვა და თანმიმდევრობით შემოწმებით იტერატორი
- `decode_needle_record`: ერთი დისტანციური დიაპაზონის კითხვით მიღებული ნომრის, სიგრძისა და CRC32C-ის შემოწმება
- `CompactionPicker`, `CompactionPolicy` და `PackStat`: მდგარეული გათავისუფლების ტომის ამაჩუქებელი პლანირება
- `Error`: აგების, ანალიზისა და შემოწმების შეცდომის ენუმერაცია, რეალიზებულია `Display` და `core::error::Error`
