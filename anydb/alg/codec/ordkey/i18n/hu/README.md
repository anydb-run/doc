# ordkey

A tárolási motorok, index-rétegek és objektum-metadatumok számára szóló, sorrendet megőrző bijektív tuple-kulcs-encs kódolási könyvtár. Támogatja a `no_std`-ot és a tiszta safe Rust-ot, a [fearless_simd](https://crates.io/crates/fearless_simd) segítségével gyorsítva a nullbyte-szkennelést és a bitenkénti inverzálást.

Eleget tesz az injektivitásnak, az előtagszabadságnak és a szigorú sorrendet megőrző izomorfizmusnak; bármely tuple-konkatenáció egyértelműen és reverzálisan dekódolható, heurisztikus elválasztó vagy metszési feltételezés nélkül.

## Funkciók

- Fixált szélességű számok teljesrend-mappálása: lefedi az unsigned egészeket, a sign-bit flipelt signed egészeket, az IEEE-754 teljesrendű lebegőpontos számokat és a bool-értékeket, valamint támogatja a bitenkénti inverzálással valósított szigorú csökkenő rendi változatokat
- Változó hosszúságú byte zero-escape kódolása: növekvő sorrendben a `0x00`-t `0x00 0xFF`-ként escape-eli, `0x00 0x00`-val zárandó; a nullbyte-mentes bemenet mindössze 2 byte overhead-et jelent; a csökkenő sorrend a pontos bitenkénti kiegészítője
- Pontos előtag felső korlát: a `prefix_end` és a `bytes_prefix_bounds` a minimálisan kizáró felső korlátot számolja ki; a teljes `0xFF` bemenet explicit módon `None`-t ad vissza, elkerülve a néma wraparound-ot
- Szigorú normatív dekódolás: a `KeyCursor` és a byte-dekódolók elutasítják a metszést, a törvénytelen escape-t, a törvénytelen bool-értéket és a végi szemét byte-okat
- Nulla `unsafe` implementáció, futtatható `no_std` + `alloc` környezetben

## Használati példa

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kompozit objektumverzió tuple-kódolása: (dómcímke, bucket-sorszám, objektumkulcs, csökkenő sorrendű időbélyeg).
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

  // Pontos félnyitott előtagintervallum kiszámítása, ami az elválasztó-összehúzódású ugrásszkennelést támogatja.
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

## Interface leírás

- `KeyEncoder`: láncolható tuple-encoder, támogatja az alap típusok növekvő és csökkenő sorrendi változatait, a lezárt byte-sorokat és a lezáratlan előtag-írást
- `KeySink`: encoder-kimeneti absztrakció, alapértelmezett implementáció: `Vec<u8>`
- `KeyCursor`: nullamásolatos soros dekódoló, a `finish` szigorúan ellenőrzi a végrehamarad byte-ok hiányát
- `encode_bytes`、`encode_bytes_prefix`、`encode_bytes_desc`、`encode_bytes_desc_prefix`、`decode_bytes`、`decode_bytes_desc`: Független byte-mező kódolási- és dekódolási függvényei
- `prefix_end`、`prefix_end_into`、`prefix_end_in_place`、`next_key`、`bytes_prefix_bounds`: Pontos félnyitott előtag felső korlát, helyben növelés, közvetlen utód és intervallum-számítás függvényei
- `encode_*_arr`、`encode_*_desc_arr`、`decode_*_arr`、`decode_*_desc_arr`: Fixált hosszúságú stack-tömb nullamemallokációs kódolási- és dekódolási függvényei
- `first_byte`、`first_zero`、`last_non_byte`、`invert_copy`: Vektorizált byte-szkennelés és bitenkénti inverzió segédfüggvényei
- `Error`: kódolási és dekódolási hiba enum, implementálja a `Display`-t és a `core::error::Error`-t
