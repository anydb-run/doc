# blob_pack

Knjižnica nepromenljivih pakiranih zvitkov za shranjevanje objektov z velikim številom majhnih datotek in za dnevnikovanje ključ–vrednost; v celoti varna Rust-rešitev s podporo za `no_std`. Kombinira [ptr_mph](https://crates.io/crates/ptr_mph) in [eliasfano](https://crates.io/crates/eliasfano) za gradnjo kompaktnega končnega indeksa; dvojna CRC32C zagotavlja celovitost in nič lažnih pozitivnih odzivov pri enkratnem branju razpona.

Združi tisoče majhnih datotek po poravnanih mejah v samo-berljive pakirane zvitke, odpravi velik strošek(inode) v osnovnem datotekovnem sistemu in ponudi povsem brezstanovni načrtovalec za izbiro zvitkov za sprostitev prostorskega povečanja.

## Značilnosti

- Poravnano dodajanje: `PackBuilder` podpira potenčno poravnavo od 64 B do 64 KiB; vsak zapis nosi številko zaporedja, dolžino in CRC32C kontrolno glavo
- Kompaktni končni indeks: ponovna uporaba minimalne popolne hasirne funkcije [ptr_mph](https://crates.io/crates/ptr_mph) in monotonega kodiranja odmikov [eliasfano](https://crates.io/crates/eliasfano), v kombinaciji s 48-bajtnim `PackTrailer` in dvojnim slicing-by-8 CRC32C preverjanjem
- Nič lažnih pozitivnih odzivov pri enkratnem branju razpona: `PackIndexRef::locate` in vektorski skupinski vmesnik `locate_batch` v konstantnem času določita kandidatno razpono branja; `decode_needle_record` strogo preveri številko zaporedja, dolžino in CRC32C – ključi, ki ne obstajajo, ne povrnejo lažnega pozitivnega odziva
- Pogled celotnega zvitka brez kopiranja: `PackView` omogoča branje po številki zaporedja in zaporedni kontrolni iterator
- Določen načrt sproščanja: `CompactionPicker` v okviru IO proračuna izbere zvitke po naraščajoči stopnji preživetja, padajočem številu sprostitvenih bajtov in naraščajočem številu zvitka
- Nič `unsafe` koda, podpira `no_std` z `alloc`

## Demonstracija uporabe

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Pakiranje majhnih objektov s poravnavo na 64 B.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Poizvedba pogleda celotnega zvitka brez kopiranja v pomnilniku.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simulacija oddaljenega enkratnega branja razpona na podlagi končnega bloka in indeksa.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Določena izbira pakiranih zvitkov za sprostitveno stiskanje.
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

## Opis vmesnika

- `PackBuilder`: dodaja majhne objekte in generira nepromenljivo zaporedje bajtov z vsebino, končnim indeksom in končnim blokom
- `PackTrailer`: kodiranje in odkodiranje 48-bajtnega fiksnega končnega bloka; preverjanje čarobnega števila, različice, pridržanih bitov, poravnave in CRC32C
- `PackIndexRef`: pogled brez kopiranja, ki posodaja le končni blok in končni indeks; zagotavlja `locate` in `span_at_phys`
- `PackView` in `PackIter`: pogled celotnega pakiranega zvitka brez kopiranja in zaporedni kontrolni iterator
- `decode_needle_record`: preverja številko zaporedja, dolžino in CRC32C, ki jih vrne enkratno oddaljeno branje razpona
- `CompactionPicker`, `CompactionPolicy` in `PackStat`: brezstanovni načrtovalec za izbiro zvitkov za sproščanje
- `Error`: nalog za napake gradnje, razlage in preverjanja; implementira `Display` in `core::error::Error`
