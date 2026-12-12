# anydb_frame

Adaptivní kompresní rám, poskytující pro záznamy, stránky a soubory přetečení kódování LZ4 s kontrolou integrity CRC32.

Krátká a nekomprimovatelná zátěž se ukládá beze změny; rám se přidá pouze tehdy, když komprese skutečně přinese úsporu. Hlavička rámu zaznamenává původní délku a IEEE CRC-32; při rozbalování se jednotně ověřuje magické číslo, verze, délka i kontrolní součet, takže lze odhalit oříznutí i poškození. Výchozí horní mez výstupu dekomprese činí 64 MiB.

## Použití

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("zabalení");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("rozbalení") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("komprimovatelná zátěž se vždy zarámuje"),
}
```

Při častém volání lze znovu použít stejný buffer:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("zabalení");
```

## Rozhraní

- `Frame::pack_adaptive`: krátká a nekomprimovatelná zátěž se vrací beze změny; původní data začínající magickým číslem rámu se vždy zarámují, aby bylo možné obě formy spolehlivě rozlišit.
- `Frame::pack_adaptive_into`: zapisuje do bufferu volajícího a pomocí samostatného `scratch` znovu využívá kompresní buffer; při opakované kompresi dat stejné velikosti buffer již nenulí.
- `Frame::unpack`: nezarámovaný vstup se přímo předá jako reference; u zarámovaného vstupu po dekomprimování se vrátí vlastní bajty.
