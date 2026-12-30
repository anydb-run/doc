# ordkey

Knjižnica za bijektivno kodiranje tuple-ključev z ohranjanjem vrstnega reda, namenjena shranjevalnim mehanizmom, indeksnim plastem in metapodatkom objektov; podpira `no_std` in povsem varen Rust, s pomočjo [fearless_simd](https://crates.io/crates/fearless_simd) pospešuje skeniranje ničeljnih bajtov in bitno negacijo.

Izpolnjuje injektivnost, odsotnost predpon in strogo izomorfnost z ohranjanjem vrstnega reda; poljubno združevanje tuple-jev je mogoče enolično in reverzibilno dekodirati, brez heurističnih ločil ali domnev o skrajšanju.

## Značilnosti

- Preslikava polnega vrstnega reda za števila fiksne širine: zajema neznakovna celoštevilska, celoštevilska z obrnjjenim predznakovnim bitom, polno urejene IEEE-754 vrednosti plavajoče vejice in logične vrednosti; podpira tudi strogo padajočo različico s bitno negacijo
- Kodiranje spremenljive dolžine brez preusmerjanja ničeljnih bajtov: pri naraščajočem vrstnem redu se `0x00` preusmeri v `0x00 0xFF` in se zaporedje zaključi z `0x00 0x00`; običajni vhod brez ničeljnih bajtov povzroči le 2 bajta dodatne porabe, pri padajočem vrstnem redu pa je to natančen bitni komplement
- Natančna zgornja meja predpone: `prefix_end` in `bytes_prefix_bounds` izračunata najmanjšo izključujočo zgornjo mejo; vhod, sestavljen izključno iz `0xFF`, eksplicitno vrne `None`, da se prepreči tiha zanka
- Strogo standardizirano dekodiranje: `KeyCursor` in bajtni dekodirnik zavrneta skrajšane vhodne podatke, neveljavna preusmerjanja, neveljavne logične vrednosti in neželene bajte na koncu
- Implementacija z ničeljo `unsafe`-koda; deluje v okoljih `no_std` z `alloc`

## Primer uporabe

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kodiranje tuple različic sestavljenih objektov: (oznaka domene, številka vedra, ključ objekta, padajoči časovni žig).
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

  // Izračun natančnega polodprtega intervala predpone, ki omogoča pregibno skeniranje z izpuščanjem ločil.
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

## Opis vmesnikov

- `KeyEncoder`: verižen kodirnik tuple-jev, ki podpira naraščajoče in padajoče različice osnovnih tipov, zapisovanje zaključenih bajtnih nizov in nezaključenih predpon
- `KeySink`: abstrakcija izhoda kodirnika; privzeta implementacija je `Vec<u8>`
- `KeyCursor`: dekodirnik brez kopiranja za vrstno dekodiranje; `finish` strogo preveri odsotnost preostalih bajtov na koncu
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: samostojne funkcije za kodiranje in dekodiranje bajtnih polj
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: funkcije za natančno polodprto zgornjo mejo predpone, inkrementiranje na mestu, neposredni naslednik in izračun intervalov
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: funkcije za kodiranje in dekodiranje polj s fiksno dolžino na skladišču brez dodatne porabe pomnilnika
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: pomožne funkcije za vektorizirano skeniranje bajtov in bitno negacijo
- `Error`: nabor napak za kodiranje in dekodiranje, ki implementira `Display` in `core::error::Error`
