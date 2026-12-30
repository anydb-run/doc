# tier_codec

Vieno branduolio saugojimo variklio sluoksniuota kompresijos ir dekompresijos biblioteka. Atsižvelgiant į įvesties ypatybes ir saugojimo sluoksnį, pasirenkamas išsaugojimas be pakeitimų, LZ4 arba Zstd kompresija.

## Pagrindinės savybės

- `LocalTierCodec` galima naudoti tik tą giją, kurioje jis sukurtas. Su `with_local_tier_codec` pirmą kartą skolinantis krūvoje sukuriamas sulygiuotas koduotuvas ir dekoduotuvas, vėlesniems tos pačios gijos skolinimams jis naudojamas pakartotinai, o gijai pasibaigus išleidžiamas. Įterptinis skolinimas grąžina `CodecBusy`. Pradinio kadro dekodavimui koduotuvo ir dekoduotuvo inicijuoti nereikia.
- Skaitmeniniai požymiai ir didelio entropijos spartintasis atranka: automatiškai atpažįsta jau suspaustų failų skaitmeninius požymius – JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD ir kt. – bei juos tiesiogiai apeina; didelių įvesties blokų atveju imtinai renka statistinį pasiskirstymą naudodama FearlessSIMD, palaiko paveldėto didelio entropijos žymos inherited_high_entropy perdavimą, kad būtų išvengta pakartotinių bandymų.
- Nauda ir saugumo apsaugos: kai suspaudimo rodiklis nesiekia maždaug 3,125 % arba įvestis per maža, automatiškai grįžtama prie Raw; griežtai tikrinami dekompresijos apribojimai ir dekodavimo langas, kad būtų užkirstas kelias dekompresijos bomboms.

## Naudojimo demonstracija

```rust
use tier_codec::{LocalTierCodec, TierProfile};

fn main() {
  let mut codec = LocalTierCodec::new().unwrap();
  let input = b"example-structured-object-payload-for-tier-codec-".repeat(16);
  let enc = codec.encode(&input, TierProfile::Hot, false).unwrap();
  let dec = codec
    .decode_ref(enc.codec, &enc.payload, enc.raw_len, None)
    .unwrap();
  assert_eq!(dec, input);
}
```
