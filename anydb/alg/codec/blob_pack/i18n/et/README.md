# blob_pack

Pakitud rullide kirjastek massiliste väikeste failide objektide salvestuse ja väärtusvõtme logide jaoks, muudetamatu, puhtalt ohutut Rusti ja `no_std`-t toetav. Kasutab [ptr_mph](https://crates.io/crates/ptr_mph) ja [eliasfano](https://crates.io/crates/eliasfano) kompaktse lõppindeksi ehitamiseks ning tagab ühe ulatusliku lugemise terviklikkuse ja null valepositiive kaksik CRC32C kaudu.

Liidab kümni tuhandete väikeste failide ümardatud piiridega ainult lugemiseks pakitud rullideks, eemaldab alusfailisüsteemi massilised inode-kulud ning pakub puhtalt olekuvaba ruumi suurenemise vabastamise rullivaliku planeerija.

## Omadused

- Ümardatud lisakirjutamine: `PackBuilder` toetab 64 baadist 64 KiB-ni kahe astme järgi ümardust, koodib iga kirje numbri, pikkuse ja CRC32C kontrollpoe
- Kompaktne lõppindeks: kasutab uuesti [ptr_mph](https://crates.io/crates/ptr_mph) minimaalset täiuslikku räbitamist ja [eliasfano](https://crates.io/crates/eliasfano) monotoonset nihkekodeerimist, koos 48-baadise `PackTrailer` kahekordse slicing-by-8 CRC32C kontrolliga
- Ühe ulatusliku lugemise null valepositiive: `PackIndexRef::locate` ja vektoriseeritud hulgaliides `locate_batch` annavad konstandiajaga kandidaat-ulatuse lugemisvahemiku, `decode_needle_record` kontrollib rangelt numbrit, pikkust ja CRC32C-t, olematu võti ei tagasta valepositiivi
- Nullkoopiale kogu rulli vaade: `PackView` pakub numbri järgi lugemist ja järjestikust kontrolli iteraatorit
- Detsistmine vabastamise planeerimine: `CompactionPicker` valib rulle IO eelarves elulekuse tõusvas, vabastatavate baitide kahanes ja rullinumbri tõusvas järjestuses
- Null `unsafe` teostus, toetab `no_std`-i ja `alloc`-i

## Kasutusnäide

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Paki väikesed objektid 64 baadi järgi ümardatult.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Mälu nullkoopiale kogu rulli vaade päring.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simuleeri kaugulatusliku ühe lugemist lõppbloki ja indeksi põhjal.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Määra kindlalt vabastamiseks surutav pakitud rull.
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

## Liidese kirjeldus

- `PackBuilder`: liida väikesi objekte ja loo muudetamatu baadijad, mis sisaldab sisu, lõppindeksi ja lõppblokki
- `PackTrailer`: 48-baadise fikseeritud lõppbloki kodeerimine ja dekodeerimine, kontrollib väärtust, versiooni, reserveeritud bite, ümardust ja CRC32C-t
- `PackIndexRef`: nullkoopiale vaade, mis laenab ainult lõppblokki ja lõppindeksi, pakub `locate` ja `span_at_phys`
- `PackView` ja `PackIter`: tervikliku pakitud rulli nullkoopiale vaade ja järjestikune kontrolli iteraatotri
- `decode_needle_record`: kontrollib ühe kaugulatusliku lugemise tagasiantud numbrit, pikkust ja CRC32C-t
- `CompactionPicker`, `CompactionPolicy` ja `PackStat`: olekuvaba vabastamise rullivaliku planeerija
- `Error`: ehitamise, parsimise ja kontrolli veadetaandid, teostab `Display` ja `core::error::Error`
