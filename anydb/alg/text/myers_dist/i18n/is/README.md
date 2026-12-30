# myers_dist

Leikhús fyrir Myers-bituásamtækan breiðsluafstand og Ukkonen-bandaðan vottaða Levenshtein-afstand, sem styður `no_std`, með innbyggðri útilögn sameiginlegrar fyrirsögn og eftirsögn byggðri á [fearless_simd](https://crates.io/crates/fearless_simd).

Skipulög með einkastuðulakosti fylgja Myers-bituásamtæku leið, en skipulög með óneikvæðum eiginþyðum og þröskuldatröskum fylgja ósamhverfum Ukkonen-bandaðum hreyfiverkefni; merkingu er haldið samhæft við `levenshtein` og `levenshtein_less_equal` í PostgreSQL.

## Afköst

Prófunarsviðið er Apple M2 Max, með `bench` skilgreining (fullni tengisamhæfing virk), raunmælingar; öll leið sýna samræmandi afurtafingur.

- ASCII lengd 16: Myers 63,12 ns, skalar hreyfiverkefni 250,68 ns (hraðauks 3,97 sinnum)
- ASCII lengd 64: Myers 277,41 ns, skalar hreyfiverkefni 3581,13 ns (hraðauks 12,91 sinnum)
- ASCII lengd 128: Myers 857,79 ns, skalar hreyfiverkefni 18604,90 ns (hraðauks 21,69 sinnum)
- ASCII lengd 255: Myers 2176,60 ns, skalar hreyfiverkefni 69448,55 ns (hraðauks 31,91 sinnum)
- Unicode lengd 16: stafskurður 80,02 ns, strengur 122,71 ns, skalar hreyfiverkefni 337,07 ns (hraðauks 4,21 sinnum)
- Unicode lengd 64: stafskurður 369,12 ns, strengur 650,58 ns, skalar hreyfiverkefni 4393,22 ns (hraðauks 11,90 sinnum)
- Unicode lengd 128: stafskurður 1620,96 ns, strengur 1163,87 ns, skalar hreyfiverkefni 18795,30 ns (hraðauks 11,60 sinnum)
- Unicode lengd 255: stafskurður 3309,11 ns, strengur 4949,59 ns, skalar hreyfiverkefni 72872,69 ns (hraðauks 22,02 sinnum)
- Sameiginleg fyrirsögn 256 byte (ólga við stað 240): vektarleið 6,69 ns, skalarleið 95,93 ns (hraðauks 14,33 sinnum)

## Eiginleikar

- Sameiginleg fyrirsögn og eftirsögn eru fyrst útilögð með SIMD, UTF-8 strengir þrenngjast að stafsínum, sem styttir kjarnareikning
- Einkastuðulakostir nota Myers-bituásamtækan þátt: stutt inntak fylgir einorðu leið, miðlungs inntak fylgir mörgum orðum á stacki, yfirþröskuld inntak endursendur í hlaðarúthlutun þegar `alloc` er virkt
- Styður hvaða óneikvæða setning-, eyðing- og skiptingarkosti sem er ásamt þröskuldatrösk, takmarkar bandbreidd eftir raunverulegum hornlínuskipti, með réttum höndun á núllkosti og ósamhverfum kostum
- Hreint öruggt Rust útfærslu, núll `unsafe`, getur starfað án úthlutunar innan stackamagns þegar `alloc` er óvirk

## Notadæmi

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Einkastuðullakostur byte breiðsluafstand (Myers-bituásamtækur).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD lengd sameiginlegrar fyrirsögn og eftirsögn.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8 strengur Unicode breiðsluafstandur.
  let d_uni = try_edit_str("kínslensk_prófunarfyrirsögn_甲乙丙_eftirsögn", "kínslensk_prófunarfyrirsögn_甲丁丙戊_eftirsögn").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Vottaður Levenshtein-afstandur í samhæfingu við merkingu PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Henda neikvæðum kostum.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Skilgreining gildis

- `Cost`: óneikvæður kostastafn, inniheldur `ins`, `del`, `sub` svæði og `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: villugerð, inniheldur `NegativeCost`, `InputTooLong`, `Overflow`, framkvæmir `Display` og `core::error::Error`
- `edit_bytes`: einkastuðullakostur byte-skurð breiðsluafstandur (krefst `alloc` eiginleiks)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: einkastuðullakostur breiðsluafstandur getur skilað villu, styður án úthlutunar `no_std` köll
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: nákvæmur vottaður breiðsluafstandur fyrir hvaða óneikvæða kosti sem er
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: vottaður breiðsluafstandur með þröskuldatrösk, skilar `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: útreiknar lengd lengstu sameiginlegu byte-fyrirsögn og eftirsögn með vektarskipunum
