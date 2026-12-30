# ordkey

Biblioteca de codificació de claus de tuples bijectiva i que preserva l'ordre, orientada a motors d'emmagatzematge, capes d'índex i metadades d'objectes; admet `no_std` i Rust purament segur, i aprofita [fearless_simd](https://crates.io/crates/fearless_simd) per accelerar l'escaneig de bytes zero i la inversió a nivell de bit.

Assegura injecció, absència de prefixos i un isomorfisme que preserva estrictament l'ordre; qualsevol concatenació de tuples es pot desxifrar de manera única i reversible, sense separadors heurístics ni suposicions basades en truncament.

## Característiques

- Mapeig totalment ordenat de valors numèrics de llargada fixa: cobreix enters sense signe, enters amb signe amb el bit de signe invertit, nombres de flotant IEEE-754 totalment ordenats i valors booleanos, i també admet variants estrictament decreixents mitjançant la inversió a nivell de bit.
- Codificació de bytes de llargada variable sense escapament de zeros: en ordre creixent, `0x00` s'escapa com a `0x00 0xFF` i la seqüència finalitza amb `0x00 0x00`; les dades habituals sense bytes zero només incorporen 2 bytes addicionals, mentre que en ordre decreixent s'utilitza el complement a un exacte.
- Límit superior precís del prefix: `prefix_end` i `bytes_prefix_bounds` calculen el límit superior mínim mutuament excluent; les entrades compostes íntegrament per `0xFF` retornen explícitament `None` per evitar un desbordament silenciós.
- Desxifratge estrictament conforme: `KeyCursor` i el desxifrador de bytes rebutgen dades truncades, escapaments vàlids, valors booleanos vàlids i bytes residuals al final.
- Implementació sense cap `unsafe`, compatible amb entorns `no_std` que inclouen `alloc`.

## Exemple d'ús

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Codificar una tupla de versió d'objecte composta: (etiqueta de domini, número de galleda, clau d'objecte, marca temporal decreixent).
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

  // Calcular un interval de prefix precís i semiobert per permetre l'escaneig per salts amb col·lapse de separadors.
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

## Documentació de la interfície

- `KeyEncoder`: codificador encadenat de tuples que admet variants ascendents i descendents per als tipus bàsics, així com l'escriptura de cadenes de bytes finalitzades i de prefixos no finalitzats.
- `KeySink`: abstracció per a la sortida del codificador; la implementació predeterminada utilitza `Vec<u8>`.
- `KeyCursor`: desxifrador seqüencial sense còpies; `finish` comprova estrictament que no quedin bytes residuals al final.
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes` i `decode_bytes_desc`: funcions independents per codificar i desxifrar camps de bytes.
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key` i `bytes_prefix_bounds`: funcions per calcular límits superiors precisos de prefixos semioberts, incrementar in situ, obtenir el successor directe i determinar intervals.
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr` i `decode_*_desc_arr`: funcions de codificació i desxifratge sense allocació per a arrays fixos emmagatzemats en pila.
- `first_byte`, `first_zero`, `last_non_byte` i `invert_copy`: funcions auxiliars per a l'escaneig vectoritzat de bytes i la inversió a nivell de bit.
- `Error`: enumeració d'errors de codificació i desxifratge que implementa `Display` i `core::error::Error`.
