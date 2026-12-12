# anydb_frame

Çarçoveyên kompresyona adaptîf, ji bo tomaran, rûpelan û pelên zêdekomkirinê kodkirina LZ4 bi piştrastkirina temambûna CRC32 peyda dikin.

Barên kurt û barên ku nayên kompreskirin bi awayê xwe tên parastin; tenê dema ku kompresyon bi rastî feydeyê bide, çarçove tê zêdekirin. Sernavê çarçoveyê dirêjahiya orîjînal û IEEE CRC-32 tomar dike; di dema vekirina pakêtê de morka, guhertoyê, dirêjahî û koma kontrolê bi awayekî yekgirtî tên kontrolkirin, da ku qutbûn û xerabûn bên dîtin. Sînorê standard ê encama vekirinê 64 MiB e.

## Bikaranîn

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Pakêt kirin");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Vekirina pakêtê") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Barên kompresker çarçoveyê zêde dikin"),
}
```

Di bangkirinên pir caran de heman tampon dikare ji nû ve bên bikaranîn:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Pakêt kirin");
```

## Navgîn

- `Frame::pack_adaptive`: Barên kurt û barên ku nayên kompreskirin bi awayê xwe vedigerin; barên orîjînal ku bi morka çarçoveyê dest pê dikin her tim çarçoveyê zêde dikin, da ku her du form ji hev bên veqetandin.
- `Frame::pack_adaptive_into`: Daneyan di tampona bangker de dinivîse û bi `scratch`-eke serbixwe tampona kompresyonê ji nû ve bi kar tîne; dema heman mezinahî careke din tê kompreskirin, tampon ji nû ve sifir nake.
- `Frame::unpack`: Daneyên ku çarçove lê nehatiye zêdekirin rasterast wekî referans vedigerin; daneyên ku çarçove lê hatiye zêdekirin piştî vekirinê bitên xwe vedigerînin.
