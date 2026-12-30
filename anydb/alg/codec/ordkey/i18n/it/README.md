# ordkey

Libreria per la codifica di chiavi a tuple biettiva e a ordine preservato, destinata a motori di archiviazione, livelli di indicizzazione e metadati degli oggetti; supporta `no_std` e Rust puramente sicuro, accelerando la scansione a zero byte e l'inversione bit a bit grazie a [fearless_simd](https://crates.io/crates/fearless_simd).

Garantisce iniettività, assenza di prefissi e isomorfismo strettamente ordinato: qualsiasi concatenazione di tuple può essere decodificata in modo univoco e reversibile, senza separatori euristici né ipotesi di troncamento.

## Caratteristiche

- Mappatura totalmente ordinata per valori a larghezza fissa: copre interi senza segno, interi con segno con inversione del bit di segno, float IEEE-754 totalmente ordinati e valori booleani; supporta inoltre varianti strettamente decrescenti basate sull'inversione bit a bit
- Codifica a byte di lunghezza variabile senza escape: in ordine crescente `0x00` viene trasformato in `0x00 0xFF` e la sequenza termina con `0x00 0x00`; per input privi di byte zero l'overhead è di soli 2 byte, in ordine decrescente si ottiene l'esatto complemento bit a bit
- Limite superiore preciso per i prefissi: `prefix_end` e `bytes_prefix_bounds` calcolano il più piccolo limite superiore mutuamente esclusivo; un input composto interamente da `0xFF` restituisce esplicitamente `None`, evitando overflow silenziosi
- Decodifica rigorosamente conforme: `KeyCursor` e il decodificatore a byte rifiutano troncamento, escape non validi, valori booleani non validi e byte residui finali
- Implementazione priva di `unsafe`, eseguibile in ambienti `no_std` con `alloc`

## Esempio d'uso

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Codifica una tuple composta per la versione di un oggetto: (etichetta del dominio, numero del bucket, chiave dell'oggetto, timestamp decrescente).
  let domain: u8 = 0x11;
  let bucket_id: u64 = 42;
  let object_key = b"photos/2026/a\x00b.jpg";
  let hlc_ts: u64 = 1_765_000_000_000;

  let encoded = KeyEncoder::new()
    .u8(domain)
    .u64(bucket_id)
    .bytes(object_key)
    .u64_desc(hlc_ts)
    .finish();

  let mut cur = KeyCursor::new(&encoded);
  assert_eq!(cur.u8().expect("domain"), domain);
  assert_eq!(cur.u64().expect("bucket_id"), bucket_id);
  assert_eq!(cur.bytes().expect("object_key"), object_key);
  assert_eq!(cur.u64_desc().expect("hlc_ts"), hlc_ts);
  cur.finish().expect("no trailing bytes");

  // Calcola l'intervallo di prefisso preciso e semiaperto, adatto a scansioni a salti con compressione dei separatori.
  let head = KeyEncoder::new().u8(domain).u64(bucket_id).finish();
  let (lo, hi) = bytes_prefix_bounds(&head, b"photos/2026/").expect("finite bounds");
  assert!(lo <= encoded && encoded < hi);

  println!(
    "encoded_len={} bounds=[{}, {})",
    encoded.len(),
    lo.len(),
    hi.len()
  );
}
```

## Descrizione delle interfacce

- `KeyEncoder`: codificatore a catena per tuple, supporta varianti crescenti e decrescenti per i tipi di base, scrittura di stringhe di byte terminanti e prefissi non terminanti
- `KeySink`: astrazione per l'output del codificatore, implementazione predefinita `Vec<u8>`
- `KeyCursor`: decodificatore sequenziale senza copia, `finish` verifica rigorosamente l'assenza di byte residui finali
- `encode_bytes`、`encode_bytes_prefix`、`encode_bytes_desc`、`encode_bytes_desc_prefix`、`decode_bytes`、`decode_bytes_desc`：Funzioni di codifica e decodifica indipendenti per campi a byte
- `prefix_end`、`prefix_end_into`、`prefix_end_in_place`、`next_key`、`bytes_prefix_bounds`：Funzioni per il calcolo preciso del limite superiore semiaperto del prefisso, l'incremento in loco, il successore immediato e il calcolo di intervalli
- `encode_*_arr`、`encode_*_desc_arr`、`decode_*_arr`、`decode_*_desc_arr`：Funzioni di codifica e decodifica a zero allocazione per array a lunghezza fissa in stack
- `first_byte`、`first_zero`、`last_non_byte`、`invert_copy`：Funzioni ausiliarie per la scansione vettoriale di byte e l'inversione bit a bit
- `Error`：Enumerazione degli errori di codifica e decodifica, implementa `Display` e `core::error::Error`
