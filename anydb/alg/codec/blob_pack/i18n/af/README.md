# blob_pack

'n Onveranderbare ingepakte-veld-boek vir objekstoring van massiewe klein lêers en sleutel-waarde-logboeke, 'n suiwer veilige Rust-implementasie wat `no_std` ondersteun. Kombineer [ptr_mph](https://crates.io/crates/ptr_mph) en [eliasfano](https://crates.io/crates/eliasfano) om 'n kompakte stertgeïndekseerde indeks te bou, met dubbele CRC32C wat die integriteit en nullevalsposities van 'n enkele reekslees verseker.

Sluit honderdduisende klein lêers binne lynbegrenslêes saam in slegs-lees ingepakte velde uit, elimineer die massiewe inode-koste van die onderliggende lêerstelsel, en verskaf 'n suiwer toestandsvrye spasievergrotting-herwinningsveldplanner.

## Kenmerke

- Lyngebaseerde aanvang-skrywing: `PackBuilder` ondersteen mag-van-twee-lyning van 64 byte tot 64 KiB, en omsluit elke inset met 'n identifikasienommer, lengte en CRC32C kontrolesom-opskrif
- Kompakte stertgeïndekseerde indeks: hergebruik [ptr_mph](https://crates.io/crates/ptr_mph) minimum-perfekte hasj en [eliasfano](https://crates.io/crates/eliasfano) monotoon-verskuiwing-anker, saam met 'n 48-byte `PackTrailer` dubbel slicing-by-8 CRC32C-verifikasie
- Nul valsposities by 'n enkele reekslees: `PackIndexRef::locate` en die vektoriseerde batch-koppelvlak `locate_batch` lewer kandidaat-reekslees-intervalle in konstante tyd; `decode_needle_record` verifieer streng die nommer, lengte en CRC32C, en nie-ontwerende sleutels sal geen vals-positiewe teruggee nie
- Zero-kopie-heelte-veld-aansig: `PackView` verskaf lees-volgens-nommer en volgorde-verifikasie-iterateurs
- Bepaalde herwinningsbeplanning: `CompactionPicker` kies velde binne die IO-begroting volgens stygende oorlewering, dalende herwinbare byte en stygende veldommer
- Nul `unsafe`-implementasie, ondersteun `no_std` saam met `alloc`

## Gebruikdemo

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Pak klein voorwerpe met 64-byt-lyning in.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Geheue-zero-kopie-heelte-veld-aansig-navrae.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simuleer 'n afgeleë enkele reekslees op basis van stertblok en indeks.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Bepaalde keuse van ingepakte velde wat herwin en gecomprimeer moet word.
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

## Koppelvlakbeskrywing

- `PackBuilder`: voeg klein voorwerpe by en genereer 'n onveranderbare byte-reeks wat liggaam, stertgeïndekseerde indeks en stertblok bevat
- `PackTrailer`: 48-byte vas stertblok-anker/ontanker, verifieer magiesnommer, weergawe, voorbehoude bits, lynning en CRC32C
- `PackIndexRef`: 'n zero-kopie-aansig wat slegs stertblok en stertgeïndekseerde indeks leen, verskaf `locate` en `span_at_phys`
- `PackView` en `PackIter`: zero-kopie-aansig van 'n volledige ingepakte veld saam met volgorde-verifikasie-iterateurs
- `decode_needle_record`: verifieer die nommer, lengte en CRC32C wat deur 'n enkele afgeleë reekslees teruggegee word
- `CompactionPicker`, `CompactionPolicy` en `PackStat`: toestandsvrye herwinningsveldplanner
- `Error`: bou-, ontleed- en verifikasiefout-opstelling, implementeer `Display` en `core::error::Error`
