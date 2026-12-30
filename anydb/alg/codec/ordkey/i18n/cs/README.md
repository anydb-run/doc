# ordkey

Knihovna pro bijektivní, pořádkově zachovávající kódování klíčů jako n-tic, určená pro úložné enginy, indexové vrstvy a metadata objektů. Podporuje `no_std` a čistě bezpečný Rust; pomocí [fearless_simd](https://crates.io/crates/fearless_simd) zrychluje skenování nulových bajtů a bitovou negaci.

Splňuje injektivitu, absence předpon a striktní izomorfismus uspořádání; libovolné spojení n-tic lze jednoznačně a reverzibilně dekodovat, bez heuristických oddělovačů či odhadů oříznutí.

## Vlastnosti

- Zobrazení pevně šířkových čísel s úplným uspořádáním: zahrnuje bez znaménka celé číslo, celé číslo se znaménkem s invertovaným znaménkovým bitem, plně uspořádaná čísla s plovoucím řádem podle IEEE-754 a logické hodnoty; zároveň podporuje variantu s bitovou negací a striktním sestupným pořadím
- Kódování proměnné délky bez úniku: při vzestupném pořadí se `0x00` unikuje jako `0x00 0xFF` a výstup se ukončuje `0x00 0x00`; běžný vstup bez nulových bajtů navyšuje velikost pouze o 2 bajty, sestupná varianta je jeho přesný bitový doplněk
- Přesná horní mez předpony: `prefix_end` a `bytes_prefix_bounds` vypočítávají minimální vzájemně se vylučující horní mez; vstup složený výhradně z `0xFF` explicitně vrací `None`, čímž se zabrání tichému překlopení
- Striktní standardizované dekódování: `KeyCursor` a dekódovač bajtů odmítají oříznutí, neplatné uniky, neplatné logické hodnoty i zbývající bajty na konci
- Implementace bez jediného `unsafe`, použitelná v prostředí `no_std` s `alloc`

## Ukázka použití

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kódování n-tice verze složeného objektu: (značka domény, číslo koše, klíč objektu, časové razítko v sestupném pořadí).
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

  // Výpočet přesného polouzavřeného intervalu předpony, umožňujícího skoky při skládání oddělovačů.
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

- `KeyEncoder`: řetězcový kodér n-tic; podporuje vzestupné i sestupné varianty základních typů, ukončené i neukončené bajtové řetězce
- `KeySink`: abstrakce výstupu kodéru; výchozí implementace je `Vec<u8>`
- `KeyCursor`: pořadový dekódovač bez kopírování; `finish` striktně ověří, že na konci nezůstaly žádné zbývající bajty
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: samostatné funkce pro kódování a dekódování bajtových polí
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: funkce pro přesnou polouzavřenou horní mez předpony, inkrementaci na místě, přímého následníka a výpočet intervalů
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: funkce pro kódování a dekódování polí pevné délky v zásobníku bez alokace
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: pomocné funkce pro vektorové skenování bajtů a bitovou negaci
- `Error`: výčet chyb kódování a dekódování; implementuje `Display` i `core::error::Error`
