# ordkey

Knjižnica za kodiranje ključeva kao uređenih n-torki s očuvanim redoslijedom, namijenjena mehanizmima pohrane, sloju indeksa i metapodatcima objekata; podržava `no_std` i potpuno siguran Rust te uz pomoć [fearless_simd](https://crates.io/crates/fearless_simd) ubrzava skeniranje nultih bajtova i bitno negiranje.

Ispunjava uvjete injektivnosti, nepostojanja prefiksa i stroge očuvanosti redoslijeda: bilo koji spoj n-torki može se jedinstveno i reverzibilno dekodirati, bez heurističkih separatora ili nagađanja o skraćivanju.

## Značajke

- Preslikavanje punog poretka brojeva fiksne širine: obuhvaća bezpredznake cijele brojeve, predznake preokrenute cijele brojeve, potpuno uređene IEEE-754 pomične brojeve i booleanske vrijednosti, uz podršku i za strogo opadajuće varijante s bitnim negiranjem
- Kodiranje promjenjive duljine bez preusmjeravanja nultih bajtova: u rastućem redoslijedu `0x00` se preusmjerava u `0x00 0xFF` i završava s `0x00 0x00`; ulaz bez nultih bajtova povećava potrošnju za samo 2 bajta, dok je u opadajućem redoslijedu riječ o preciznom bitnom komplementu
- Precizan gornji prag prefiksa: `prefix_end` i `bytes_prefix_bounds` izračunavaju najmanji međusobno isključivi gornji prag; ulaz sastavljen isključivo od `0xFF` eksplicitno vraća `None`, čime se izbjegava neprimjetno preskakanje
- Strogo standardizirano dekodiranje: `KeyCursor` i dekodirnik bajtova odbacuju skraćene ulaze, nevaljana preusmjeravanja, nevaljane booleanske vrijednosti i ostatke bajtova na kraju
- Implementacija bez ikakvog `unsafe` koda, koja se može pokretati u okruženju `no_std` uz `alloc`

## Primjer uporabe

```rust
use ordkey::{KeyCursor, KeyEncoder, bytes_prefix_bounds};

fn main() {
  // Kodiranje n-torke verzija složenih objekata: (oznaka domene, broj kante, ključ objekta, opadajući vremenski žig).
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

  // Izračunavanje preciznog poluotvorenog intervala prefiksa radi podrške preskakanju uz spajanje separatora.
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

## Opis sučelja

- `KeyEncoder`: lančani kodirnik n-torki koji podržava rastuće i opadajuće varijante osnovnih tipova te zapisivanje završnih nizova bajtova i nezavršenih prefiksa
- `KeySink`: apstrakcija izlaza kodirnika; zadanu implementaciju čini `Vec<u8>`
- `KeyCursor`: dekodirnik bez kopiranja koji dekodira redom, a `finish` strogo provjerava da na kraju nema preostalih bajtova
- `encode_bytes`, `encode_bytes_prefix`, `encode_bytes_desc`, `encode_bytes_desc_prefix`, `decode_bytes`, `decode_bytes_desc`: zasebne funkcije za kodiranje i dekodiranje polja bajtova
- `prefix_end`, `prefix_end_into`, `prefix_end_in_place`, `next_key`, `bytes_prefix_bounds`: funkcije za izračunavanje preciznog poluotvorenog gornjeg praga prefiksa, inkrementiranja na mjestu, neposrednog sljedećeg ključa i intervala
- `encode_*_arr`, `encode_*_desc_arr`, `decode_*_arr`, `decode_*_desc_arr`: funkcije za kodiranje i dekodiranje nizova fiksne duljine na steku bez dodjele memorije
- `first_byte`, `first_zero`, `last_non_byte`, `invert_copy`: pomoćne funkcije za vektorsko skeniranje bajtova i bitno negiranje
- `Error`: enumeracija pogrešaka pri kodiranju i dekodiranju koja implementira `Display` i `core::error::Error`
