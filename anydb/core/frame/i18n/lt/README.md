# anydb_frame

Adaptyvusis kompresavimo kadras, užrašams, puslapiams ir perpildymo failams teikiantis LZ4 kodavimą su CRC32 vientisumo patikra.

Trumpos apkrovos ir nespaudžiamos apkrovos išsaugomos nepakeistos; kadras pridedamas tik tada, kai kompresija iš tiesų duoda naudos. Kadrų antraštėje užrašomas pradinis ilgis ir IEEE CRC-32; išpakavimo metu vieningai tikrinamas magiškas skaičius, versija, ilgis ir kontrolinė suma, todėl galima aptikti apkarpytus ir sugadintus duomenis. Išspausto rezultato numatytasis viršutinis dydis – 64 MiB.

## Naudojimas

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Pakavimas");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Išpakavimas") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Spaudžiamai apkrovai bus pridėtas kadras"),
}
```

Dažnai kviečiant funkciją galima naudoti tą patį buferį:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Pakavimas");
```

## Sąsajos

- `Frame::pack_adaptive`: trumpas apkrovas ir nespaudžiamas apkrovas grąžina nepakeistas; pradinės apkrovos, prasidedančios kadrų magiškuoju skaičiumi, visada supakavamos į kadrus, kad abi formos būtų atskiriamos.
- `Frame::pack_adaptive_into`: rašo į kviečiančiojo buferį ir atskirame `scratch` buferyje pakartotinai naudoja kompresijos buferį; pakartotinai spaudžiant to paties dydžio duomenis buferis nebeišvaldomas.
- `Frame::unpack`: įvestis be kadrų tiesiog pasiskolina; įvestis su kadrais išspaudžiama ir grąžinami savarankiški baitai.
