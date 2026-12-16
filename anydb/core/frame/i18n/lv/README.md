# anydb_frame

Adaptīvās kompresijas kadri, kas nodrošina LZ4 kodēšanu ar CRC32 integritātes pārbaudēm ierakstiem, lapām un izplūdes failiem.

Īsi un nekompresējami dati tiek glabāti nemainīti; kadrs tiek pievienots tikai tad, ja kompresija patiešām sniedz ieguvumu. Kadra virsrakstā tiek reģistrēts sākotnējais garums un IEEE CRC-32. Izpakojot tiek pārbaudīti burvestības skaitlis, versija, garums un kontrolsumma, tādējādi atklājot apgriešanu un bojājumus. Noklusējuma maksimālais atspiestā izvades apjoms ir 64 MiB.

## Lietošana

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

Augstas frekvences izsaukumiem atkārtoti izmantojiet vienu un to pašu buferi:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Saskarne

- `Frame::pack_adaptive`: Īsi un nekompresējami dati tiek atgriezti nemainīti; nemainīti dati, kas sākas ar kadra burvestības skaitli, vienmēr tiek ietverti kadra formātā, nodrošinot abu formu atšķiršanu.
- `Frame::pack_adaptive_into`: Raksta izsaukēja buferī un atkārtoti izmanto kompresijas buferi, izmantojot atsevišķu `scratch`; atkārtoti kompresējot tāda paša izmēra datus, buferis vairs netiek aizpildīts ar nullēm.
- `Frame::unpack`: Kadra formātā neiekļauti dati tiek atgriezti tieši kā aizņemti; kadra formātā ietverti dati tiek atspiesti un atgriezti kā pašu īpašumā esoši baiti.
