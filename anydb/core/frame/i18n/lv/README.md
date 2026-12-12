# anydb_frame

Adaptīvi kompresijas kadri, kas ierakstiem, lapām un pārpildes failiem nodrošina LZ4 kodējumu ar CRC32 integritātes pārbaudi.

Īsās un nekompresējamas slodzes tiek saglabātas nemainītas, un kadri tiek pievienoti tikai tad, ja kompresija patiešām dod labumu. Kadra galvenē tiek reģistrēts sākotnējais garums un IEEE CRC-32; izpakojot, vienoti tiek pārbaudīta zīmogzīme, versija, garums un kontrolsumma, tādējādi atklājot apgrieztus vai bojātus datus. Izpakoto datu noklusējuma augšējā robeža ir 64 MiB.

## Lietošana

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Iepakot");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Izpakot") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Kompresējamai slodzei tiks pievienots kadrs"),
}
```

Biežiem izsaukumiem var atkārtoti izmantot vienu un to pašu buferi:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Iepakot");
```

## Saskarne

- `Frame::pack_adaptive`：īsās un nekompresējamas slodzes tiek atgrieztas nemainītas; sākotnējai slodzei, kas sākas ar kadra zīmogzīmi, vienmēr tiek pievienots kadrs, lai abas formas būtu atšķiramas.
- `Frame::pack_adaptive_into`：raksta izsaukēja buferī un ar atsevišķu `scratch` atkārtoti izmanto kompresijas buferi; atkārtoti kompresējot viena un tā paša izmēra datus, buferis vairs netiek atiestatīts.
- `Frame::unpack`：neiekadrotu ievadi atgriež kā aizdevumu, savukārt iekadrotu ievadi pēc izpakojšanas atgriež kā pašpietiekamus baitus.
