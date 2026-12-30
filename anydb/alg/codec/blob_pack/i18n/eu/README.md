# blob_pack

Fitxategi txiki multzo handietako objektu-biltegiratzerako eta kate-baloio egunkarien kasurako bolumen-pakete aldagabeen liburutegia; Rust seguru garbiaz inplementatua, `no_std` onartzen duena. [ptr_mph](https://crates.io/crates/ptr_mph) eta [eliasfano](https://crates.io/crates/eliasfano) konbinatuta indexu atzekoak eta estuak eraikitzen dira, eta CRC32C bikoitzak irakurketa-eremu bakarraren integritatea eta faltsu positikorik ez izatea bermatzen du.

Milaka fitxategi txiki alineazio-mugatan bolumen-pakete irakurgarri bakanoetan elkartzen dira, oinarrizko fitxategi-sistemaren inode kopuru handiko kostua ezabatuz, eta espazio-amplifikazioa berreskuratzeko bolumen aukerapen irdailu egoera-gabe puru bat ematen du.

## Ezaugarriak

- Alineaziozko gehitze-errota: `PackBuilder`-ek 64 byte-tik 64 KiB-ra 2ren potentziako alineazioa onartzen du, eta sarrera bakoitza zenbaki-ordenarekin, luzerarekin eta CRC32C egiaztapen goiburarekin inguratzen du
- Indexu atzeko estua: [ptr_mph](https://crates.io/crates/ptr_mph) perfektu minimu hasha eta [eliasfano](https://crates.io/crates/eliasfano) desplazamendu monotonikoen kodeketa berrerabiliz, 48 byteen `PackTrailer` bikoiztu slicing-by-8 CRC32C egiaztapenarekin
- Irakurketa-eremu bakarraren faltsu positikorik ez: `PackIndexRef::locate` eta bektoreztatutako artefeka interfazea den `locate_batch` denbora konstantean irakurketa-eremu hautagaiak ematen dituzte, `decode_needle_record`-k zenbaki-ordena, luzera eta CRC32C zorrotz egiaztatzen ditu, eta ez dauden gak ez dira faltsu positibo gisa itzultzen
- Kopiatzerik gabeko bolumen osoko begirada: `PackView`-k zenbaki-ordenez irakurketak eta ordena egiaztapen iteratzaileak ematen ditu
- Berreskuraketa irdailu zehatza: `CompactionPicker`-k IO aurrekontuan bolumenak hautatzen ditu bizirik egoteko tasaren gorakada, berreskuragarri diren byteen beherakada eta bolumen-zenbakiaren gorakada ordenan
- `unsafe` erabilerik gabeko inplementazioa, `no_std` eta `alloc` onartzen dituena

## Erabilera-erakusketak

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 bytetako alineazioz objektu txikiak paketeztatu.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Memorian kopiatzerik gabeko bolumen osoko begirada-bilaketa.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Atzeko bloka eta indexua oinarritzat harturik, urruneko irakurketa-eremu bakarra simula.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Zehaztasunez hautatu bolumen-paketeak berreskuratzeko eta konpaktatzeko.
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

## Interfaze-azalpenak

- `PackBuilder`: objektu txikiak gehitzen ditu eta gorputza, indexu atzekoa eta atzeko bloka dituen bit-doen sekuentzia aldagarri ezina sortzen du
- `PackTrailer`: 48 bytetako atzeko bloka finkoaren kodeketa eta deskodeketa; magika-zenbakia, bertsioa, bit gordeta, alineazioa eta CRC32C egiaztatzen ditu
- `PackIndexRef`: atzeko bloka eta indexu atzekoa baino ez dituen kopiatzerik gabeko begirada bat; `locate` eta `span_at_phys` eskaintzen ditu
- `PackView` eta `PackIter`: bolumen-pakete osorako kopiatzerik gabeko begirada eta ordena egiaztapen iteratzaileak
- `decode_needle_record`: irakurketa-eremu urrun bakarrak itzultzen duen zenbaki-ordena, luzera eta CRC32C egiaztatzen du
- `CompactionPicker`, `CompactionPolicy` eta `PackStat`: berreskuraketa bolumen aukerapen irdailu egoera-gabeak
- `Error`: eraikitze-, azterketa- eta egiaztapen-erroen enumera; `Display` eta `core::error::Error` inplementatzen ditu
