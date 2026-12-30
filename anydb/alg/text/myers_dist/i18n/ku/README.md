# myers_dist

Pîştevaniya `no_std` ji bo knava dûrahiya editkirina parallel-bît-a Myers û dûrahiya Levenshtein-a giranandî ya bendarî ya Ukkonen, bi birêxistina jêbirina pêşgir û paşgir-a hevpar li ser bingeha [fearless_simd](https://crates.io/crates/fearless_simd).

Senaryoya bi lêçûn-a yekîneyê rêya parallel-bît-a Myers bi kar tîne; senaryoya giranî-yên xweyî yên ne-negatîf û kêşana bi ast rêya plandînamîka dinamîk-a bendarî ya asîmetrîk-a Ukkonen bi kar tîne; semantîk bi PostgreSQL `levenshtein` û `levenshtein_less_equal` ve hevwate ye.

## Nirxandina performansê

Hawirdûna nirxandinê Apple M2 Max e; bi profila `bench` (dîwarandina dema hemû-hevbendkirinê) li ser bingeha lêkolîna rastîn; nîşana hevwateya hemû rêyan wekhev e.

- Dirêjîya ASCII 16: Myers 63.12 ns, plandînamîka dinamîk-a skalar 250.68 ns (leztin 3.97 qat)
- Dirêjîya ASCII 64: Myers 277.41 ns, plandînamîka dinamîk-a skalar 3581.13 ns (leztin 12.91 qat)
- Dirêjîya ASCII 128: Myers 857.79 ns, plandînamîka dinamîk-a skalar 18604.90 ns (leztin 21.69 qat)
- Dirêjîya ASCII 255: Myers 2176.60 ns, plandînamîka dinamîk-a skalar 69448.55 ns (leztin 31.91 qat)
- Dirêjîya Unicode 16: qutilina tîpan 80.02 ns, rerûnok 122.71 ns, plandînamîka dinamîk-a skalar 337.07 ns (leztin 4.21 qat)
- Dirêjîya Unicode 64: qutilina tîpan 369.12 ns, rerûnok 650.58 ns, plandînamîka dinamîk-a skalar 4393.22 ns (leztin 11.90 qat)
- Dirêjîya Unicode 128: qutilina tîpan 1620.96 ns, rerûnok 1163.87 ns, plandînamîka dinamîk-a skalar 18795.30 ns (leztin 11.60 qat)
- Dirêjîya Unicode 255: qutilina tîpan 3309.11 ns, rerûnok 4949.59 ns, plandînamîka dinamîk-a skalar 72872.69 ns (leztin 22.02 qat)
- Pêşgir-a hevpar 256 bayt (ne-lihevhatin li cihê 240): rêya vektorî 6.69 ns, rêya skalar 95.93 ns (leztin 14.33 qat)

## Taybetmendî

- Pêşgir û paşgir-a hevpar beriya her tiştî bi SIMD têne jêbirin; rerûnokên UTF-8 li sînorên tîp têne komkirin, dirêjîya hesabkirina bingehîn kêm dibe
- Lêçûn-a yekîneyê algorîtmaya parallel-bît-a Myers bi kar tîne: daxuyanîn-a kurt rêya yek-peyva bi kar tîne, daxuyanîn-a navîn rêya pir-peyva li ser stoka bi kar tîne, daxuyanîn-a pir dirêj dema `alloc` çalak be vegeriya belavkirina heap
- Pîştevaniya giranî-yên ne-negatîf yên her-çend ji bo zêdekirin, derxistin û guhertin û kêşana bi ast; banga bi qonaxeke rastîn a astengkirinê ve sînordar dike; girêdana rast a lêçûn-a sifir û giranî-yên asîmetrîk
- Enkurdana bixeter a Rust, sifir `unsafe`; dema `alloc` astengkirî be, hîn jî di nav qebiliyeta stoka de bê belavkirin dikare bike

## Nîşandana bikaranînê

```rust
use myers_dist::{
  Cost, common_prefix_len, common_suffix_len, edit_bytes, try_distance_str,
  try_distance_str_less_equal, try_edit_str,
};

fn main() {
  // Dûrahiya editkirina baytan bi lêçûn-a yekîneyê (Myers parallel-bît).
  let d_bytes = edit_bytes(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  assert_eq!(d_bytes, 3);

  // Dirêjîya pêşgir û paşgir-a hevpar a SIMD.
  let prefix = common_prefix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  let suffix = common_suffix_len(b"prefix_kitten_suffix", b"prefix_sitting_suffix");
  println!("unit_bytes={d_bytes} common_prefix={prefix} common_suffix={suffix}");

  // Dûrahiya editkirina Unicode ya rerûnokên UTF-8.
  let d_uni = try_edit_str("中文测试前缀_甲乙丙_后缀", "中文测试前缀_甲丁丙戊_后缀").expect("valid");
  assert_eq!(d_uni, 2);
  println!("unit_unicode={d_uni}");

  // Dûrahiya Levenshtein-a giranandî ya bi semantîk-a PostgreSQL ve hevbere.
  let cost = Cost::try_new(2, 3, 5).expect("non-negative costs");
  let d_weighted = try_distance_str("kitten", "sitting", cost).expect("valid");
  let d_capped = try_distance_str_less_equal("kitten", "sitting", cost, 6).expect("valid");
  println!("weighted={d_weighted} capped_at_6={d_capped}");
  assert_eq!(d_capped, 7);

  // Giranî-yên negatîf tên redkirin.
  assert!(Cost::try_new(1, -1, 1).is_err());
}
```

## Ravekirina rûkarê

- `Cost`: cureya giranî-yên operasyon-a ne-negatîf, bi qadên `ins`, `del`, `sub` û `UNIT`, `new`, `try_new`, `is_unit`
- `Error`: enum-a xetayê, ku `NegativeCost`, `InputTooLong`, `Overflow` dihewîne, `Display` û `core::error::Error` pêk tîne
- `edit_bytes`: dûrahiya editkirina qutilina baytan bi lêçûn-a yekîneyê (hewce ye taybetmendiya `alloc` çalak be)
- `try_edit_bytes`, `try_edit_chars`, `try_edit_str`: dûrahiya editkirina lêçûn-a yekîneyê ku xetayê dixe; pîştevaniya bixebata bê-belavkirin a `no_std`
- `try_distance_bytes`, `try_distance_chars`, `try_distance_str`: dûrahiya editkirina giranandî ya rast li bin giranî-yên ne-negatîf yên her-çend
- `try_distance_bytes_less_equal`, `try_distance_chars_less_equal`, `try_distance_str_less_equal`: dûrahiya editkirina giranandî bi kêşana bi ast ve, `min(distance, max_d + 1)` vedigerîne
- `common_prefix_len`, `common_suffix_len`: li ser bingeha fermanên vektorî, dirêjîya herî dirêj a pêşgir û paşgir-a baytan a hevpar dihîsîne
