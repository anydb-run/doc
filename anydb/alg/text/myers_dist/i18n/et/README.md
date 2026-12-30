# myers_dist

Myersi bitiparalleelse editimiskauguse ja Ukkoneni poldi kaalutud Levenshteini kauguse raamatukogu `no_std`-toega, sisaldab [fearless_simd](https://crates.io/crates/fearless_simd) põhjalist ühise eel- ja lõpposa äraarvamist.

Ühikuhindade stsenaariumid kasutavad Myersi bitiparalleelset rada, mitte negatiivsed kohandatud kaalud ja lävikeste lõikamine kasutavad Ukkoneni asümmeetrilist poldi dünaamilist programmeerimist; semantika vastab PostgreSQLe `levenshtein` ja `levenshtein_less_equal`.

## Jõudluse hindamine

Hindamiskeskkond: Apple M2 Max, mõõdetud `bench`-konfiguratsiooniga (optimeeritud täieliku linkelemendiga), kõik radade kontrollsummad kattuvad.

- ASCII pikkus 16: Myers 63,12 ns, skalaarne dünaamiline programmeerimine 250,68 ns (kiirenemine 3,97 korda)
- ASCII pikkus 64: Myers 277,41 ns, skalaarne dünaamiline programmeerimine 3581,13 ns (kiirenemine 12,91 korda)
- ASCII pikkus 128: Myers 857,79 ns, skalaarne dünaamiline programmeerimine 18604,90 ns (kiirenemine 21,69 korda)
- ASCII pikkus 255: Myers 2176,60 ns, skalaarne dünaamiline programmeerimine 69448,55 ns (kiirenemine 31,91 korda)
- Unicode pikkus 16: märgilõike 80,02 ns, stringid 122,71 ns, skalaarne dünaamiline programmeerimine 337,07 ns (kiirenemine 4,21 korda)
- Unicode pikkus 64: märgilõike 369,12 ns, stringid 650,58 ns, skalaarne dünaamiline programmeerimine 4393,22 ns (kiirenemine 11,90 korda)
- Unicode pikkus 128: märgilõike 1620,96 ns, stringid 1163,87 ns, skalaarne dünaamiline programmeerimine 18795,30 ns (kiirenemine 11,60 korda)
- Unicode pikkus 255: märgilõike 3309,11 ns, stringid 4949,59 ns, skalaarne dünaamiline programmeerimine 72872,69 ns (kiirenemine 22,02 korda)
- Ühine eelosa 256 baiti (ebaüleminek positsioonil 240): vektorrada 6,69 ns, skalaarrada 95,93 ns (kiirenemine 14,33 korda)

## Võimalused

- Ühine eel- ja lõpposa eemaldatakse esmalt SIMD-i abil, UTF-8 stringid kokkuvõetakse märgipiiride järgi, vähendades tuumalõike pikkust
- Ühikuhindade korral kasutatakse Myersi bitiparalleelset algoritmi: lühikesed sisendid lähevad ühe sõna radale, keskmised sisendid kasutavad stagi mitme sõna blokke, väga pikad sisendid tõmbuvad korrusealusele jaotusele `alloc` lubamisel
- Toetab suvalisi mitte negatiivseid lisamise, kustutamise ja asendamise kaalusid ning lävikeste lõikamist, piirab poldi laiust tegeliku diagonaalnihke järgi, käsitseb õigesti nullhinda ja asümmeetrilisi kaalusid
- Puhtalt ohutu Rusti implementatsioon, null `unsafe`, `alloc` keelamisel töötab ikkagi stagi mahutavuses ilma jaotuseta

## Kasutuse näide

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Ühikuhinda baidi editimiskaugus (Myersi bitiparalleelne).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD ühise eel- ja lõpposa pikkused.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 stringi Unicode editimiskaugus.
  let d_uni = try_edit_str("kiina_testi_eelosa_ABC_lõpposa", "kiina_testi_eelosa_ABDE_lõpposa").expect("kehtiv");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Kaalutud Levenshteini kaugus PostgreSQLe semantikaga.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Negatiivsete kaalude keelamine.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Liidesekirjeldus

- `Cost`: mitte negatiivne operatsioonikaalude struktuur, sisaldab välju `ins`, `del`, `sub` ning `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: veaenum, hõlmab `NegativeCost`, `InputTooLong`, `Overflow`, teostab `Display` ja `core::error::Error`
- `edit_bytes`: ühikuhinda baidilõike editimiskaugus (nõuab `alloc`-funktsiooni lubamist)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: vea tagastav ühikuhinda editimiskaugus, toetab jaotuseta `no_std` kõnet
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: täpne kaalutud editimiskaugus suvaliste mitte negatiivsete kaaludega
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: lävikestega lõigatud kaalutud editimiskaugus, tagastab `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: pikima ühise baidieelosa ja -lõpposa pikkuse arvutus vektoriinstruktsioonide abil
