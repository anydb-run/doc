# nt_bench

Når man evaluerer parser- og serialiseringsbiblioteker, afspejler det ikke den hukommelsespres, som heap-allokeringer medfører, kun at måle tidsforbrug.

`nt_bench` fungerer som referencebenchmark for [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) og [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Med [`nested-text`](https://docs.rs/nested-text) som baseline måles både gennemsnitligt tidsforbrug og antallet af heap-allokeringer pr. operation.

Inden benchmarken afsluttes, krydsvalideres resultaterne af deserialisering og serialiseringsroundtrip for at sikre, at begge sammenlignede parter er semantisk konsistente.

## Brug

```bash
cargo run --profile bench -p nt_bench
```

Prøven genereres i hukommelsen: 200 indlejrede ordbøger, hvor hvert element indeholder to strenge, en liste med tre elementer og en underordbog med to nøgler (hvor `desc` er en flerlinjet værdi på tre linjer).

Hver operation varmer først op 10 gange og måles derefter i 200 runder, hvorefter gennemsnitligt tidsforbrug og antallet af allokeringer pr. operation udskrives.

## Ydeevnesammenligning

Målt på `aarch64` med `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Handling               | Denne implementering           | [`nested-text`](https://docs.rs/nested-text) | Antal allokeringer |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Syntaksvalidering      | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849        |
| Parsing til værditræ   | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849      |
| Deserialisering (ejet) | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682    |
| Deserialisering (lænt) | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682      |
| Serialisering          | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415        |

Den absolutte tidsforbrug varierer med hardware og kompileringsparametre; en tværgående sammenligning af faktorer er mere vejledende.

## Beskrivelse

- Baseline bruger `loads`, `from_str` og `to_string` fra `nested-text` og er i samme optimerede build-konfiguration som dette repository.
- Antallet af allokeringer tælles via en `GlobalAlloc`-wrapper; både `alloc` og `realloc` tælles som én.
- Prøven genereres i hukommelsen uden læsning eller skrivning til disk, hvilket udelukker forstyrrelser fra fil-I/O.
- Inden afslutningen valideres det, at de to implementeringers deserialiseringsresultater er identiske, at den lånte og den ejede version er identiske felt for felt, og at serialiseringsoutputtet kan parses i en roundtrip.
