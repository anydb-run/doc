# blob_pack

Нязмяненая бібліятэка ўзбётаных томаў для аб'ектнага сховішча велізарнай колькасці малых файлаў і джэрналаў ключ-значэнне; чыста бяспечная рэалізацыя на Rust з падтрымкай `no_std`. Камбінацыя [ptr_mph](https://crates.io/crates/ptr_mph) і [eliasfano](https://crates.io/crates/eliasfano) для пабудовы кампактнага канцавага індексу; падвоены CRC32C забяспечвае цэласнасць адзіночнага чытання дыяпазону і нуль хібных спраў.

Зліццё дзясяткаў тысяч малых файлаў па мяжах выраўноўвання ў толькі-для-чытання ўзбётаныя томы, што ліквідуе велізарныя выдаткі на inode унікавай файлавай сістэмы, і прадастаўляе чыста безстанавага планіровіка выбару томаў для пераўтварэння прасторы.

## Магчымасці

- Выраўнаванае дапаўненне: `PackBuilder` падтрымлівае ступеннае выраўноўванне ад 64 байтаў да 64 KiB, паслядоўна ўключае нумар, даўжыню і загаловак праверкі CRC32C
- Кампактны канцавы індэкс: паўторнае выкарыстанне найменшага ідэальнага хэшу [ptr_mph](https://crates.io/crates/ptr_mph) і манатоннага кадавання зрухў [eliasfano](https://crates.io/crates/eliasfano), разам з 48-байтовым `PackTrailer` і падвойнай праверкай slicing-by-8 CRC32C
- Нуль хібных спраў пры адзіночным чытанні дыяпазону: `PackIndexRef::locate` і вектарызаваны групавы інтэрфейс `locate_batch` за канстантны час даюць кандыдатскія інтэрвалы чытання дыяпазону; `decode_needle_record` строга правервае нумар, даўжыню і CRC32C — несутныя ключы не вяртаюць хібных дадатных
- Прагляд без капіявання ўсяго тома: `PackView` прадастаўляе чытанне па нумары і паслядоўны правервальны ітэратар
- Дэтэрміністскае планаванне пераўтварэння: `CompactionPicker` выбірае томы па ўзрастаючым узроўні выжывання, па змяншальнай колькасці пераўтваральных байтоў і па ўзрастаючым нумары тома ў межах IO-біджэта
- Рэалізацыя без `unsafe`, падтрымка `no_std` з `alloc`

## Прыклад выкарыстання

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Узбітанне малых аб'ектаў з выраўноўваннем 64 байты.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Запыт прагляда ўсяго тома без капіявання ў памяці.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Імітацыя аддаленага адзіночнага чытання дыяпазону на аснове канцавага блока і індексу.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Дэтэрміністычны выбар узбётаных томаў для пераўтварэння і сціскання.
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

## Апісанне інтэрфейсаў

- `PackBuilder`: дадаванне малых аб'ектаў і генерацыя нязмянёнай паслядоўнасці байтоў, якая ўключае асноўны змесціва, канцавы індэкс і канцавы блок
- `PackTrailer`: кад-дыкодаванне фіксаванага 48-байтавага канцавага блока, праверка магнічнага ліку, версіі, зарэзерваваных бітаў, выраўноўвання і CRC32C
- `PackIndexRef`: прагляд без капіявання, які толькі запазічвае канцавы блок і канцавы індэкс; прадастаўляе `locate` і `span_at_phys`
- `PackView` і `PackIter`: прагляд без капіявання поўнага ўзбётанага тома і паслядоўны правервальны ітэратар
- `decode_needle_record`: праверка нумара, даўжыні і CRC32C, атрыманых ад адзіночнага аддаленага чытання дыяпазону
- `CompactionPicker`, `CompactionPolicy` і `PackStat`: безстанавы планіровік выбару томаў для пераўтварэння
- `Error`: пералік памылак пабудовы, разбору і праверкі; рэалізуе `Display` і `core::error::Error`
