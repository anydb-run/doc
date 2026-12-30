# burr_map

Utekelezwaji wa Bumped Ribbon Retrieval (BuRR) kwa mpangilio statiki wa kupima-tatu wa tupi na thamani, unayoruhusu hifadhi ya thamani kwa urefu wowote wa biti (1 hadi 64), gharama ya nafasi iliyo karibu na kiwango cha chini cha nadharia ya habari, maoni ya kopu-sifuri bila mahitaji ya mlinganyo, na utafutaji wa zao la ndege la vekta ya mawimbi ya GF(2) unaozalishwa na `fearless_simd`.

${ ./bench.md }

## Sifa

- Utekelezwaji safi wa `no_std` + `alloc`, bila kodi ya `unsafe`
- Inatumia mifumo ya mstari ya mawimbi ya pembeni-nyingi na kiwango cha kufurika cha vikoo (bump threshold); vitu vya mwisho huingia kwenye eneo la kurejea kwa usahihi lililopangwa, na kuhakikisha uundaji wa seti ya tupi zilizotambulika unafanikiwa
- Thamani zilizowekwa zinakatawa kiotomatiki kwa kizuizi cha urefu wa biti; utafutaji wa tupi zisizohifadhiwa hurejeleza thamani yoyote ya urefu sawa wa biti
- Muundo wa msiriwa wa umuhimu ulio na idadi ya jumla; wakati wa kushawishi, ukaguzi kamili wa namba za umuhimu, idadi ya jumla, urefu wa biti, mpangilio, biti za kupanda na mabaki ya mwisho; inaruhusu kusimamiza kwa kopu-sifuri kwa sehemu yoyote ya baeti bila mahitaji ya mlinganyo
- Kwa urefu wa kawaida wa mlinganyo wa baeti (8, 16, 32, 64 biti), inatoa zao la ndege la SIMD lisilo na kugawanyika na utafutaji wa jumla wa njia nne zilizopangwa; katika mazingira ya `no_std` hurejea hadi kiwango cha vekta ya msingi ya wakati wa kuunganisha

## Mfano wa Matumizi

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Kuunda mpangilio statiki wa kupima-tatu wa tupi na thamani kwa urefu wa thamani wa biti 8
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Baada ya kuandika kwa msiriwa, tumia moja kwa moja maoni ya kopu-sifuri kwa utafutaji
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

## Maelezo ya Kikoa

### BurrMap

- `from_pairs`: Kuunda mpangilio kutoka kwa jozi `(hash, val)` zilizotajwa awali, kukataa kadirio zilizojirudia na urefu wa biti liyotoka kwenye mipaka
- `from_key_vals`: Kutumia `ihash::hash64` kutaja tupi za baeti kisha kuunda mpangilio
- `get_hash` / `get_key`: Utafutaji wa tupi moja
- `get_batch`: Utafutaji wa jumla wa kadirio, kuandika kichwa cha pamoja cha sehemu za wigo na tokeo
- `len` / `is_empty` / `bits`: Kurudi idadi ya tupi, ukoma na urefu wa biti ya thamani
- `bytes` / `overhead_ratio`: Kurudi idadi kamili ya baeti za msiriwa na uwiano wa nafasi ya ziada dhidi ya kiwango cha chini cha nadharia
- `to_bytes` / `from_bytes`: Muundo wa baeti wenye kuandika na kushawishi uliokaguliwa kwa uangalifu
- `as_ref`: Kusimamiza kama maoni ya kopu-sifuri `BurrMapRef`

### BurrMapRef

- `from_bytes`: Ukaguzi bila kujenga kwenye halmashauri, kusimamiza sehemu ya baeti, bila mahitaji ya mlinganyo
- `get_hash` / `get_key` / `get_batch`: Kikoa cha utafutaji kinacholingana na `BurrMap`
- `len` / `is_empty` / `bits`: Kurudi idadi ya tupi, ukoma na urefu wa biti ya thamani

### Error

- `DuplicateKey`: Wigo una kadirio zilizojirudia
- `InvalidBits`: Urefu wa biti ya thamani hauko kati ya `1..=64`
- `InvalidFormat`: Namba za umuhimu, idadi ya jumla, alama zilizohifadhiwa, biti za kupanda au baeti za mwisho si sahihi
- `Truncated`: Kumbukumbu ya wigo inamalizwa mapema
- `InvalidLayout`: Masharti ya kichwa, vigezo za pembeni au eneo la kurudi yamevunjwa

## Vitisho Vilivyohusiana

- [ihash](https://crates.io/crates/ihash): Kadirio la uwazi la kasi-64 lisilo la siri
- [fearless_simd](https://crates.io/crates/fearless_simd): Mfumo wa SIMD kwa mifumo mbalimbali bila `unsafe`
