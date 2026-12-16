# anydb_frame

Adaptivni kompresijski okvirji, ki zagotavljajo LZ4 kodiranje s CRC32 preverjanjem celovitosti zapisov, strani in datotek prelivanja.

Kratke in nestisljive vsebine se shranijo nespremenjene; okvir se doda le, ko kompresija dejansko prinese korist. V glavi okvirja sta zapisana prvotna dolžina in IEEE CRC-32. Ob razpakiranju se preverijo čarobna številka, različica, dolžina in kontrolna vsota, s čimer zaznamo skrajšanje in poškodbe. Privzeta največja velikost razpakiranih izhodnih podatkov je 64 MiB.

## Uporaba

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

Pri pogostih klicih ponovno uporabite isti medpomnilnik:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Vmesnik

- `Frame::pack_adaptive`: Kratke in nestisljive vsebine se vrnejo nespremenjene; surove vsebine, ki se začnejo s čarobno številko okvirja, se vedno ovijejo v okvir, kar zagotavlja, da je mogoče obliki razlikovati.
- `Frame::pack_adaptive_into`: Podatke zapiše v medpomnilnik kliceča in preko ločenega medpomnilnika `scratch` ponovno uporabi kompresijski medpomnilnik; pri ponovljeni kompresiji enake velikosti medpomnilnika ne ponovno izniči.
- `Frame::unpack`: Nepakirani vhod se neposredno posodi; pakirani vhod se razpakira in vrne kot lastniški bajti.
