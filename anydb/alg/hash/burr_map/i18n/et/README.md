# burr_map

Bumped Ribbon Retrievali (BuRR) rakendus staatilisele ainult-lugemisele mõeldud võtme-väärtuse kaardile, mis toetab suvalise bitilaiusega väärtuste salvestamist (1 kuni 64 biti), informatsiooniteooria alampiirile lähedast ruumikulu, joondamist nõudmatut nullkopeerimisvaadet ning `fearless_simd`-põhist ribastatud GF(2) vektoriseeritud skalaarkorrutise päringut.

${ ./bench.md }

## Omadused

- Puhas `no_std` + `alloc` rakendus ilma `unsafe`-koodita
- Kasutab mitmeastmelist ribastatud lineaarsüsteemi ja ämbrite ülevoolulävendit (bump threshold); viimased elemendid paigutatakse järjestatud täpse tagasipöördumistsooni, tagades ainulaadse võtmete kogumi edukas loomise
- Kirjutatavad väärtused kärbitakse automaatselt bitilaiuse maski järgi; olematu võtme päringul tagastatakse suvaline sama bitilaiusega väärtus
- Range versiooninumbriga serialiseerimisvorming; dekodeerimisel kontrollitakse täielikult märgisnumbrit, versiooni, bitilaiust, paigutust, täitebiteid ja lõpupärandit ning toetatakse suvalisele baitide joondusele lõigatud andmeplokkide nullkopeerimislaenutust
- Levinud baitidega joondatud bitilaiuste (8, 16, 32, 64 biti) jaoks pakub haru-vaba SIMD-skalaarkorrutist ja neljateedpidi põimitud partii-päringuid; `no_std`-keskkonnas langeb tagasi kompilatsiooniaegse baasvektori tasemele

## Kasutusnäide

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Looge staatiline ainult-lugemise kaart 8-bitiste väärtustega
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Serialiseerimise järel laenutage vaadet otse nullkopeerimise teel päringuteks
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

## Liidesed

### BurrMap

- `from_pairs`: loob kaardi eelnevalt hahhitatud `(hash, val)` paaridest ning tõrjub duplikaathahhid ja üle piiri olevad bitilaiused
- `from_key_vals`: hahhitab baitvõtmed `ihash::hash64` abil ning loob kaardi
- `get_hash` / `get_key`: ühe võtme päring
- `get_batch`: partii-päring hahhide põhjal, kirjutades sisendi- ja väljundlõigete ühise algosa
- `len` / `is_empty` / `bits`: tagastab võtmete arvu, tühjuse ning väärtuste bitilaiuse
- `bytes` / `overhead_ratio`: tagastab täieliku serialiseeritud mahu baitides ning suhtelise lisaruumi ideaalse alampiiri suhtes
- `to_bytes` / `from_bytes`: koodib ja dekodeerib range kontrolliga binaarvormingut
- `as_ref`: laenutab nullkopeerimisvaate `BurrMapRef`

### BurrMapRef

- `from_bytes`: kontrollib ja laenutab baitide lõiku ilma heap-eralduseta, joondamist ei nõuta
- `get_hash` / `get_key` / `get_batch`: samad päringuliidesed nagu `BurrMap`-il
- `len` / `is_empty` / `bits`: tagastab võtmete arvu, tühjuse ning väärtuste bitilaiuse

### Error

- `DuplicateKey`: sisendis on dubleeritud võtmehaši
- `InvalidBits`: väärtuse bitilaius ei kuulu vahemikku `1..=64`
- `InvalidFormat`: maagiline number, versioon, reserveeritud lipud, täitebidad või lõpubytsid on kehtetud
- `Truncated`: sisendpuffer lõppes ennatlikult
- `InvalidLayout`: pealkirja, kihiparameetrite või tagasivõttu ala piirangud on rikutud

## Seotud sõltuvused

- [ihash](https://crates.io/crates/ihash): deterministlik kiire 64-bitine mittekrüptograafiline haši
- [fearless_simd](https://crates.io/crates/fearless_simd): null `unsafe`-koodi platvormiülesene SIMD-abstraktsioon
