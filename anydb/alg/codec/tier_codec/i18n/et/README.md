# tier_codec

Ühe tuuma salvestusmootorile mõeldud kihiline kompressiooni- ja dekompressioonikodekite teek. Sisendomaduste ja salvestuskihi põhjal valitakse algupärane säilitamine, LZ4- või Zstd-kompressioon.

## Põhiomadused

- `LocalTierCodec` on kasutatav ainult selle loonud lõimes. `with_local_tier_codec` loob esimesel laenamisel hunnikus joondatud kodeki ning taaskasutab seda samas lõimes hiljem; lõime lõppemisel vabastatakse see. Pesastatud laenamine tagastab `CodecBusy`. Algupäraste kaadrite dekodeerimine ei vaja kodeki lähtestamist.
- Maagiaarvud ja kõrgentroopia kiirekuju: tuvastab automaatselt JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD jt juba kokkupressitud maagiaarvud ja suunab need otse mööda; suurte sisendite puhul proovide põhjal rakendatakse FearlessSIMD statistilist jaotust; toetab inherited_high_entropy läbisaatmist korduvate uuringute vältimiseks.
- Tulu ja ohutuskaitse: kui kokkupressimissuhtarv on alla ligikaudu 3,125% või sisend on liiga väike, lülitatakse automaatselt üle Raw-formaatile; dekompressiooni ülempiiri ja dekodeerimise akna ranget kontrolli viiakse läbi dekompressiooniplahvuste vältimiseks.

## Kasutuse näide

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
