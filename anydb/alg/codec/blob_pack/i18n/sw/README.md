# blob_pack

Maktaba ya vifurushi visivyobadilika kwa ajili ya uhifadhi wa vitu vya faili ndogo nyingi na kumbukumbu za ufunguo-thamani; utekelezaji wa Rust salama tulivu unaounga mkono `no_std`. Inaunganisha [ptr_mph](https://crates.io/crates/ptr_mph) na [eliasfano](https://crates.io/crates/eliasfano) kujenga fahirisi ndefu iliyo ngumu ya mwisho, na kupitia CRC32C mara mbili hujihakikisha ukamilifu wa usomaji mmoja wa masafa na kutokuwa na matokeo chanya potofu.

Inachanganya maelfu ya faili ndogo kuwa vifurushi visivyoweza kuandikwa kulingana na mipaka ya ulinganishaji, huondoa gharama kubwa za inode za mfumo wa faili wa chini, na kutoa mpang

## Sifa

- Kuongeza kwa mlinganyo: `PackBuilder` inaruhusu mlinganyo wa nguvu ya pili kutoka baiti 64 hadi 64 KiB, ikifunga kila rekodi kwa nambari, urefu na kichwa cha uhakiki wa CRC32C
- Indeksi ya mwisho iliyounganishwa: inarudisha [ptr_mph](https://crates.io/crates/ptr_mph) heishi ya kikamilifu ndogo na [eliasfano](https://crates.io/crates/eliasfano) muundo wa usogezi wa monotoni, pamoja na sehemu ya mwisho ya baiti 48 `PackTrailer` yenye uhakiki wa CRC32C wa slicing-by-8 mara mbili
- Usoma wa kikwango mmoja bila matokeo ya uongo: `PackIndexRef::locate` na kifaa cha kundi cha vekta `locate_batch` zinatoa vikwango vya uchaguzi wa kusoma kwa muda wa mara, `decode_needle_record` huhakiki kwa mkali nambari, urefu na CRC32C; kimu cha kutokuwepo hakitolei matokeo ya uongo
- Onyesho la kitufe kamili bila nakala: `PackView` inatoa kusoma kwa nambari na iterative ya uhakiki wa mpanga
- Mepya ya ukusanyaji ya uthibitisho: `CompactionPicker` inachagua vitufe kwa mpangilio wa kiwango cha uwepo (kutanda), baiti zinazoweza kukusanywa (kutandaza) na nambari ya kitufe (kutanda) ndani ya bajeti ya IO
- Uundaji bila `unsafe`, inaruhusu `no_std` pamoja na `alloc`

## Mfano wa Matumizi

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Kupakia vitu vidogo kwa mlinganyo wa baiti 64.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Utafutaji wa onyesho la kitufe kamili kwa RAM bila nakala.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Kusimulia usoma wa kikwango mmoja wa mbali kikiingiliana na sehemu ya mwisho na indeksi.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Kuchagua kwa uthibitisho kitufe kilichopakwa kinachotarajiwa kukusanywa.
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

## Maelezo ya Kifaa

- `PackBuilder`: kuongeza vitu vidogo na kutengeneza mfululizo wa baiti usiobadilika unaojumuisha maudhi, indeksi ya mwisho na sehemu ya mwisho
- `PackTrailer`: kunata na kufafanua sehemu ya mwisho iliyo imara ya baiti 48, huhakiki namba ya jadi, toleo, biti zilizohifadhiwa, mlinganyo na CRC32C
- `PackIndexRef`: onyesho bila nakala linalotumia tu sehemu ya mwisho na indeksi ya mwisho, linalotoa `locate` na `span_at_phys`
- `PackView` na `PackIter`: onyesho la kitufe kilichopakwa kamili bila nakala na iterative ya uhakiki wa mpanga
- `decode_needle_record`: kuhakiki nambari, urefu na CRC32C zinazotolewa na usoma wa kikwango mmoja wa mbali
- `CompactionPicker`, `CompactionPolicy` na `PackStat`: mpanga wa chaguo la vitufe kwa ukusanyaji usiobadilika hali
- `Error`: orodha ya makosa ya kujenga, kufafanua na kuhakiki, inayojamii `Display` na `core::error::Error`
