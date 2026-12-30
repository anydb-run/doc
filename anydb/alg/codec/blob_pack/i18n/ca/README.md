# blob_pack

Biblioteca de vols empaquetats inmutables per a l'emmagatzematge d'objectes de grans volums de petits fitxers i registres de clau-valor, amb implementació íntegra en Rust segur i suport per a `no_std`. Combina [ptr_mph](https://crates.io/crates/ptr_mph) i [eliasfano](https://crates.io/crates/eliasfano) per construir un índex final compacte i garanteix la integritat i el zero de falsos positius en lectures d'interval úniques mitjançant CRC32C doble.

Combina desenes de milers de petits fitxers en vols empaquetats de només lectura alineats per límits, eliminant la càrrega massiva d'inodes del sistema de fitxers subjacent i proporcionant un planificador de recollida d'ampliació espacial purament sense estat.

## Característiques

- Escriptura additiva alineada: `PackBuilder` admet alineacions de potència de dos des de 64 bytes fins a 64 KiB, encapsulant identificador, longitud i capçalera de verificació CRC32C per element
- Índex final compacte: reutilitza el hash perfecte mínim de [ptr_mph](https://crates.io/crates/ptr_mph) i la codificació d'ofsets monòtons d'[eliasfano](https://crates.io/crates/eliasfano), amb verificació CRC32C doble slicing-by-8 de 48 bytes a `PackTrailer`
- Lectura d'interval única sense falsos positius: `PackIndexRef::locate` i la interfície de lot vectoritzada `locate_batch` proporcionen intervals candidats de lectura d'interval en temps constant; `decode_needle_record` verifica estricteament l'identificador, la longitud i el CRC32C, i les claus inexistents no generen falsos positius
- Vista de vol complet sense còpia: `PackView` ofereix lectura per identificador i un iterator de verificació seqüencial
- Planificació de recollida determinista: `CompactionPicker` selecciona vols dins del pressupost d'IO ordenant per taxa de supervivència ascendent, bytes recuperables descendent i número de vol ascendent
- Implementació sense cap `unsafe`, compatible amb `no_std` més `alloc`

## Demostració d'ús

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Empaquetament d'objectes petits alineats a 64 bytes.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Consulta amb vista de vol complet en memòria sense còpia.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simulació d'una lectura d'interval remota única basada en el bloc final i l'índex.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Selecció determinista de vols empaquetats pendents de recollida i compactació.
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

## Descripció de la interfície

- `PackBuilder`: afegeix objectes petits i genera una seqüència de bytes inmutable que conté el cos, l'índex final i el bloc final
- `PackTrailer`: codificació i descodificació del bloc final fix de 48 bytes, amb verificació de la màgia, la versió, els bits reservats, l'alineació i el CRC32C
- `PackIndexRef`: vista sense còpia que només agafa per referència el bloc final i l'índex final, ofereix `locate` i `span_at_phys`
- `PackView` i `PackIter`: vista sense còpia del vol empaquetat complet i iterator de verificació seqüencial
- `decode_needle_record`: verifica l'identificador, la longitud i el CRC32C retornats per una lectura d'interval remota individual
- `CompactionPicker`, `CompactionPolicy` i `PackStat`: planificador de selecció de vols de recollida sense estat
- `Error`: enumeració d'errors de construcció, anàlisi i verificació, implementa `Display` i `core::error::Error`
