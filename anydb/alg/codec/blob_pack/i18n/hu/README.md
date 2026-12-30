# blob_pack

Nagyszámú apró fájlból álló objektumtárolóknak és kulcs-érték naplóknak szánt, nem módosítható csomagolt kötetekre épülő könyvtár, tisztán biztonságos Rust megvalósítás `no_std` támogatással. A [ptr_mph](https://crates.io/crates/ptr_mph) és [eliasfano](https://crates.io/crates/eliasfano) kombinációjából kompakt végindex készül, a kettős CRC32C pedig egyetlen tartományos leolvasás integritását és zérus hamis pozitívját biztosítja.

Több tízezer apró fájlt igazított határok mentén egyesít csak olvasható csomagolt kötetbe, kiküszöböli az alapszintű fájlrendszer tömeges inode-igényét, és tisztán állapotmentes, területfelhasználás-növekedés miatti visszanyeréshez köteteket választó tervezőt kínál.

## Funkciók

- Igazított hozzáfűvés: a `PackBuilder` 64 bájttól 64 KiB-ig terjedő 2-nek hatványos igazítást támogat, és bejegyzésenként azonosítóval, hosszal és CRC32C ellenőrzőfejlécet lát el.
- Kompakt végindex: a [ptr_mph](https://crates.io/crates/ptr_mph) minimális tökéletes hash-ét és az [eliasfano](https://crates.io/crates/eliasfano) monoton eltolási kódolását újrahasznosítja, 48 bájtos `PackTrailer` és kettős slicing-by-8 CRC32C ellenőrzéssel.
- Egyetlen tartományos leolvasás zérus hamis pozitívval: a `PackIndexRef::locate` és a vektorizált tömeges interfész `locate_batch` állandó időben jelölt tartományos leolvasási intervallumokat ad, a `decode_needle_record` pedig szigorúan ellenőrzi az azonosítót, a hosszt és a CRC32C-t; nem létező kulcs esetén hamis pozitív nem adódik.
- Másolást nem igénylő teljes kötetnézet: a `PackView` azonosító szerinti leolvasást és sorrendes ellenőrző iterátort biztosít.
- Determinisztikus visszanyerési tervezés: a `CompactionPicker` IO-költségkereten belül a köteteket életben maradási arányuk szerint növekvő, visszanyerhető bájtszám szerint csökkenő és kötegszám szerint növekvő sorrendben választja.
- Zérus `unsafe` megvalósítás, `no_std` és `alloc` támogatásával.

## Használati demonstráció

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // 64 bájthoz igazítva apró objektumokat csomagol.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Memóriában másolást nem igénylő teljes kötetnézetes lekérdezés.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // A végblokk és az index alapján távoli egyetlen tartományos leolvasás szimulálása.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Determinisztikusan kijelöli a visszanyeréshez tömörítendő csomagolt köteteket.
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

## Interfész ismertetés

- `PackBuilder`: apró objektumok hozzáfűzése, valamint a test, a végindex és a végblokk tartalmú, nem módosítható bájtsorozat generálása.
- `PackTrailer`: 48 bájtos fix végblokk kódolása/dekódolása; ellenőrzi a varázsszámot, a verziót, a fenntartott biteket, az igazítást és a CRC32C-t.
- `PackIndexRef`: a végblokk és a végindex kölcsönzésén alapuló, másolást nem igénylő nézet; a `locate` és a `span_at_phys` felületet biztosítja.
- `PackView` és `PackIter`: a teljes csomagolt kötet másolást nem igénylő nézete és sorrendes ellenőrző iterátora.
- `decode_needle_record`: egyetlen távoli tartományos leolvasás válaszában visszaküldött azonosító, hossz és CRC32C ellenőrzése.
- `CompactionPicker`, `CompactionPolicy` és `PackStat`: állapotmentes, visszanyeréshez köteteket választó tervező.
- `Error`: építési, elemzési és ellenőrzési hibatípus-enum, amely a `Display` és a `core::error::Error` vonalat implementálja.
