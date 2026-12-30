# burr_map

Gweithrediad Bumped Ribbon Retrieval (BuRR) ar gyfer mapio allwedd-gwerth statig darllen-unig, sy'n cefnogi storio gwerthoedd o unrhyw led bit (1 i 64 bit), defnydd gofod sy'n agos at isafterfyn y theori gwybodaeth, golwg cludo-sero heb unrhyw ofynion aliniad, a chwestiynau cynnyrch pwynt fectorol GF(2) bandiedig yn seiliedig ar `fearless_simd`.

${ ./bench.md }

## Nodweddion

- Weithrediad `no_std` + `alloc` pur, heb unrhyw god `unsafe`
- Defnyddio system llinol haenog bandiedig a throthwy gorgyffwrdd bwcedi (bump threshold), gyda'r elfennau olaf yn disgyn i ardal ôl-drochi drefnus a chywir, gan sicrhau bod casglu'r set allweddi unigryw yn llwyddo
- Caiff gwerthoedd a ysgrifennir eu torri'n awtomatig yn ôl mask y led bit; pan fydd chwiliad am allwedd heb ei chynnwys yn digwydd, dychwelir unrhyw werth o'r un led bit
- Fformat seilio-strwythurol llym â rhif fersiwn; wrth ddecodeiddio, gwirir yn llawn y matheg hud, y fersiwn, y led bit, y drefn, y bitiau llenwi a'r gormodder olaf, ac mae'n cefnogi benthyg cludo-sero o doriadau bwtiau ag unrhyw aliniad
- Ar gyfer ledledau bit cyffredin a aliniwyd â bwtiau (8, 16, 32, 64 bit), mae'n darparu cynnyrch pwynt SIMD heb ganghennau a chwiliadau swmp pedair-lwybr cydblethu, ac yn amgylchedd `no_std` mae'n dychwelyd i lefel fectorau safonol a gyfansawdd yn ystod y compiliad

## Dangosiad defnydd

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Lluniwch map statig darllen-unig â led gwerth 8 bit
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Ar ôl seilio-strwythuro, menterwch olwg cludo-sero yn uniongyrchol i chwilio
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

## Esboniad o'r rhyngwyneb

### BurrMap

- `from_pairs`: Lluniwch y map o bârau `(hash, val)` a phre-hashwyd, gan wrthod hashiau dyblyg a ledledau bit y tu hwnt i'r ystod
- `from_key_vals`: Lluniwch y map ar ôl hashio allweddi bwtiau gyda `ihash::hash64`
- `get_hash` / `get_key`: Chwiliad allwedd sengl
- `get_batch`: Chwiliad hashio swmp, gan ysgrifennu'r rhagflaenydd cyffredin i doriadau'r mewnbwn a'r allbwn
- `len` / `is_empty` / `bits`: Dychwelir nifer yr allweddi, a yw'n wag, a led bit y gwerthoedd
- `bytes` / `overhead_ratio`: Dychwelir nifer y bwtiau yn y fformat seilio-strwythurol cyflawn a chyfran y gofod ychwanegol o'i gymharu â'r isafterfyn delfrydol
- `to_bytes` / `from_bytes`: Codio a decodeiddio'r fformat binêr â gwiriadau llym
- `as_ref`: Benthycwch fel golwg cludo-sero `BurrMapRef`

### BurrMapRef

- `from_bytes`: Gwirio a benthycu toriad bwtiau heb ddyfynnu'r pentwr, heb unrhyw ofynion aliniad
- `get_hash` / `get_key` / `get_batch`: Rhyngwynebau chwilio sy'n gyda `BurrMap`
- `len` / `is_empty` / `bits`: Dychwelir nifer yr allweddi, a yw'n wag, a led bit y gwerthoedd

### Error

- `DuplicateKey`: Mae hash allwedd dyblyg yn y mewnbwn
- `InvalidBits`: Nid yw led bit y gwertho
- `InvalidFormat`：maic, fersiwn, baneri cadw, bitiau llenwi neu geidiau terfynol anghyfreithlon
- `Truncated`：mae'r bwffer mewnbwn yn dod i ben yn gynnar
- `InvalidLayout`：mae'r pen, paramedrau haen neu gyfyngiadau ardal ôl-dod wedi'u torri

## Dibyniaethau cysylltiedig

- [ihash](https://crates.io/crates/ihash)：hash 64-bit di-amgryfiant, penodol a chyflym
- [fearless_simd](https://crates.io/crates/fearless_simd)：abstractiad SIMD aml-blatfform heb unrhyw `unsafe`
