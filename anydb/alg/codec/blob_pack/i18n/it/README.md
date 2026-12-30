# blob_pack

Libreria di volumi compattati immutabili per l'archiviazione di oggetti su grandi quantità di file di piccole dimensioni e per log di tipo chiave-valore, implementata in Rust completamente safe con supporto a `no_std`. Combina [ptr_mph](https://crates.io/crates/ptr_mph) ed [eliasfano](https://crates.io/crates/eliasfano) per costruire un indice compattato in coda, garantendo integrità e zero falsi positivi sulle letture di singoli intervalli tramite doppia CRC32C.

Unisce decine di migliaia di file di piccole dimensioni su confini allineati in volumi compattati di sola lettura, eliminando l'overhead di inode massivi nel file system sottostante e fornendo un pianificatore di selezione volumi per il reperimento di spazio amplificato, puramente a stato zero.

## Caratteristiche

- Scrittura in append allineata: `PackBuilder` supporta allineamenti a potenza di 2 da 64 byte a 64 KiB, incapsulando per ciascuna registrazione un'intestazione con numero di sequenza, lunghezza e CRC32C di verifica
- Indice compattato in coda: riutilizza la hash perfetta minima di [ptr_mph](https://crates.io/crates/ptr_mph) e la codifica a offset monotoni di [eliasfano](https://crates.io/crates/eliasfano), abbinati a una doppia verifica CRC32C slicing-by-8 su `PackTrailer` di 48 byte
- Zero falsi positivi sulla singola lettura di intervallo: `PackIndexRef::locate` e l'interfaccia batch vettoriale `locate_batch` restituiscono in tempo costante gli intervalli candidati per la lettura, mentre `decode_needle_record` verifica rigorosamente numero di sequenza, lunghezza e CRC32C: le chiavi assenti non restituiscono falsi positivi
- Vista del volume completo a zero copie: `PackView` offre lettura per numero di sequenza e iteratore di verifica sequenziale
- Pianificazione di reperimento deterministica: `CompactionPicker` seleziona i volumi entro il budget di IO ordinando per tasso di sopravvivenza crescente, byte recuperabili decrescente e numero di volume crescente
- Implementazione a zero `unsafe`, con supporto a `no_std` più `alloc`

## Dimostrazione d'uso

```rust
use blob_pack::{
  CompactionPicker, CompactionPolicy, PackBuilder, PackIndexRef, PackStat, PackTrailer, PackView,
  TRAILER_LEN, decode_needle_record,
};

fn main() {
  // Compatta piccoli oggetti con allineamento a 64 byte.
  let mut builder = PackBuilder::new(7, 6).expect("create pack builder");
  builder.push(1001, b"hello small object").expect("push 1001");
  builder.push(1002, b"second blob payload").expect("push 1002");
  let raw = builder.finish().expect("seal pack");

  // Query su vista del volume completo a zero copie in memoria.
  let view = PackView::from_bytes(&raw).expect("open pack view");
  assert_eq!(view.get(1001).expect("read 1001"), Some(&b"hello small object"[..]));
  assert_eq!(view.get(9999).expect("absent id"), None);

  // Simula una singola lettura remota di intervallo basata su trailer e indice.
  let trailer_start = raw.len() - TRAILER_LEN;
  let trailer = PackTrailer::decode(&raw[trailer_start..]).expect("decode trailer");
  let idx_start = trailer.index_offset as usize;
  let idx_end = idx_start + trailer.index_len as usize;
  let index = PackIndexRef::from_parts(trailer, &raw[idx_start..idx_end]).expect("open index");
  let span = index.locate(1002).expect("locate span");
  let slice = &raw[span.offset as usize..(span.offset as usize + span.record_len as usize)];
  let body = decode_needle_record(slice, 1002, span.raw_len).expect("verify needle");
  assert_eq!(body, b"second blob payload");

  // Seleziona deterministicamente i volumi compattati da ricompattare.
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

## Descrizione delle interfacce

- `PackBuilder`: aggiunge piccoli oggetti e genera una sequenza di byte immutabile contenente corpo, indice in coda e trailer
- `PackTrailer`: codifica/decodifica del trailer fisso da 48 byte, con verifica del numero magico, versione, bit riservati, allineamento e CRC32C
- `PackIndexRef`: vista a zero copie che richiama solo trailer e indice in coda, fornendo `locate` e `span_at_phys`
- `PackView` e `PackIter`: vista a zero copie del volume compattato completo e iteratore di verifica sequenziale
- `decode_needle_record`: verifica numero di sequenza, lunghezza e CRC32C restituiti da una singola lettura remota di intervallo
- `CompactionPicker`, `CompactionPolicy` e `PackStat`: pianificatore di selezione volumi per reperimento a stato zero
- `Error`: enum di errori per costruzione, parsing e verifica, con implementazione di `Display` e `core::error::Error`
