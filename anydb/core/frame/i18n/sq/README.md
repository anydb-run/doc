# anydb_frame

Korniza të kompresimit adaptiv, që ofrojnë kodim LZ4 me kontrolle integriteti CRC32 për rekordet, faqet dhe skedarët e derdhjes.

Ngarkesat e shkurtra dhe ato të pakompresueshme ruhen siç janë; një kornizë shtohet vetëm kur kompresimi sjell vërtet një përfitim. Kryefjala e kornizës regjistron gjatësinë origjinale dhe CRC-32-në e IEEE-së. Gjatë çpaketimit, verifikohen numri magjik, versioni, gjatësia dhe kontrolli i shumës, duke zbuluar shkurtimin dhe dëmtimin. Vlera maksimale parazgjedhëse për daljen e çpaketuar është 64 MiB.

## Përdorimi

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

Për thirrje me frekuencë të lartë, ripërdorni të njëjtin tamis:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Ndërfaqja

- `Frame::pack_adaptive`: Ngarkesat e shkurtra dhe ato të pakompresueshme kthehen siç janë; ngarkesat e papërpunuara që fillojnë me numrin magjik të kornizës kornizohen gjithmonë, duke siguruar që dy format të dallohen.
- `Frame::pack_adaptive_into`: Shkruan në tamisin e thirrësit dhe ripërdor tamisin e kompresimit përmes një `scratch`-i të veçantë; kur kompresohet përsëri e njëjta madhësi, ai nuk e rzero më tamisin.
- `Frame::unpack`: Hyrja e pakornizuar huazohet drejtpërdrejt; hyrja e kornizuar çpaketohet dhe kthehet si bajte të zotëruara.
