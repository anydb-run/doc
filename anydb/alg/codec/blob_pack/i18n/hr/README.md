# blob_pack

Knjižnica za nepromjenjive spakirane zapise namijenjena spremanju velikog broja malih datoteka i ključ-vrijednost zapisnicima, čista sigurna implementacija u Rustu uz podršku za `no_std`. Kombinira [ptr_mph](https://crates.io/crates/ptr_mph) i [eliasfano](https://crates.io/crates/eliasfano) za izradu kompaktnog indeksa u repu, a dvostruki CRC32C jamči cijelost i nula lažno pozitivnih pri jednostrukom opsežnom čitanju.

Spaja tisuće i desetine tisuća malih datoteka prema poravnatim granicama u samo za čitanje spakirane zapise, uklanjajući trošak velikog broja inoda u podložnom datotečnom sustavu i nudeći čisti bezzdržavanski planer za odabir zapisa radi oporavka prostora prilikom povećanja.

## Značajke

- Poravnano pisanje s dodavanjem: `PackBuilder` podržava poravnanje na potencije od 64 bajta do 64 KiB, zapakirajući redoslijedni broj, duljinu i CRC32C ispravnosno zaglavlje za svaki zapisi
- Kompaktni indeks u repu: ponovno korištenje minimalnog savrsenog hasha iz [ptr_mph](https://crates.io/crates/ptr_mph) i monotono kodiranje pomaka iz [eliasfano](https://crates.io/crates/eliasfano), uz dvostruku slicing-by-8 CRC32C provjeru u 48-bajtnom `PackTrailer`
- Nula lažno pozitivnih pri jednostrukom opsežnom čitanju: `PackIndexRef::locate` i vektorski batch interfejs `locate_batch` u konstantnom vremenu vraćaju kandidateske opsege za čitanje, a `decode_needle_record` strogo validira redoslijedni broj, duljinu i CRC32C — za nepostojeće ključeve ne vraćaju se lažno pozitivni rezultati
- Prikaz cijelog zapisa bez kopiranja: `PackView` omogućuje čitanje po redoslijednom broju i iterativni prikaz s redoslijednom provjerom
- Determinističko planiranje oporavka: `CompactionPicker` odabire zapise unutar IO proračuna prema rastućoj stopi preživljavanja, padajućem broju oporavljivih bajtova i rastućem broju zapisa
- Implementacija bez `unsafe`-a, podržava `no_std` uz `alloc`

## Demo korištenja

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Spakiranje malih objekata poravnano na 64 bajta.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Upit prikaza cijelog zapisa bez kopiranja u memoriji.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simulacija udaljenog jednostrukog opsežnog čitanja na temelju trajera i indeksa.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Deterministički odabir spakiranih zapisa za oporavak i kompresiju.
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

## Opis sučelja

- `PackBuilder`: dodavanje malih objekata i generiranje nepromjenjivog niza bajtova koji sadrži tijelo, indeks u repu i trajer
- `PackTrailer`: kodiranje i dekodiranje fiksne trajske komponente od 48 bajtova, validacija magijskog broja, verzije, rezerviranih bitova, poravnanja i CRC32C
- `PackIndexRef`: prikaz bez kopiranja koji posudjuje samo trajer i indeks u repu, nudi `locate` i `span_at_phys`
- `PackView` i `PackIter`: prikaz cijelog spakiranog zapisa bez kopiranja i iterativni prikaz s redoslijednom provjerom
- `decode_needle_record`: validacija redoslijednog broja, duljine i CRC32C vraćenog iz jednog udaljenog opsežnog čitanja
- `CompactionPicker`, `CompactionPolicy` i `PackStat`: bezzdržavanski planer za odabir zapisa radi oporavka
- `Error`: prebrojivi skup grešaka za izradu, parsiranje i validaciju, implementira `Display` i `core::error::Error`
