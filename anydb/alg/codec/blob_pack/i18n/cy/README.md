# blob_pack

Llyfrgell gylchoedd gylchdarn annewn ar gyfer storio gwrthrychau o nifer enfawr o ffeiliau bach a logi allwedd-gwerth; gweithrediad Rust ddiogel pur sy'n cefnogi `no_std`. Yn cyfuno [ptr_mph](https://crates.io/crates/ptr_mph) a [eliasfano](https://crates.io/crates/eliasfano) i adeiladu mynegai ol dwyn, gyda dilysu CRC32C dyblyg i sicrhau cyfanrwydd darlleniadau amredau unigol heb geryddiadau ffug.

Mae'n cyfuno miloedd o ffeiliau bach mewn cylchoedd gylchdarn yn unig i darllen ar ffiniau cyfateb, gan ddileu arswyd inode enfawr y system ffeiliau sylfaenol, ac yn darparu cynllunydd dewis cylch ddatgyrchu ehangu gofod diwediol pur.

## Nodweddion

- Sgrifennu ychwanegol gyda chyfateb: mae `PackBuilder` yn cefnogi cyfateb pŵer dau o 64 beit i 64 KiB, gan wrappio rhif drefn, hyd a phenyn dilysu CRC32C ar gyfer pob cofnod
- Mynegai ol dwyn: yn ailddefnyddio hash perffaith ffiniaeth [ptr_mph](https://crates.io/crates/ptr_mph) a chodiad gollyniad ungyfeiriadol [eliasfano](https://crates.io/crates/eliasfano), gyda prifad 48 beit `PackTrailer` a dilysu CRC32C slicing-by-8 dyblyg
- Dim canlyniadau ffug ar darllen amredau unigol: mae `PackIndexRef::locate` a rhyngwyneb grŵp wedi'i fecytoreiddio `locate_batch` yn rhoi cyfyngau darllen amredau posib mewn amser cyson; mae `decode_needle_record` yn dilysu rhif drefn, hyd a CRC32C yn ofalus, ac nid yw allweddion anniladwy yn dychwelyd canlyniadau ffug
- Golygfa cylch llawn heb gopïo: mae `PackView` yn darparu darlleniadau yn ôl rhif drefn ac iterydd dilysu secwensiol
- Cynllunio ddatgyrchu pennu: mae `CompactionPicker` yn dewis cylchoedd yn ôl cyfradd goroesiad yn gynyddol, bytiau ddatgyrchadwy yn ddisgynol a rhif cylch yn gynyddol o fewn budged IO
- Gweithrediad heb `unsafe` yn llawn, yn cefnogi `no_std` gyda `alloc`

## Dangos defnydd

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Pacio gwrthrychau bach ar gyfateb 64 beit.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Golygfa cylch llawn heb gopïo mewn storio mewnol am gofynion.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Symleiddio darllen amredau unigol pell yn seiliedig ar y bloc ol a'r mynegai.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Dewis cylchoedd gylchdarn ar gyfer cydfwysiad ddatgyrchu'n bennu.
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

## Disgrifiad ryngwynebau

- `PackBuilder`: mae'n ychwanegu gwrthrychau bach ac yn cynhyrchu dilyniad byt annewn sy'n cynnwys y corff, mynegai ol a bloc ol
- `PackTrailer`: codiad a dadgodiad bloc ol sefydlog 48 beit, yn dilysu rhif ffagig, fersiwn, bitiau cadw, cyfateb a CRC32C
- `PackIndexRef`: golygfa heb gopïo sy'n dim ond bori'r bloc ol a'r mynegai ol, yn darparu `locate` a `span_at_phys`
- `PackView` a `PackIter`: golygfa heb gopïo o gylch gylchdarn cyflawn ac iterydd dilysu secwensiol
- `decode_needle_record`: yn dilysu rhif drefn, hyd a CRC32C a ddychwelir gan ddarllen amredau pell unigol
- `CompactionPicker`, `CompactionPolicy` a `PackStat`: cynllunydd dewis cylch ddatgyrchu diwediol
- `Error`: enyn gwall adeiladu, dadansoddi a dilysu, yn gweithredu `Display` a `core::error::Error`
