# nt_bench

Kiam oni taksas analizilojn kaj serialigajn bibliotekojn, nur mezuri la plenumdaŭron ne povas reflekti la memorpremon kaŭzitan de amasalokado.

`nt_bench` provizas komparan etalon por [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) kaj [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Kun [`nested-text`](https://docs.rs/nested-text) kiel referenco, samtempe mezuri la averaĝan plenumdaŭron kaj la nombron de amasalokoj por ĉiu operacio.

Antaŭ la fino de la mezurbenko, kruce validigi la rezultojn de malserialigo kaj de serialiga ciklo, por certigi, ke ambaŭ flankoj de la komparo estas semantike konsistaj.

## Uzado

```bash
cargo run --profile bench -p nt_bench
```

La specimenoj estas generataj en memoro: 200 nestitaj vortaroj, ĉiu ero enhavas du ĉenojn, unu trielementan liston kaj unu duŝlosilan subvortaron (kie `desc` estas plurlinia valoro el tri linioj).

Por ĉiu operacio, unue antaŭvarmigu 10 fojojn, poste tempomezuru 200 raŭndojn, kaj presu la averaĝan plenumdaŭron kaj la nombron de alokoj por unu operacio.

## Rendimenta komparo

`aarch64` praktika mezurado, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operaco               | Ĉi-a realigo                   | [`nested-text`](https://docs.rs/nested-text) | Nombro da alokoj |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Sintaksa kontrolo     | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849      |
| Parsi al valora arbo  | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849    |
| Deserialigo（poseda） | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682  |
| Deserialigo（prunta） | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682    |
| Seriado               | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415      |

La absoluta plenumdaŭro varias laŭ aparataro kaj kompilaj parametroj; kompari la oblajn faktorojn havas pli da referenca valoro.

## Priskribo

- La referenco uzas `loads`, `from_str` kaj `to_string` de `nested-text`, en la sama optimumiga konstrua agordo kiel ĉi tiu deponejo.
- La nombro de alokoj estas kalkulita per la envolvilo `GlobalAlloc`, kaj `alloc` kaj `realloc` estas kalkulitaj po unu fojo.
- La specimenoj estas generataj en memoro, sen legado aŭ skribado al disko, por ekskludi interferon de dosierlegado kaj dosierskribado.
- Antaŭ la fino, oni validigas, ke la malserialigaj rezultoj de la du efektivigoj kongruas, ke la pruntita versio kaj la posedata versio identas kampo post kampo, kaj ke la serialiga eligo povas esti cikle analizita.
