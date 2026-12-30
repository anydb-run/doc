# tier_codec

Slāņota kompresijas un dekompresijas bibliotēka viena kodola atmiņas dzinējiem. Atkarībā no ieejas īpašībām un glabāšanas slāņa tiek izvēlēta saglabāšana nemainītā veidā vai LZ4 vai Zstd kompresija.

## Galvenās funkcijas

- `LocalTierCodec` var izmantot tikai tajā pavedienā, kurā tas tika izveidots. Pirmajā aizņēmumā ar `with_local_tier_codec` kaudzē tiek izveidots izlīdzināts kodētājs un dekodētājs, ko tas pats pavediens turpmāk izmanto atkārtoti, un tas tiek atbrīvots, kad pavediens noslēdzas. Iegults aizņēmums atgriež `CodecBusy`. Sākotnējo kadru dekodēšanai kodētājs un dekodētājs nav jāinicializē.
- Zīmogskaitļu un augstas entropijas ātrā atlase: automātiski identificē jau saspiestos zīmogskaitļus, piemēram, JPEG, PNG, WebP, MP4, HEIC, GZIP un ZSTD, un tos tieši apiet; lieliem ieejas blokiem ar FearlessSIMD veic izlases statistisko sadalījuma analīzi un atbalsto inherited_high_entropy caurlaidi, lai izvairītos no atkārtotas pārbaudes.
- Ieguvumi un drošības ierobežojumi: ja saspiešanas rādītājs ir mazāks par aptuveni 3,125 % vai ieeja ir pārāk maza, automātiski atgriežas pie Raw; stingri pārbauda dekompresijas robežas un dekodēšanas logu, lai novērstu dekompresijas bumbas.

## Lietošanas piemērs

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
