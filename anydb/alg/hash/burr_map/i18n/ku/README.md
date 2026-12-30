# burr_map

Pêkanîna Bumped Ribbon Retrieval (BuRR) ji bo nexşandina statîk a tenê-xwendinê ya key-value, ku hilanîna nirxan bi firehiya bitê ya her cure (ji 1 heta 64 bit), xerckirina cihê nêzî sînorê teoriya agahiyê, dîtinên kopî-nekirî bê daxwaza hevrêzkirinê, û lêpirsînên dot-producta vektorî ya GF(2) bi şêwaza şerîtkirî li ser bingeha `fearless_simd` piştgirî dike.

${ ./bench.md }

## Taybetmendî

- Pêkanîna tenê bi `no_std` + `alloc`, bê kodê `unsafe`
- Bi pergala xêzikî ya şerîtkirî ya gelek-qatî û sînorê derketina ji quncikan (bump threshold) bikar tîne; hêmanên dawî dikevin herêma paşveçûna rêkûpêk û rast, da ku avakirina komkeyên yekta bi serkeftî pêk were
- Nirxên hatine nivîsandin bi awayekî xweber li gorî maskeya firehiya bitê tên qutkirin; dema keyeke nehatî tomar kirin tê lêpirsîn, nirxekî bi heman firehiya bitê yê her cure tê vegerandin
- Formata serialîzasyonê ya bi guhertoyeke hişk; di dema dekodkirinê de morka sereke, guhertoyê, firehiya bitê, rêzkirinê, bitên dagirtinê û zêdehiya dawî bi temamî kontrol dike; destûr dide deynkirina kopî-nekirî ji bo her qutkirina byteyan a bi hevrêzkirina her cure
- Ji bo firehiyên bitê yên gelemperî yên hevrêzkirî yên byteyê (8, 16, 32, 64 bit), dot-productên SIMD ên bê şax û lêpirsînên komî yên çar-rihî pêşkêş dike; di hawîrdora `no_std` de jî vedigere asta vektorên bingehîn ên di dema derbirînê de

## Nîşandana bikaranînê

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Nexşeyeke statîk a tenê-xwendinê bi firehiya nirxê ya 8 bit ava bike
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Piştî serialîzasyonê, rasterast bi dîtina kopî-nekirî deynkirî lêpirsînê bike
  let wire = map.to_bytes();
  let view = BurrMapRef::from_bytes(&wire).expect("borrow burr map");
  assert_eq!(view.get_key(b"beta"), 22);
  println!(
    "len={} bits={} bytes={} overhead={:.4}",
    map.len(),
    map.bits(),
    map.bytes(),
    map.overhead_ratio(),
  );
}
```

## Şiroveya navgînên APIyê

### BurrMap

- `from_pairs`: Ji cotên pêş-haşkirî yên `(hash, val)` nexşeyek ava dike; hashên dubare û firehiyên bitê yên derveyî sînor red dike
- `from_key_vals`: Piştî hashkirina keyên bytean bi `ihash::hash64` nexşeyek ava dike
- `get_hash` / `get_key`: Lêpirsîna keyeke tenê
- `get_batch`: Lêpirsîna komî ya hashan; pêşgirêka hevpar a qutkirinên têketinê û derketinê dinivîse
- `len` / `is_empty` / `bits`: Hejmara keyan, vala bûn an nebûn û firehiya bitê ya nirxan vedigerîne
- `bytes` / `overhead_ratio`: Hejmara giştî ya byteên serialîzekirî û rêjeya cihê zêde li gorî sînorê îdeal vedigerîne
- `to_bytes` / `from_bytes`: Formata bînarî ya kodkirin û dekodkirinê bi kontrola hişk
- `as_ref`: Wekî dîtina kopî-nekirî ya `BurrMapRef` deyn dike

### BurrMapRef

- `from_bytes`: Bê veqetandina heapê byte slicean kontrol dike û deyn dike; daxwaza hevrêzkirinê tune ye
- `get_hash` / `get_key` / `get_batch`: Navgînên lêpirsînê yên bi `BurrMap` re yek
- `len` / `is_empty` / `bits`: Hejmara keyan, vala bûn an nebûn û firehiya bitê ya nirxan vedigerîne

### Error

- `DuplicateKey`: Di têketinê de hashek keyê dubare heye
- `InvalidBits`: Firehiya bitê ya nirxê di navbera `1..=64` de nîne
- `InvalidFormat`: Morka sereke, guhertoyê, nîşanên veqetandî, bitên dagirtinê an byteyên dawî neqanûnî ne
- `Truncated`: Buffera têketinê berî dawî bi dawî dibe
- `InvalidLayout`: Sînorkirinên serê, parametreyên qatan an herêma paşveçûnê hatine binpêkirin

## Girêdayiyên têkildar

- [ihash](https://crates.io/crates/ihash): Hasheke neşîfrekirî ya diyarker, bilez û 64-bit
- [fearless_simd](https://crates.io/crates/fearless_simd): Abstraksiyona SIMD ya çend-platformî bê `unsafe`
