# blob_pack

Bibliotecă de volume imutabile împachetate, destinată stocării obiectelor din fișiere numerose mici și jurnalelor cheie-valoare, implementată în Rust sigur și pur, cu suport pentru `no_std`. Combină [ptr_mph](https://crates.io/crates/ptr_mph) cu [eliasfano](https://crates.io/crates/eliasfano) pentru a construi un index compact de coadă, asigurând prin CRC32C dublu integritatea citirilor de interval unic și zero fals-pozitive.

Unifică mii de fișiere mici la limite de aliniere în volume imutabile împachetate, eliminând overhead-ul masiv de inode-uri din sistemul de fișiere subiacent și oferind un planificator de selecție a volumelor pentru recuperarea spațiului amplificat, complet fără stare.

## Caracteristici

- Scriere prin adăugare aliniată: `PackBuilder` suportă aliniere la puteri ale lui doi, de la 64 de octeți până la 64 KiB, încapsulând pentru fiecare intrare antetul de verificare (număr de ordine, lungime și CRC32C)
- Index compact de coadă: reutilizează hashing-ul perfect minim din [ptr_mph](https://crates.io/crates/ptr_mph) și codificarea deplasărilor monotone din [eliasfano](https://crates.io/crates/eliasfano), alături de un `PackTrailer` de 48 de octeți cu verificare dublă CRC32C prin slicing-by-8
- Zero fals-pozitive la citirea de interval unică: `PackIndexRef::locate` și interfața vectorizată în lot `locate_batch` returnează în timp constant intervalele candidate pentru citirea de interval, iar `decode_needle_record` validează strict numărul de ordine, lungimea și CRC32C, astfel încât o cheie inexistentă nu produce un fals-pozitiv
- Vizualizare a întregului volum fără copiere: `PackView` oferă citire după număr de ordine și iterator pentru verificare secvențială
- Planificare deterministă a recuperării: `CompactionPicker` selectează volumele în limita bugetului de I/O, ordonate crescător după rata de supraviețuire, descrescător după octeții recuperabili și crescător după numărul volumului
- Implementare fără `unsafe`, cu suport pentru `no_std` plus `alloc`

## Exemplu de utilizare

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Împachetează obiecte mici cu o aliniere de 64 de octeți.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Interoghează o vizualizare a întregului volum fără copiere în memorie.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simulează o citire de interval unică de la distanță pe baza blocului de coadă și a indexului.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Selectează determinist volumele împachetate destinate compactării și recuperării.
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

## Descrierea interfețelor

- `PackBuilder`: adaugă obiecte mici și generează o secvență imutabilă de octeți conținând corpul, indexul de coadă și blocul de coadă
- `PackTrailer`: codificare și decodificare a blocului de coadă fix de 48 de octeți, cu verificare a semnăturii magice, versiunii, biților rezervați, alinierii și CRC32C
- `PackIndexRef`: vizualizare fără copiere care preia doar blocul de coadă și indexul de coadă, oferind `locate` și `span_at_phys`
- `PackView` și `PackIter`: vizualizare fără copiere a întregului volum împachetat și iterator pentru verificare secvențială
- `decode_needle_record`: validează numărul de ordine, lungimea și CRC32C returnate pentru o singură citire de interval de la distanță
- `CompactionPicker`, `CompactionPolicy` și `PackStat`: planificator fără stare pentru selecția volumelor în scopul recuperării
- `Error`: enumerare de erori pentru construcție, analiză și verificare, care implementează `Display` și `core::error::Error`
