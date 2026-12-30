# ordkey

O bibliotecă de codificare a cheilor sub formă de tupluri, cu corespondență bijectivă ordonată, destinată motoarelor de stocare, stratului de indexare și metadatelor obiectelor; compatibilă cu `no_std` și Rust complet securizat, cu accelerarea scanării pe octeți zero și a inversării pe biți prin [fearless_simd](https://crates.io/crates/fearless_simd).

Respectă injectivitatea, proprietatea de a nu avea prefix și izomorfismul strict ordonat; orice concatenare de tupluri poate fi decodificată în mod unic și reversibil, fără delimitatori euristici sau presupuneri bazate pe trunchiere.

## Caracteristici

- Mapare total ordonată a numerelor cu lățime fixă: acoperă întregi fără semn, întregi cu semn cu bitul de semn inversat, numere în virgulă mobilă IEEE-754 total ordonate și valori booleene; suportă de asemenea variante strict descrescătoare prin inversare pe biți.
- Codificare variabilă pe octeți, cu zero escapare: în ordine crescătoare, `0x00` este escapat ca `0x00 0xFF` și secvența se termină cu `0x00 0x00`; pentru intrări obișnuite fără octeți zero, se adaugă doar 2 octeți suplimentari, iar pentru ordine descrescătoare se utilizează complementul exact pe biți.
- Limită superioară precisă a prefixului: `prefix_end` și `bytes_prefix_bounds` calculează cea mai mică limită superioară reciproc exclusivă; pentru intrări formate integral din `0xFF`, se returnează explicit `None`, evitând depășirile silențioase.
- Decodificare strict conformă: `KeyCursor` și decodorul de octeți resping trunchierea, escapările ilegale, valorile booleene nevalide și octeții reziduali de la final.
- Implementare fără `unsafe`, rulabilă în medii `no_std` cu `alloc`.

## Exemplu de utilizare

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Codificarea unui tuplu compus pentru versiunea unui obiect: (etichetă domeniu, număr de bucket, cheie obiect, marcaj temporal descrescător).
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

  // Calcularea intervalului de prefix precis, semi-deschis, pentru a permite scanarea prin salturi cu fuzionarea delimitatorilor.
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

## Descrierea interfețelor

- `KeyEncoder`: codificator de tupluri în lanț, care suportă variante crescătoare și descrescătoare pentru tipurile de bază, precum și scrierea de șiruri de octeți terminatoare și de prefixe neterminate.
- `KeySink`: abstracție pentru ieșirea codificatorului; implementarea implicită folosește `Vec<u8>`.
- `KeyCursor`: decodor secvențial fără copiere; `finish` verifică strict absența oricăror octeți reziduali la final.
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: funcții independente de codificare și decodificare pentru câmpuri de octeți.
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: funcții pentru calcularea limitei superioare precise a prefixului, semi-deschisă, a incrementării pe loc, a succesorului direct și a intervalelor.
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: funcții de codificare și decodificare fără alocare pentru tablouri fixe stocate pe stivă.
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: funcții auxiliare pentru scanarea vectorizată a octeților și inversarea pe biți.
- `Error`: enumerare pentru erorile de codificare și decodificare, care implementează `Display` și `core::error::Error`.
