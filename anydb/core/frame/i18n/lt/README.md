# anydb_frame

Adaptyvieji kompresijos kadrai, užtikrinantys LZ4 kodavimą su CRC32 vientisumo patikromis įrašams, puslapiams ir išpylimo failams.

Trumpi ir nekompresuojami duomenų kroviniai saugomi nepakeisti; kadras pridedamas tik tada, kai kompresija iš tiesų suteikia naudos. Kadro antraštėje užrašomas pradinis ilgis ir IEEE CRC-32. Išpakavimo metu patikrinami magiškas skaičius, versija, ilgis ir kontrolinė suma, taip aptinkant duomenų apkarpymą bei pažeidimus. Numatytasis didžiausias išpakavimo rezultatų dydis yra 64 MiB.

## Naudojimas

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("pack");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("unpack") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("compressible payloads are framed"),
}
```

Dažnai atliekamiems kvietimams, naudokite tą patį buferį:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Sąsaja

- `Frame::pack_adaptive`: Trumpi ir nekompresuojami duomenų kroviniai grąžinami nepakeisti; pradiniai duomenų kroviniai, prasidedantys kadro magiškuoju skaičiumi, visada supakojami į kadrą, kad šios dvi formos galėtų būti atskirtos.
- `Frame::pack_adaptive_into`: Duomenys rašomi į kviečiančiojo buferį, o kompresijos buferis per atskirą `scratch` yra panaudojamas iš naujo; pakartotinai kompresuojant to paties dydžio duomenis, buferis nebeatnaujinamas nuliais.
- `Frame::unpack`: Nekadruoti duomenys tiesiogiai pasiskolinami; kadruoti duomenys išpakuojami ir grąžinami kaip nuosavi baitai.
