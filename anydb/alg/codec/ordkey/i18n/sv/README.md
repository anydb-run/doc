# ordkey

Bibliotek för ordningsbevarande bijektiv tupelnyckelkodning, riktat mot lagringsmotorer, indexlager och objektsmetadata. Stödjer `no_std` och enbart säker Rust. Använder [fearless_simd](https://crates.io/crates/fearless_simd) för att accelerera nollbyteskanning och bitvis inversion.

Uppfyller injektivitet, prefixfrihet och strikt ordningsbevarande isomorfi. Valfri tupelkonkatering kan avkodas entydigt och omvänt, utan heuristiska avgränsare eller gissningar om trunkering.

## Funktioner

- Fastbreddad totalordningsavbildning för numeriska värden: täcker osignerade heltal, teckenbit-inverterade signerade heltal, IEEE-754-flyttal med totalordning samt booleska värden, inklusive en variant med strikt fallande ordning via bitvis inversion
- Variabelbreddad bytesekodning med nollbyte-escape: i stigande ordning escapas `0x00` som `0x00 0xFF` och strängen avslutas med `0x00 0x00`. Vanlig indata utan nollbyten ger endast 2 bytes extra; i fallande ordning är kodningen den exakta bitvisa komplementkoden
- Exakt prefixövre gräns: `prefix_end` och `bytes_prefix_bounds` beräknar den minsta ömsesidigt uteslutande övre gränsen. Indata bestående enbart av `0xFF` returnerar explicit `None` för att undvika tyst omslagning
- Strikt specifikationsenlig avkodning: `KeyCursor` och byteavkodaren förkastar trunkering, ogiltiga escapes, ogiltiga booleska värden och skräpbytes i slutet
- Noll `unsafe`-användning, kan köras i en `no_std`-miljö med `alloc`

## Användningsexempel

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kodning av komposits objektversions-tupel: (domän-etikett, hinknummer, objektnyckel, fallande tidsstämpel).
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

  // Beräkna exakt halvöppet prefixintervall för att stödja hoppskanning med sammanlagda avgränsare.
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

## Gränssnittsbeskrivning

- `KeyEncoder`: kedjbar tupelkodare som stöder stigande och fallande varianter för grundtyper, avslutande bytesträngar och icke-avslutande prefixskrivning
- `KeySink`: abstraktion för kodarens utdata; standardimplementationen är `Vec<u8>`
- `KeyCursor`: nollkopierande sekventiell avkodare; `finish` verifierar strikt att inga bytes återstår i slutet
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: Funktioner för fristående kodning och avkodning av bytefält
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: Funktioner för exakt halvfågen övre prefixgräns, inkrementering på plats, direkt efterträdare och intervallberäkning
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: Nollallokerande kodnings- och avkodningsfunktioner för fastlånga stackarrayer
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: Hjälpfunktioner för vektoriserad bytesökning och bitvis invertering
- `Error`: Enum för kodnings- och avkodningsfel, implementerar `Display` och `core::error::Error`
