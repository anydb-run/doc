# nt_bench

Ved vurdering av parser og serialiseringsbiblioteker reflekterer kun målt kjøretid ikke minnetrykket som skyldes heap-allokeringer.

`nt_bench` er en referansebenchmark for [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) og [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Med [`nested-text`](https://docs.rs/nested-text) som referanseverdi, måles gjennomsnittlig kjøretid og antall heap-allokeringer per operasjon samtidig.

Før benchmarken avsluttes kryssvalideres round-trip-resultatene for deserialisering og serialisering for å sikre semantisk konsistens mellom begge deler.

## Bruk

```bash
cargo run --profile bench -p nt_bench
```

Prøvene genereres i minnet: 200 nestede dictionaryer, hver med to strenger, en liste med tre elementer og en underdictionary med to nøkler (der `desc` er en flerlinjeverdi på tre linjer).

Hver operasjon varmes opp 10 ganger først, deretter måles 200 runder, og gjennomsnittlig kjøretid samt antall allokeringer per enkeltoperasjon skrives ut.

## Ytelsessammenligning

Målt på `aarch64` med `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operasjon              | Denne implementasjonen        | [`nested-text`](https://docs.rs/nested-text) | Antall allokeringer |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Syntaksvalidering      | 78 µs (`nt_syntax::validate`) | 317 µs (`loads`)                             | 5 vs 13,849         |
| Parsing til verditre   | 92 µs (`nt_syntax::parse`)    | 317 µs (`loads`)                             | 812 vs 13,849       |
| Deserialisering (eiet) | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 2,438 vs 17,682     |
| Deserialisering (lånt) | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 638 vs 17,682       |
| Serialisering          | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                         | 2 vs 10,415         |

Absolutte kjøretider varierer med maskinvare og kompileringsparametrer; å sammenligne relative faktorer er mer hensiktsmessig.

## Beskrivelse

- Referanseverdien bruker `nested-text`-s `loads`, `from_str` og `to_string`, i samme optiserte bygningskonfigurasjon som repoet.
- Antall allokeringer telles via en `GlobalAlloc`-wrapper; både `alloc` og `realloc` telles som én allokering.
- Prøvene genereres i minnet uten disk-I/O, noe som utelukker interferens fra fillesing og -skriving.
- Før avslutning bekreftes at deserialiseringsresultatene fra begge implementeringer stemmer, at lånt- og eideversjonen er felt for felt identiske, og at serialisert output kan round-trip-parses.
