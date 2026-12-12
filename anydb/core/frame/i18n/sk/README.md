# anydb_frame

Adaptívne kompresné rámce poskytujú pre záznamy, stránky a súbory na presýpanie kódovanie LZ4 s kontrolou integrity CRC32.

Krátké a nekompresovateľné záťaže sa ukladajú bez úprav; rámec sa pridá iba vtedy, keď kompresia skutočne prináša úžitok. Hlavička rámca zaznamenáva pôvodnú dĺžku a IEEE CRC-32; pri rozbaľovaní sa jednotne overuje magické číslo, verzia, dĺžka a kontrolný súčet, čím sa odhalí orezanie aj poškodenie. Výsledok dekompresie má predvolený horný limit 64 MiB.

## Použitie

```rust
use anydb_frame::{Frame, FrameBody};

let raw = vec![7u8; 256 * 1024];
let packed = Frame::pack_adaptive(&raw).expect("Balenie");
assert!(packed.len() < raw.len());

match Frame::unpack(&packed).expect("Rozbaľovanie") {
  FrameBody::Owned(decoded) => assert_eq!(decoded, raw),
  FrameBody::Borrowed(_) => unreachable!("Kompresovateľná záťaž sa obalí do rámca"),
}
```

Pri častých volaniach možno opätovne použiť tú istú vyrovnávaciu pamäť:

```rust
use anydb_frame::Frame;

let mut out = Vec::new();
let mut scratch = Vec::new();
Frame::pack_adaptive_into(b"payload", &mut out, &mut scratch).expect("Balenie");
```

## Rozhrania

- `Frame::pack_adaptive`: Krátke a nekompresovateľné záťaže sa vrátia bez úprav; pôvodná záťaž začínajúca magickým číslom rámca sa vždy obalí do rámca, aby boli oba formáty rozlišiteľné.
- `Frame::pack_adaptive_into`: Zapíše do vyrovnávacej pamäte volajúceho a na opätovné použitie kompresnej vyrovnávacej pamäte slúži samostatná oblasť `scratch`; pri opakovanom komprimovaní rovnakej veľkosti sa už nepreverne na nuly.
- `Frame::unpack`: Vstup bez rámca sa priamo požičia; vstup s rámcom sa po dekompresii vráti ako vlastné bajty.
