# ordkey

Knižnica na kódovanie kľúčov ako usporiadaných n-tíc s bijektívnym zachovaním poradia, určená pre ukladacie enginy, vrstvu indexov a metadáta objektov; podporuje `no_std` a čistý bezpečný Rust a s využitím [fearless_simd](https://crates.io/crates/fearless_simd) zrýchľuje skenovanie nulových bajtov a bitové negovanie.

Spĺňa podmienky injektívnosti, neprítomnosti prefiksov a striktne zachovaného poradia; ľubovoľné spojenie n-tíc možno jednoznačne a vratne dekódovať, bez heuristických deličov či odhadov osekania.

## Funkcie

- Mapovanie čísel s pevnou šírkou a úplným poriadkom: zahŕňa bez znamienka celé čísla, celé čísla so znamienkom s obráteným znamienkovým bitom, úplne usporiadané IEEE-754 čísla s pohyblivou rádovou čiarkou a booleovské hodnoty; zároveň podporuje striktne zostupné varianty s bitovým negovaním
- Kódovanie premennej dĺžky bez eskapovania nulových bajtov: pri vzostupnom poradí sa `0x00` eskapuje ako `0x00 0xFF` a celý záznam sa končí `0x00 0x00`; bežný vstup bez nulových bajtov navyšuje veľkosť iba o 2 bajty, zostupná verzia je presným bitovým komplementom
- Presná horná hranica prefiksu: `prefix_end` a `bytes_prefix_bounds` vypočítavajú najmenšiu vzájomne vylučujúcu sa hornú hranicu; vstup pozostávajúci výlučne z `0xFF` explicitne vráti `None`, čím sa zabráni tichému preklopeniu
- Prísne normované dekódovanie: `KeyCursor` a dekódovač bajtov odmietajú osekávanie, neplatné eskapované sekvencie, neplatné booleovské hodnoty aj zvyškové bajty na konci
- Implementácia bez jediného `unsafe`, ktorá beží v prostredí `no_std` s povoleným `alloc`

## Ukážka použitia

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kódovanie n-tice verzií kompozitných objektov: (značka domény, číslo vedra, kľúč objektu, zostupný časový raz).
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

  // Výpočet presného polotvoreného intervalu prefiksu umožňujúci preskakovanie zložených deličov.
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

## Popis rozhraní

- `KeyEncoder`: reťaziteľný kódovač n-tíc; podporuje vzostupné aj zostupné varianty základných typov, zapisovanie koncových reťazcov bajtov aj neukončených prefiksov
- `KeySink`: abstrakcia výstupu kódovača; predvolená implementácia používa `Vec<u8>`
- `KeyCursor`: sekvenčný dekódovač bez kopírovania; `finish` prísne overuje, že na konci nezostali žiadne zvyškové bajty
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: samostatné funkcie na kódovanie a dekódovanie polí bajtov
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: funkcie na presnú polotvorenú hornú hranicu prefiksu, in-place posun o jednu hodnotu, priamy nasledovník a výpočet intervalu
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: funkcie na kódovanie a dekódovanie polí pevnej dĺžky na zásobníku bez alokácie
- `first_byte`、`first_zero`、`last_non_byte`、`invert_copy`：pomocné funkcie na vektorizované skenovanie bajtov a bitové invertovanie
- `Error`：výčet chýb kódovania a dekódovania，implementuje `Display` a `core::error::Error`
