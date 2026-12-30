# blob_pack

Çînara qatimê têrkirî yê bê guhêztin ji bo anbarê obîjan ên bi hezaran perçeyên piçûk û tomarên kîlîm-değer, ji Rust-a erênî û saf hatiye çêkirin û piştgiriya `no_std` dide. Bi [ptr_mph](https://crates.io/crates/ptr_mph) û [eliasfano](https://crates.io/crates/eliasfano) indeksa paşîn a zêr be dayî, bi CRC32C-a ducar ewlehiya xwendina navbera yekser û serêfakehiya sifirê misoger dike.

Bi hezaran perçeyên piçûk li ser sînorên heman ve wekî qatimê têrkirî yê tenê-xwendinê têne yekkirin, lêstura inode-yan a mezin a sîstema bîranînê ya bingehîn tê jêbirin, û planberê hilbijartina qatim ji bo sererûkirina mezinbûna cihê ya bê rewşî tê peyda kirin.

## Taybetmendiyan

- Zêdekirina heman: `PackBuilder` hemanbiriya birîndar ji 64 byte heya 64 KiB piştgirî dike, serê nirxandinê bi CRC32C, dirêjî û hejmarê ji bo her tomarekê tevlî dike
- Indeksa paşîn a zêr: Vekarîna [ptr_mph](https://crates.io/crates/ptr_mph) (hash-a minimal a bêkêmasî) û [eliasfano](https://crates.io/crates/eliasfano) (kodkirina veguherîna monoton), bi `PackTrailer` 48-byteî ve ducar slicing-by-8 CRC32C tê misoger kirin
- Xwendina navbera yekser bi serêfakehiya sifir: `PackIndexRef::locate` û navsera kom-a vektorî `locate_batch` di dema sabit de navberên kanda yê xwendina navberê dayînin, `decode_needle_record` hejmar, dirêjî û CRC32C bi tundî dinirxîne; kîlîmên ne-mevjûd wekî serêfakehî nayên dîyar kirin
- Berheva qatimê tevahî bê kopye: `PackView` xwendina li gor hejmarê û îteratorê nirxandina bi rêzî pêşkêşî dike
- Plankirina sererûkirinê ya diyarker: `CompactionPicker` qatiman li gor rêjeya zindîbûnê bi rêzeya bilindbûnê, byte-ên sererûkirinê bi rêzeya daketinê û hejmarê qatimê bi rêzeya bilindbûnê di nav budceta IO de dihilbijêre
- Karanîna bê `unsafe`, piştgiriya `no_std` û `alloc` dide

## Nîşandana bikaranînê

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Qatimkirina obîjan ên piçûk bi hemanbiriya 64 byte.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Berheva qatimê tevahî bê kopye ji bo pirs û bersiv.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simulasyona xwendina navbera yekser a dûr li ser paşê û indeksê.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Hilbijartina diyarker a qatimên ji bo sererûkirina kompaktkirinê.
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

## Ravekirina navseran

- `PackBuilder`: zêdekirina obîjan ên piçûk û çêkirina rêzeya byte-yan a bê guhêztin ku cism, indeksa paşîn û paşê dihewîne
- `PackTrailer`: kodkirin û vekodkirina paşê sabît 48-byteî, nirxandina jimarka bingehîn, versiyon, cihên veşartî, hemanbiriya û CRC32C
- `PackIndexRef`: berheva bê kopya ku tenê paşê û indeksa paşîn dizane, `locate` û `span_at_phys` pêşkêşî dike
- `PackView` û `PackIter`: berheva qatimê tevahî têrkirî bê kopye û îteratorê nirxandina bi rêzî
- `decode_needle_record`: nirxandina hejmar, dirêjî û CRC32C ya yek xwendina navbera dûr a hatî vegerandin
- `CompactionPicker`, `CompactionPolicy` û `PackStat`: planberê bê rewşî yê hilbijartina qatim ji bo sererûkirinê
- `Error`: rêzeya xeletî ji bo çêkirin, vekirin û nirxandin, `Display` û `core::error::Error` tê çêkirin
