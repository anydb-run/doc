# burr_map

Bumped Ribbon Retrieval (BuRR) framvindsla fyrir stöðugar, aðeinskrifanlegar lykla-gildi uppreifir, sem styður gildageymslu á valfrjálsu bitabreyt (1 til 64 bita), svæðisaukgjörð nær neðri mörkum upplýsingafarðlegrafræðinnar, núllafritsjálfrar án samstillingskröfu og bandbundnar GF(2) víxlunarreikninga skotvarpa-skýringar byggðar á `fearless_simd`.

${ ./bench.md }

## Eiginleikar

- Hrein `no_std` + `alloc` framvindsla, enginn `unsafe` kóði
- Notar fjölhleðslubundna bandbundna línuskerfi og fláturgöf markgildi (bump threshold), endaatriði lendar í röðaðri nákvæmri endurbótasvæði, sem tryggir heppnað uppbyggingu eiginlegra lyklastarfanna
- Skrifin gildi er sjálfvirkt klipað niður með bitabreytmaska, við skýringu lykla sem ekki eru uppfærð er valfrjáls gildi af sömu bitabreyt komið til baka
- Strangt útgáfuauðkennandi rásframing, við afraðframing eru heilbrigðisvot, útgáfa, bitabreyt, rásmáls, upplýsingafylling og enda stokk að fullu staðfestar, styður núllafritsjálfrar á ósamstilltum stokkstökum
- Býður upp á aðalgreiningarlausa SIMD skotvarpa og fjórarleiðar þétta flutningskýringar fyrir algengar bitastök (8, 16, 32, 64 bita), endurtekur í compile-tíma staðallgildum í `no_std` umhverfi

## Notandadæmi

```rust
use burr_map::{BurrMap, BurrMapRef};

fn main() {
  let pair_li = [
    ("alpha", 11u64),
    ("beta", 22),
    ("gamma", 33),
    ("delta", 44),
  ];
  // Setja upp stöðuga, aðeinskrifanlega lykla-gildi uppreif með 8-bitum gildabreyt
  let map = BurrMap::from_key_vals(&pair_li, 8).expect("build burr map");
  for &(key, expected) in &pair_li {
    assert_eq!(map.get_key(key.as_bytes()), expected);
  }

  // Eftir raðframing, beint núllafritsjálfra lán fyrir skýringu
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

## Skýring á gagnasniðum

### BurrMap

- `from_pairs`: Byggir uppreif úr forgíggaðum `(hash, val)` pörum, hendir endurtekin gög og ógilda bitabreyt
- `from_key_vals`: Notar `ihash::hash64` til að gíga stök-lykla og byggja uppreif
- `get_hash` / `get_key`: Skýringu einstaks lykla
- `get_batch`: Þétta gíga-skýringu, skrifar sameiginlega forsíðu inn- og útgangsstokkastokka
- `len` / `is_empty` / `bits`: Tilbætur lyklafjölda, hvort tómt eða ekki og gildabreyt
- `bytes` / `overhead_ratio`: Tilbætur fulla stokkstakka rásframingar og auka svæðishlutfall miðað við kjarnaleiðar
- `to_bytes` / `from_bytes`: Rásframing og afraðframing með strangri staðfestingu tvinntölunotkunar
- `as_ref`: Lánar sem núllafritsjálfra `BurrMapRef`

### BurrMapRef

- `from_bytes`: Núll stakkauppfærsla staðfesting og lánar stokkstokka, án samstillingskröfu
- `get_hash` / `get_key` / `get_batch`: Skýringarsnið sem samræmist `BurrMap`
- `len` / `is_empty` / `bits`: Tilbætur lyklafjölda, hvort tómt eða ekki og gildabreyt

### Error

- `DuplicateKey`: Endurtekinn lykill í inntaki
- `InvalidBits`: Gildabreyt er ekki innan `1..=64`
- `InvalidFormat`: Ránstala, útgáfa, geymd merki, upplýsingafylling eða enda stokk er ógild
- `Truncated`: Inntaksstöð stoppað fyrir endu
- `InvalidLayout`: Höfuð, hleðslutölur eða endurbótasvæðis takmarkanir brotnað

## Tengt undirhöfð

- [ihash](https://crates.io/crates/ihash): Ákveðin, hraðvirk 64 bita ókryptuð gíga
- [fearless_simd](https://crates.io/crates/fearless_simd): Núll `unsafe` gagnvirkur SIMD upplýsingafræðileg upplýsingaafmörkun á milli kerfa
