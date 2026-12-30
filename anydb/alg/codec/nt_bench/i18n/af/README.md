# nt_bench

Wanneer parsers en serialiseringsbiblioteke geëvalueer word, kan die meting van slegs tydsduur nie die geheuedruk weerspieël wat deur heap-toekennings veroorsaak word nie。

`nt_bench` verskaf ’n vergelykingsverwysing vir [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) en [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Met [`nested-text`](https://docs.rs/nested-text) as basis, word die gemiddelde tydsduur en die aantal heap-toekennings per bewerking gelyktydig gemeet。

Voordat die benchmark eindig, word die resultate van die deserialisering- en serialiseringsretourtoets kruisgekontroleer om te verseker dat die semantiek van beide kante ooreenstem。

## Gebruik

```bash
cargo run --profile bench -p nt_bench
```

Die monsters word in die geheue gegenereer: 200 geneste woordeboeke; elke item bevat twee stringe, 'n lys met drie elemente en 'n subwoordeboek met twee sleutels (waarvan `desc` 'n meerlynwaarde van drie reëls is)。

Elke bewerking word eers 10 keer opgewarm en daarna oor 200 rondtes getakseer; die gemiddelde tydsduur en die aantal toekennings per enkele bewerking word gedruk。

## Prestasievergelyking

Op `aarch64` gemeet, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`)：

| Bediening                      | Hierdie implementasie          | [`nested-text`](https://docs.rs/nested-text) | Aantal geheue-toewysings |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Sintaksisvalidasie             | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849              |
| Ontleed na waardetboom         | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849            |
| Ontserialisering (eienaarskap) | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682          |
| Ontserialisering (geleen)      | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682            |
| Serialisering                  | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415              |

Absolute tydsduur wissel volgens hardeware en kompilasieparameters; die vermenigvuldigingsfaktor van 'n horisontale vergelyking het meer verwysingswaarde。

## Verduideliking

- Die basislyn gebruik `nested-text` se `loads`, `from_str` en `to_string`, met dieselfde geoptimaliseerde boukonfigurasie as hierdie repository。
- Die aantal toekennings word deur 'n `GlobalAlloc`-omhulsel getel; beide `alloc` en `realloc` tel as een keer。
- Die monsters word in die geheue gegenereer en word nie na skyf gelees of geskryf nie, wat steuring deur lêer-I/O uitsluit。
- Voor die einde word nagegaan dat die deserialiseringsresultate van beide implementerings ooreenstem, dat die leenweergawe en die besitweergawe veld vir veld identies is, en dat die serialiseringsuitset in 'n retourlus ontleed kan word。
