# anydb_frame

Kuadrate kompresimi adaptiv, që ofrojnë kodim LZ4 me verifikim integriteti CRC32 për regjistrime, faqe dhe skedarë overflow.

Ngarkesat e shkurtra dhe të pakompresueshme ruhen siç janë; kuadratet shtohen vetëm kur kompresimi sjell përfitim të vërtetë. Kryet e kuadrave regjistrojnë gjatësinë origjinale dhe IEEE CRC-32; gjatë çpaketimit verifikohen në mënyrë të unifikuar magjiku, versioni, gjatësia dhe shuma kontrolluese, duke zbuluar kështu prerjet dhe dëmtimet. Kufiri i parazgjedhur për rezultatin e çkompresimit është 64 MiB.

## Përdorimi

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Paketimi");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Çpaketimi") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Ngarkesat e kompresueshme marrin kuadrat"),
}
```

Për thirrje me frekuencë të lartë, mund të ripërdoret e njëjta tamis:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Paketimi");
```

## Interfaqet

- `Frame::pack_adaptive`: ngarkesat e shkurtra dhe të pakompresueshme i kthen siç janë; ngarkesat origjinale që fillojnë me magjikun e kuadrit gjithmonë marrin kuadrat, duke garantuar se dy formatet janë të dallueshme.
- `Frame::pack_adaptive_into`: shkruan në tamisin e thirrësit dhe përdor një `scratch` të veçantë për ripërdorimin e tamisit të kompresimit; kur kompresohet përsëri e njëjta madhësi, tamisi nuk rimazet më në zero.
- `Frame::unpack`: hyrjet pa kuadrat i huazon drejtpërdrejt; hyrjet me kuadrat, pas çkompresimit, kthehen si bite të vetuara.
