# anydb_frame

Adaptivní kompresní rámce, které poskytují kódování LZ4 s kontrolami integrity CRC32 pro záznamy, stránky a soubory přetečení.

Krátká a nekomprimovatelná data se ukládají beze změny; rámec se přidá pouze tehdy, pokud komprese skutečně přinese výhodu. Záhlaví rámce zaznamenává původní délku a hodnotu IEEE CRC-32. Při rozbalení se ověřuje magické číslo, verze, délka i kontrolní součet, což umožňuje odhalit oříznutí i poškození. Výchozí maximální velikost rozbaleného výstupu je 64 MiB.

## Použití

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

Při častém volání znovu použijte stejný buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("pack");
```

## Rozhraní

- `Frame::pack_adaptive`: Krátká a nekomprimovatelná data se vracejí beze změny; surová data začínající magickým číslem rámce jsou vždy rámována, což zajišťuje rozlišitelnost obou podob.
- `Frame::pack_adaptive_into`: Zapisuje do bufferu volajícího a kompresní buffer znovu využívá prostřednictvím samostatného `scratch`; při opakované kompresi dat stejné velikosti buffer již nenuluje.
- `Frame::unpack`: Nerámcovaný vstup se přímo půjčuje; rámcovaný vstup se rozbalí a vrátí jako vlastněná data v bytech.
