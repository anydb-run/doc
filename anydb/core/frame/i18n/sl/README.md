# anydb_frame

Adaptivni stiskalni okvirji, ki za zapise, strani in prelitvene datoteke zagotavljajo kodiranje LZ4 s preverjanjem celovitosti CRC32.

Kratke in nestisljive obremenitve se ohranijo nespremenjene; okvir se doda le, če stiskanje dejansko prinese korist. Glava okvirja beleži prvotno dolžino in IEEE CRC-32; med razpakiranjem se enotno preverijo čarobna številka, različica, dolžina in kontrolna vsota, s čimer se odkrijejo skrajšanja in poškodbe. Privzeta zgornja meja razstisnjenih podatkov je 64 MiB.

## Uporaba

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Pakiranje");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Razpakiranje") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Stisljive obremenitve dobijo okvir"),
}
```

Pogosti klici lahko ponovno uporabijo isti blok predpomnilnika:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Pakiranje");
```

## Vmesniki

- `Frame::pack_adaptive`: kratke in nestisljive obremenitve vrne nespremenjene; obremenitve, ki se začnejo s čarobno številko okvirja, vedno dobijo okvir, da ostanejo obliki ločljivi.
- `Frame::pack_adaptive_into`: zapiše v predpomnilnik kličočega koda in za ponovno uporabo predpomnilnika za stiskanje uporabi ločeno polje `scratch`; pri ponovnem stiskanju podatkov enake velikosti ga ni več treba ponastavljati na nič.
- `Frame::unpack`: vhod brez okvirja se neposredno posodi, vhod z okvirjem pa po razstiskanju vrne lastno sekvenco bajtov.
