# myers_dist

Een `no_std`-compatibele bibliotheek voor Myers-bitsparallelle editieafstand en Ukkonen-bandgewogen Levenshtein-afstand, met ingebouwde gedeelde prefix- en suffixverwijdering op basis van [fearless_simd](https://crates.io/crates/fearless_simd).

Scenario's met eenheidskosten gebruiken het Myers-bitsparallelle pad; scenario's met niet-negatieve aangepaste gewichten en drempelafsnijding gebruiken de Ukkonen-asymmetrische bandgedynamische programmering. De semantiek is consistent met PostgreSQL `levenshtein` en `levenshtein_less_equal`.

## Prestatie-evaluatie

De evaluatieomgeving is Apple M2 Max; met

- ASCII-lengte 16: Myers 63,12 ns, scalair dynamisch programmeren 250,68 ns (3,97× versnelling)
- ASCII-lengte 64: Myers 277,41 ns, scalair dynamisch programmeren 3581,13 ns (12,91× versnelling)
- ASCII-lengte 128: Myers 857,79 ns, scalair dynamisch programmeren 18604,90 ns (21,69× versnelling)
- ASCII-lengte 255: Myers 2176,60 ns, scalair dynamisch programmeren 69448,55 ns (31,91× versnelling)
- Unicode-lengte 16: karakterslice 80,02 ns, tekenreeks 122,71 ns, scalair dynamisch programmeren 337,07 ns (4,21× versnelling)
- Unicode-lengte 64: karakterslice 369,12 ns, tekenreeks 650,58 ns, scalair dynamisch programmeren 4393,22 ns (11,90× versnelling)
- Unicode-lengte 128: karakterslice 1620,96 ns, tekenreeks 1163,87 ns, scalair dynamisch programmeren 18795,30 ns (11,60× versnelling)
- Unicode-lengte 255: karakterslice 3309,11 ns, tekenreeks 4949,59 ns, scalair dynamisch programmeren 72872,69 ns (22,02× versnelling)
- Gedeelde prefix van 256 bytes (afwijking op positie 240): vectorpad 6,69 ns, scalair pad 95,93 ns (14,33× versnelling)

## Kenmerken

- Gedeelde prefix en gedeelde suffix worden eerst via SIMD gescheiden; UTF-8-tekenreeksen worden bij karaktergrenzen gereduceerd, wat de berekeningslengte van de kern verkleint
- Eenheidskosten gebruiken het Myers-bitparallelisme-algoritme: korte invoer via het een-woordpad, middelgrote invoer via op-heap-multiple-woordblokken, zeer lange invoer valt terug op heap-allocatie wanneer `alloc` is ingeschakeld
- Ondersteunt willekeurige niet-negatieve invoeg-, verwijder- en vervangingsgewichten evenals drempelafsnijding; de bandbreedte wordt beperkt door de werkelijke diagonale verschuiving; nul-kosten en asymmetrische gewichten worden correct afgehandeld
- Puur veilige Rust-implementatie zonder `unsafe`; kan nog steeds allocatieloos draaien binnen de stackcapaciteit wanneer `alloc` is uitgeschakeld

## Gebruiksdemonstratie

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Eenheidskosten-bytewijze bewerking afstand (Myers bitparallelisme).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // SIMD-gedeelde prefix- en suffixlengte.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // UTF-8-tekenreeks Unicode-bewerkingsafstand.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Gewogen Levenshtein-afstand conform de semantiek van PostgreSQL.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Negatieve gewichten worden afgewezen.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Interfacebeschrijving

- `Cost`: structuur voor niet-negatieve operatiegewichten, bevat de velden `ins`, `del`, `sub` en `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: foutenum, omvat `NegativeCost`, `InputTooLong`, `Overflow`; implementeert `Display` en `core::error::Error`
- `edit_bytes`: eenheidskosten-bewerkingsafstand voor bytslices (vereist ingeschakelde `alloc`-feature)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: eenheidskosten-bewerkingsafstand die fouten kan retourneren, ondersteunt allocatieloze `no_std`-oproepen
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: exacte gewogen bewerkingafstand met willekeurige niet-negatieve gewichten
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: gewogen bewerkingafstand met drempelafsnijding, retourneert `min(distance, max_d + 1)`
- `common_prefix_len`, `common_suffix_len`: berekent de lengte van de langste gedeelde byt-prefi en -suffix op basis van vectorinstructies
