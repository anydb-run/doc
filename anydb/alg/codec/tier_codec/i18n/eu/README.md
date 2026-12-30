# tier_codec

Nukleo bakarreko biltegiratze-motorrerako geruzatutako konpresio-kodeka liburutegia. Sarrerako ezaugarrien eta biltegiratze-geruzaren arabera, jatorriz gordetzea, LZ4 edo Zstd konpresioa aukeratzen du.

## Ezaugarri nagusiak

- `LocalTierCodec` sortu duen harian soilik erabil daiteke. `with_local_tier_codec` lehen aldiz maileguan hartzean, heap-ean sortzen du konpresio-kodeka alineatua; hari bereko ondorengo erabilerek berrerabiltzen dute, eta haria irtetean askatzen da. Mailegu habiaratuek `CodecBusy` itzultzen dute. Fotograma gordinak deskodetzeko ez da kodeka hasieratu behar.
- Magikoak eta entropia-handiko datuen azkar-sailkapena: automatikoki identifikatzen ditu JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD eta bestelako fitxategi konprimatuen magikoak, eta zuzenean saihesten ditu; sarrera handietan laginketa-bidez FearlessSIMD erabiltzen du banaketa estatistikoa neurtzeko, eta inherited_high_entropy transmititzeko aukera ematen du, bilaketa berririk egin ez dadin.
- Eraginkortasuna eta segurtasun-babesneurriz: konpresio-errendimendua 3.125% ingurukoa baino txikiagoa bada edo sarrera txikiegia bada, automatikoki itzultzen da Rawi; gainera, zorrotz egiaztatzen ditu deskonpresio-muga eta dekodifikazio-leihotia, deskonpresio-bonben aurka babesteko.

## Erabilera-adibidea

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
