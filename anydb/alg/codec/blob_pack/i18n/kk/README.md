# blob_pack

Аса көп шағын файлдарды объектілік сақтау мен кілт-мән журналдарына арналған өзгермейтін пакеттелген том кітапханасы; Rust тілінде таза қауіпсіздікпен жүзеге асырылған, `no_std` режимін қолдайды. [ptr_mph](https://crates.io/crates/ptr_mph) пен [eliasfano](https://crates.io/crates/eliasfano) модульдерін біріктіріп ықшам соңғы индексті құрайды, қосарлы CRC32C арқылы бір реттік ауқымды оқудың тұтастығын және нөлдік қате сигналдарды қамтамасыз етеді.

Мыңдаған шағын файлдарды сәйкестендіру шекаралары бойынша біріктіріп, тек оқуға арналған пакеттелген томдарға айналдырады, негізгі файл жүйесіндегі үлкен inode шығындарын жояды, сондай-ақ күйсіз кеңістікті кеңейту және қалпына келтіру үшін томдарды таңдау жоспарлауышын ұсынады.

## Сипаттамалар

- Сәйкестендірілген қосу жазуы: `PackBuilder` 64 байттан 64 KiB-ге дейінгі 2-нің дәрежесіне сәйкес келетін сәйкестендірулерді қолдайды, әр жазбаны нөмірмен, ұзындығымен және CRC32C тексеру басқатесігімен қаптайды
- Ықшам соңғы индекс: [ptr_mph](https://crates.io/crates/ptr_mph) модулінің ең кіші мінсіз хэшін мен [eliasfano](https://crates.io/crates/eliasfano) модулінің монотонды ығысу кодтауын қайта пайдаланады, 48 байттық `PackTrailer` және қосарлы slicing-by-8 CRC32C тексеруімен жұмыс істейді
- Бір реттік ауқымды оқуда нөлдік қате сигналдар: `PackIndexRef::locate` және векторланған топтастық интерфейс `locate_batch` кандидат ауқымды оқу аралықтарын тұрақты уақытта анықтайды, `decode_needle_record` нөмірді, ұзындықты және CRC32C-ді қатаң тексереді, жоқ кілттер үшін жалған оң нәтиже қайтармайды
- Көшірусіз бүкіл том көрінісі: `PackView` нөмір бойынша оқу және реттік тексеру итераторларын ұсынады
- Детерминирленген қалпына келтіру жоспарлауы: `CompactionPicker` тірі қалу деңгейі бойынша өсу, қалпына келтірілетін байт саны бойынша кему және том нөмірі бойынша өсу қағидасымен IO бюджеті шегінде томдарды таңдайды
- `unsafe` қолданбай жүзеге асырылған, `no_std` және `alloc` режимдерін қолдайды

## Қолдану мысалы

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 байтқа сәйкестендіріп шағын объектілерді пакеттеу.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Жадта көшірусіз бүкіл том көрінісінен деректерді іздеу.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Соңғы блок пен индексті пайдаланып, қашықтан бір реттік ауқымды оқуды модельдеу.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Қалпына келтіріп, сығып тастауға арналған пакеттелген томдарды детерминирленген түрде таңдау.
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

## Интерфейстерге түсіндірме

- `PackBuilder`: шағын объектілерді қосып, мәтіндік бөлігі, соңғы индексі және соңғы блогы бар өзгермейтін байттар тізбегін жасайды
- `PackTrailer`: 48 байттық тұрақты соңғы блокты кодтау және декодтау; сиқырлы санды, нұсқаны, сақталған биттерді, сәйкестендіруді және CRC32C-ді тексереді
- `PackIndexRef`: соңғы блок пен соңғы индексті тек қарызға алатын көшірусіз көрініс; `locate` және `span_at_phys` әдістерін ұсынады
- `PackView` және `PackIter`: толық пакеттелген томның көшірусіз көрінісі мен реттік тексеру итераторы
- `decode_needle_record`: қашықтан ауқымды оқу арқылы қайтарылған бір жазбаның нөмірін, ұзындығын және CRC32C-ін тексереді
- `CompactionPicker`, `CompactionPolicy` және `PackStat`: күйсіз қалпына келтіру үшін томдарды таңдау жоспарлауышы
- `Error`: құру, талдау және тексеру қателерінің перечисленімі; `Display` және `core::error::Error` интерфейстерін жүзеге асырады
