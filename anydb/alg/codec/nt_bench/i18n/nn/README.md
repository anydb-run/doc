# nt_bench

Når ein vurderer parser- og serialiseringsbibliotek, kan berre tidsmåling ikkje spegle minnepresset som heap-allokeringar fører med seg.

`nt_bench` er eit referansegrunnlag for [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) og [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Med [`nested-text`](https://docs.rs/nested-text) som basis måler benchmarken både gjennomsnittleg tidsbruk og talet på heap-allokeringar per operasjon.

Før benchmarken sluttar, vert resultata frå deserialisering og serialiseringsrundtur krysskontrollerte for å sikre at dei to samanlikna partane har same semantikk.

## Bruk

```bash
cargo run --profile bench -p nt_bench
```

Prøvene vert genererte i minnet: 200 nestla ordbøker, der kvar post inneheld to strengar, ei liste med tre element og ei delordbok med to nøklar (der `desc` er ein fleirlinja verdi over tre linjer).

Kvar operasjon vert først varma opp 10 gonger, deretter tidsmålt over 200 rundar, og gjennomsnittleg tidsbruk og talet på allokeringar per operasjon vert skrive ut.

## Ytelsesammenlikning

Målt på `aarch64` med `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operasjon              | Denne implementasjonen         | [`nested-text`](https://docs.rs/nested-text) | Antall allokeringar |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Syntakssjekk           | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849         |
| Parsing til verditre   | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849       |
| Deserialisering (eigd) | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682     |
| Deserialisering (lånt) | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682       |
| Serialisering          | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415         |

Absolutt tidsbruk varierer med maskinvare og kompileringsparametrar; innbyrdes samanlikning av faktorar er meir rettleiande.

## Forklaring

- Basen nyttar `loads`, `from_str` og `to_string` frå `nested-text`, og er bygd med same optimerte byggjekonfigurasjon som dette repositoriet.
- Talet på allokeringar vert talt med ein `GlobalAlloc`-wrapper, der både `alloc` og `realloc` tel éin gong kvar.
- Prøvene vert genererte i minnet, utan lesing eller skriving til disk, slik at forstyrring frå fil-I/O er utelukka.
- Før avslutning vert det kontrollert at dei to implementasjonane gir same deserialiseringsresultat, at den lånte og den eigde varianten er like felt for felt, og at serialiseringsutdata kan parsast i ein rundtur.
