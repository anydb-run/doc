# blob_pack

Փոքր ֆայլերի ինքնուրույն պահեստի և բանալի-արժեքային գրառումների համար նախատեսված անփոփոխ փաթեթավորված թերթերի գրադարան, զուտ անվտանգ Rust իրեալացում, աջակցում է `no_std`-ին։ [ptr_mph](https://crates.io/crates/ptr_mph) և [eliasfano](https://crates.io/crates/eliasfano) համադրությամբ կառուցվում է սեղմված հետամասն նմուշակ, իսկ զույգ CRC32C-ով ապահովվում է մեկ անգամի ընդարձակված կարդալի ամբողջականությունն ու զրկված սխալ դրական արձագանքները։

Հազարավոր փոքր ֆայլեր միավորվում են հավասարեցված սահմաններով ընթերցման փաթեթավորված թերթերում, վերացնելով ենթադասարանային ֆայլերի համակարգի մեծ ծավալի inode ծախսորդները և ապահովելով զուտ վիճակազրկված տեղամակերային ընդարձակման վերականգնման թերթ-ընտրության պլանավորիչ։

## Հատկանիշներ

- Հավասարեցված ավելացումային գրում. `PackBuilder`-ը աջակցում է 64 բայտից մինչև 64 KiB 2-ի աստիճանների հավասարեցում, ամեն դաշտում ստուգման գլխիկ են ներդրվում համարը, երկարությունը և CRC32C-ն
- Սեղմված հետամասն նմուշակ. վերօգտագործվում են [ptr_mph](https://crates.io/crates/ptr_mph) ամենափոքր կատարյալ հաշվարկը և [eliasfano](https://crates.io/crates/eliasfano) մենաձիգ օֆսետային կոդավորումը, զույգ slicing-by-8 CRC32C ստուգումով 48 բայտանոց `PackTrailer`-ի հետ միասին
- Մեկ անգամի ընդարձակված կարդալի զրկված սխալ դրականներ. `PackIndexRef::locate`-ը և վեկտորային խմբային ինտերֆեյս `locate_batch`-ը կայուն ժամանակում տալիս են ընդարձակված կարդալի հնարավոր տիրույթ, `decode_needle_record`-ը ամուր ստուգում է համարը, երկարությունը և CRC32C-ն, ոչ առկա բանալին չի վերադարձնում սխալ դրական
- Զրկված կոպիավորման ամբողջական թերթի վերապատկեր. `PackView`-ը ապահովում է համարով կարդալը և հաջորդական ստուգման իտերատոր
- Որոշված վերականգնման պլանավորում. `CompactionPicker`-ը ընտրում է թերթները IO բյուջեի մեջ՝ ժամանցի արդյունավետության աճման, վերականգնվող բայտերի ավելացման և թերթի համարի աճման հաջորդականությամբ
- Զրկված `unsafe` իրեալացում, աջակցում է `no_std` + `alloc`

## Օգտագործման ցուցադրություն

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 բայտի հավասարեցումով փոքր ինքնուրույթների փաթեթավորում։
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Զրկված կոպիավորման ամբողջական թերթի ընթերցում իսպոնիմում։
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Հիմնված հետամասն բլոկի և նմուշակի վրա հեռու մեկ անգամի ընդարձակված կարդալի իմպլեմենտացիա։
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Որոշված ընտրություն վերականգնման նկատմամբ նախատեսված փաթեթավորված թերթերի համար։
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

## Ինտերֆեյսի նկարագրություն

- `PackBuilder`. Ավելացնում է փոքր ինքնուրույթներ և ապահովում է անփոփոխ բայտային հաջորդականություն, ներառյալ մարմինը, հետամասն նմուշակը և հետամասն բլոկը
- `PackTrailer`. 48 բայտանոց հաստատված հետամասն բլոկի կոդավորում/դեկոդավորում, ստուգում է magic թվանշանը, տարբերակը, պահպանված բիթերը, հավասարեցումը և CRC32C-ն
- `PackIndexRef`. Զրկված կոպիավորման վերապատկեր, օգտագործում է միայն հետամասն բլոկը և հետամասն նմուշակը, ապահովում է `locate` և `span_at_phys`
- `PackView` և `PackIter`. Ամբողջական փաթեթավորված թերթի զրկված կոպիավորման վերապատկեր և հաջորդական ստուգման իտերատոր
- `decode_needle_record`. Ստուգում է մեկ հեռու ընդարձակված կարդալի վերադարձված համարը, երկարությունը և CRC32C-ն
- `CompactionPicker`, `CompactionPolicy` և `PackStat`. Վիճակազրկված վերականգնման թերթ-ընտրության պլանավորիչ
- `Error`. Կառուցման, մեկնաբանման և ստուգման սխալների էնումերացիա, իրեալացնում է `Display` և `core::error::Error`
