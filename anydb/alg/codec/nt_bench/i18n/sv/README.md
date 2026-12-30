# nt_bench

Vid utvärdering av parser- och serialiseringsbibliotek speglar enbart mätning av körtid inte det minnestryck som heap-allokeringar orsakar.

`nt_bench` tillhandahåller en referensbas för [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) och [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Med [`nested-text`](https://docs.rs/nested-text) som baslinje mäts både genomsnittlig körtid och antalet heap-allokeringar per operation.

Före benchmarkens slut korskontrolleras resultaten från deserialisering och serialiseringens round trip för att säkerställa att båda sidorna i jämförelsen har samma semantik.

## Användning

```bash
cargo run --profile bench -p nt_bench
```

Proverna genereras i minnet: 200 kapslade ordböcker, där varje post innehåller två strängar, en lista med tre element och en underordbok med två nycklar (där `desc` är ett flerradigt värde på tre rader).

För varje operation görs först 10 uppvärmningskörningar, sedan mäts 200 iterationer, och genomsnittlig körtid samt antal allokeringar per operation skrivs ut.

## Prestandajämförelse

Uppmätt på `aarch64`, med `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Åtgärd                  | Denna implementering          | [`nested-text`](https://docs.rs/nested-text) | Antal allokeringar |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Syntaxvalidering        | 78 µs (`nt_syntax::validate`) | 317 µs (`loads`)                             | 5 vs 13,849        |
| Parsning till värdeträd | 92 µs (`nt_syntax::parse`)    | 317 µs (`loads`)                             | 812 vs 13,849      |
| Deserialisering (ägd)   | 130 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 2,438 vs 17,682    |
| Deserialisering (lånad) | 101 µs (`serde_nt::from_str`) | 379 µs (`from_str`)                          | 638 vs 17,682      |
| Serialisering           | 40 µs (`serde_nt::to_string`) | 289 µs (`to_string`)                         | 2 vs 10,415        |

Absolut körtid varierar med hårdvara och kompileringsparametrar; relativa multiplar är mer vägledande.

## Beskrivning

- Baslinjen använder `loads`, `from_str` och `to_string` från `nested-text`, med samma optimerade byggkonfiguration som detta repo.
- Antalet allokeringar mäts via en `GlobalAlloc`-wrapper; både `alloc` och `realloc` räknas en gång.
- Proverna genereras i minnet, utan disk-I/O, för att utesluta störningar från fil-I/O.
- Före avslut verifieras att de två implementationernas deserialiseringsresultat är identiska, att den lånade och den ägda versionen är fältvis identiska, och att serialiseringsutdata kan parsas i en round trip.
