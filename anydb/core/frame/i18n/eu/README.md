# anydb_frame

Marko adaptiboki konprimituak, erregistroetarako, orrietarako eta gainidazte-fitxategietarako CRC32 osotasun-egiaztapenarekin LZ4 kodeak ematen ditu.

Zama laburrak eta konprimaezinak jatorrizko moduan gordetzen dira; markoa gehitzen da soilik konpresioak benetako abantaila ematen duenean. Marko-buruan jatorrizko luzera eta IEEE CRC-32 erregistratzen dira; despaketeatzean, magikoa, bertsioa, luzera eta egiaztapen-batura batera egiaztatzen dira, mozketa eta hondamendia detektatzeko. Deskonpresioaren emaitzaren lehenetsitako muga 64 MiB da.

## Erabilera

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Paketeatzea");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Despaketeatzea") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Zama konprimagarriek markoa gehitzen dute"),
}
```

Dei maizetan, bufer bera berrerabil daiteke:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Paketeatzea");
```

## Interfazea

- `Frame::pack_adaptive`: zama laburrak eta konprimaezinak jatorrizko moduan itzultzen ditu; marko-magiko batekin hasten den jatorrizko zama beti marko batean paketeatzen da, bi formatuak bereizgarriak izan daitezen.
- `Frame::pack_adaptive_into`: deitzailearen buferrean idazten du, eta `scratch` independente batekin konpresio-buferrak berrerabiltzen ditu; tamaina berekoa behin eta berriz konprimatzean, ez da berriro zeroztatzen.
- `Frame::unpack`: markorik gabeko sarrera zuzenean maileguan hartzen da; marko batekin bidalitako sarrera deskonprimatu ondoren, berezko byteak itzultzen dira.
