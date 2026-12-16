# anydb_frame

Adaptívne kompresné rámce poskytujúce kódovanie LZ4 s kontrolami integrity CRC32 pre záznamy, stránky a súbory preteku.

Krátké náplne aj nekompresovateľné náplne sa ukladajú bez úprav; rámec sa pridá len vtedy, keď kompresia skutočne prináša výhodu. Hlavička rámca zaznamenáva pôvodnú dĺžku a IEEE CRC-32. Pri rozbaľovaní sa overia magické číslo, verzia, dĺžka aj kontrolný súčet, čím sa odhalí orezanie aj poškodenie. Predvolená maximálna hodnota dekomprimovaného výstupu je 64 MiB.

## Použitie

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

Pri vysokofrekvenčných volaniach opätovne používajte rovnaký buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Rozhranie

- `Frame::pack_adaptive`: Krátke náplne aj nekompresovateľné náplne sa vracajú bez úprav; surové náplne začínajúce magickým číslom rámca sa vždy zabalí do rámca, čím sa zabezpečí rozlíšenie oboch podôb.
- `Frame::pack_adaptive_into`: Zápisuje do buffera volajúceho a opätovne využíva kompresný buffer prostredníctvom samostatného `scratch`; pri opakovanom komprimovaní rovnakej veľkosti už buffer nevynulováva.
- `Frame::unpack`: Nerámcovaný vstup sa priamo požičiava; rámcovaný vstup sa dekomprimuje a vráti ako vlastnené bajty.
