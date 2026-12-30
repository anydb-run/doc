# tier_codec

Bibliotekë shtresore kompresimi/dekompresimi për motor ruajtjeje me një bërthamë. Zgjedh mes ruajtjes së pandryshuar, kompresimit LZ4 ose Zstd sipas karakteristikave të hyrjes dhe shtresës së ruajtjes.

## Karakteristikat kryesore

- `LocalTierCodec` mund të përdoret vetëm në fijezën që e krijoi. `with_local_tier_codec` gjatë huazimit të parë krijon në grumbull një kodues të rreshtuar; ri-përdoret më pas në të njëjtën fijezë dhe çlirohet kur fijeza përfundon. Huazimi i ngjizur kthen `CodecBusy`. Dekodimi i kuadroveve origjinale nuk kërkon inicializimin e koduesit.
- Filtrim i shpejtë i numrave magjikë dhe i entropisë së lartë: njeh automatikisht numrat magjikë të formateve të kompresuara si JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD dhe i anashkalon drejtpërdrejt; për blloqet e mëdha të hyrjeve përdor FearlessSIMD për analizë statistikore të shpërndarjes, mbështet përcjelljen transparente të inherited_high_entropy për të shmangur zbulim të përsëritur.
- Përfitime dhe masa sigurie: kur norma e kompresimit është më e ulët se rreth 3.125% ose kur hyrja është shumë e vogël, kthehet automatikisht te Raw; kontrollon rreptësisht kufirin e dekomprimimit dhe dritaren e dekodimit për të parandaluar bombat e dekomprimimit.

## Demonstrim i përdorimit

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
