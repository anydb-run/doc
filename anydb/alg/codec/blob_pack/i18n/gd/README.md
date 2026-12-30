# blob_pack

Libraraidh bholamaichean pacaichte neo-atharraichte airson stòradh oibseact faidhlichean beaga air sgèile mhòr is logaichean eilean is luach, gnàthaichte ann an Rust sàbhailte gu tur le taic do `no_std`. A' cothlachadh [ptr_mph](https://crates.io/crates/ptr_mph) is [eliasfano](https://crates.io/crates/eliasfano) gus clàr-innse dheireannach dùmha a thogail, le dùbailte CRC32C a' dearbhadh iomlanachd leughadh aon-raon is gun mhear-fhallach.

A' cur còmhla mòran mhìle sgarra beag air crìochan cothromachaidh gu bholamaichean pacaichte leughadh-a-mhàin, a' cur às do chosg mòr inode an t-siostam faile far-ùire, is a' toirt planaire taghaidh bholam ath-chuairteachaidh meudachadh-fànaidh gun inbhead gu tur.

## Feartan

- Sgrìobhadh cur-ris cothromach: tha `PackBuilder` a' toirt taic do chothromachadh cumhachd-dà bho 64 bhiat gu 64 KiB, a' gineachalainn ceann deuchainn àireamhach, faidhle is CRC32C airson gach aonad
- Innleachd dheireannach ciùin: a' cleachdadh a-rithist [ptr_mph](https://crates.io/crates/ptr_mph) hash minimal perfect is [eliasfano](https://crates.io/crates/eliasfano) codachadh sgaoilean monotonach, còmhla ri deuchainn dùbailte slicing-by-8 CRC32C 48 bhiat `PackTrailer`
- Gun mhear-fhallach ann an leughadh-raon singilte: tha `PackIndexRef::locate` is eadar-aghaidh baidse vectorach `locate_batch` a' toirt earrannan leughadh-raon roghnach ann an ùine cunbhalach, tha `decode_needle_record` a' dearbhadh gu teann àireamhach, faidhle is CRC32C, chan till eileanan nach eil ann mear-fhallach
- Sealladh bholam slàn gun chopian: tha `PackView` a' toirt leughadh a rèir àireamhach is iterator dearbhadh sreabhaich
- Planaire ath-chuairteachaidh cinnteach: tha `CompactionPicker` a' taghadh bholamaichean taobh a-staigh buidseit IO a rèir ìre a bhith beò a' dol suas, bhiatan a ghabhas ath-chuairteachadh a' dol sìos, is àireamh bholam a' dol suas
- Gnàthachadh gun `unsafe` sam bith, a' toirt taic do `no_std` is `alloc`

## Sealladh cleachdaidh

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Pacadh sgàthan beaga air cothromachadh 64 bhiat.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Sealladh bholam slàn ann an cuimhne gun chopian.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // A' dèanamh mion-ainmichte leughadh-raon farsaing dhìreach stèidhichte air a' dheireadh is an innleachd.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // A' taghadh gu cinnteach bholamaichean pacaichte ri compact ath-chuairteachaidh.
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

## Mìneachadh eadar-aghaidh

- `PackBuilder`: A' cur ris sgàthan beaga is a' gineachdainn sreath bhiat neo-atharraichte a chumais prìomh-shusbaint, innleachd dheireannach is deireadh
- `PackTrailer`: Decoding agus coding deireadh stèidhichte 48 bhiat, a' dearbhadh àireamh mhaig, dreach, bitichean cùmra, cothromachadh is CRC32C
- `PackIndexRef`: Sealladh gun chopian stèidhichte air a' dheireadh is an innleachd dheireannach a-mhàin, a' toirt `locate` is `span_at_phys`
- `PackView` is `PackIter`: Sealladh gun chopian air a' bholam pacaichte slàn is iterator dearbhadh sreabhaich
- `decode_needle_record`: A' dearbhadh àireamhach, faidhle is CRC32C a thilleas leughadh-raon farsaing dhìreach
- `CompactionPicker`, `CompactionPolicy` is `PackStat`: Planaire taghaidh bholam ath-chuairteachaidh gun inbhead
- `Error`: Enum cùmra airson mearachdan togail, parsadh is deuchainn, a' cur an gnìomh `Display` is `core::error::Error`
