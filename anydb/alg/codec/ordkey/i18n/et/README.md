# ordkey

Salvestusmootoritele, indeksikihtidele ja objektide metadandele mõeldud järjekorda säilitav bijektiivne tupel-võtme kodeerimiskirjandus, mis toetab `no_std`-i ja puhtalt turvalist Rusti ning kiirendab [fearless_simd](https://crates.io/crates/fearless_simd) abil nullbaitide skaneerimist ja bitipõhist negatsiooni.

Tagab injektiivsuse, prefiksite puudumise ja rangelt järjekorda säilitava isomorfismi; mis tahes tupli liitmist saab unikaalselt ja pööratult dekodeerida, ilma heuristiliste eraldajate või kärpimisest lähtuvate oletusteta.

## Omadused

- Fikseeritud laiusega arvude täielik järjekorramapitus: hõlmab märgita terveid arve, märgipööratud märgiga terveid arve, IEEE-754 täielikult järjestatud ujukomaarve ja booleani väärtusi; toetab ka bitipõhiselt negeeritud rangelt kahanevat varianti
- Muutliku pikkusega baitide nullbaitidest vaba kodeerimine: tõusvas järjekorras kodeeritakse `0x00` kujule `0x00 0xFF` ja lõpetuseks kasutatakse `0x00 0x00`; tavaline nullbaitideta sisend suurendab suurust vaid 2 baiti, langevas järjekorras on see täpne bitipõhine täiend
- Täpne prefiksi ülempiir: `prefix_end` ja `bytes_prefix_bounds` arvutavad minimaalsed vastastikku välistavad ülempiirid; sisend, mis koosneb üksnes `0xFF`-idest, tagastab selgelt `None`, vältides vaikimisi ümberkeerdu
- Rangelt standarditud dekodeerimine: `KeyCursor` ja baitide dekodeerija lükkavad tagasi kärbitud sisendi, kehtetu kodeeringu, kehtetu booleani väärtuse ning lõpus olevaid rämbabaidid
- Null `unsafe`-d kasutav rakendus, mis töötab `no_std`-i ja `alloc`-iga keskkonnas

## Kasutusnäide

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kodeeri komposiitobjekti versioonitupelt: (domaani silt, ämbrinumber, objekti võti, langev ajatempel).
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

  // Arvuta täpne poolavatud prefiksiintervall, mis toetab eraldajate kokkuvoltimist ja hüppeskaneerimist.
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

## Liidese kirjeldus

- `KeyEncoder`: aheldatav tupelkodeerija, mis toetab baastüüpide tõusva ja langeva järjekorra variante ning lõpetatud baitijadade ja lõpetamata prefikside kirjutamist
- `KeySink`: kodeerija väljundi abstraktsioon; vaikimisi rakendus on `Vec<u8>`
- `KeyCursor`: nullkopeerimise järjestikune dekodeerija; `finish` kontrollib rangelt, et lõpus ei jääks ühtegi baiti
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: sõltumatud baitiväljade kodeerimis- ja dekodeerimisfunktsioonid
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: täpse poolavatud prefiksi ülempiiri, kohapealse järgmise elemendi, otse järgneva elemendi ja intervalli arvutamise funktsioonid
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: fikseeritud pikkusega virnastatud massiivide nullalokatsiooniga kodeerimis- ja dekodeerimisfunktsioonid
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: vektoriseeritud baitide skaneerimise ja bitipõhise negatsiooni abifunktsioonid
- `Error`: kodeerimis- ja dekodeerimisvigade loend, mis rakendab `Display` ja `core::error::Error`
