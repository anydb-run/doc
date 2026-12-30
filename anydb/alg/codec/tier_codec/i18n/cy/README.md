# tier_codec

Llyfrgell deallwng a chodiwr cywasgu haenog ar gyfer injan storio un-gwên. Yn dibynnu ar nodweddion y mewnbwn a'r haen storio, mae'n dewis cadw'n gwreiddiol, cywasu LZ4 neu Zstd.

## Nodweddion craidd

- Dim ond ar y gwên a chreuodd `LocalTierCodec` y gellir ei ddefnyddio. Wrth benthyg am y tro cyntaf, mae `with_local_tier_codec` yn creu deallwng a chodiwr cyfadd ar y pile; mae'r un gwên yn ei ail-ddefnyddio ar gyfer defnyddiau dilynol, ac mae'n ei ryddhau pan fydd y gwên yn gorffen. Mae benthyg nythog yn dychwelyd `CodecBusy`. Nid oes angen cychwyn y deallwng a'r codiwr ar gyfer deallwng fframiau gwreiddiol.
- Rhifau hud a sgrinio cyflym entropi uchel: adnabod yn awtomatig rhifau hud wedi'u cywasgu fel JPEG, PNG, WebP, MP4, HEIC, GZIP, ZSTD a phasio o gwmpas yn uniongyrchol; defnyddio samplu dosbarthiad FearlessSIMD ar gyfer mewnbwn blociau mawr, a chefnogi trosglwyddo inherited_high_entropy i osgoi archwilio gwrthrychol.
- Elw a rhwystrau diogelwch: os yw'r gyfradd cywasgu yn llai na thua 3.125% neu os yw'r mewnbwn yn rhy bach, dychwelyd yn awtomatig i Raw; gwirio'n ddofn y terfyn uchaf dadgywasgu a'r ffenestr dadgodi i atal bomiau dadgywasgu.

## Dangosiad defnydd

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
