# nt_bench

Wrth werthuso parserydd a llyfrgell cyfresoli, nid yw mesur amser yn unig yn adlewyrchu'r pwysau cof a achosir gan ddyrannu ar y pentwr.

`nt_bench` yn darparu safon gymharu ar gyfer [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) a [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Gan ddefnyddio [`nested-text`](https://docs.rs/nested-text) fel llinell sylfaen, mesurir yr amser cyfartalog a nifer y dyraniadau pentwr fesul gweithrediad ar yr un pryd.

Cyn i'r meincnod ddod i ben, croeswirir canlyniadau dadgyfresoli a chylchdaith cyfresoli i sicrhau bod semanteg y ddwy ochr yn gyson.

## Defnydd

```bash
cargo run --profile bench -p nt_bench
```

Genir y sampl yn y cof: 200 o eiriaduron nythog, pob eitem yn cynnwys dau linyn, un rhestr tri elfen ac un is-eiriadur dau allwedd (lle mae `desc` yn werth aml-linell tair llinell).

Ar gyfer pob gweithrediad, cynheswir 10 gwaith yn gyntaf, yna amserir 200 o rowndiau, gan argraffu'r amser cyfartalog a nifer y dyraniadau fesul gweithrediad.

## Cymhariaeth perfformiad

Wedi'i fesur ar `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Gweithred               | Yr arweiniad hwn               | [`nested-text`](https://docs.rs/nested-text) | Nifer yr alloeadau |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Dilysu cystrawen        | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849        |
| Datryngu i goeden werth | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849      |
| Datgyrraddio (pwer)     | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682    |
| Datgyrraddio (olofn)    | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682      |
| Cyrraddio               | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415        |

Mae'r amser absoliwt yn amrywio gyda chaledwedd a pharamedrau crynhoi; mae cymharu lluosrifau yn fwy gwerthfawr fel cyfeiriad.

## Disgrifiad

- Mae'r llinell sylfaen yn defnyddio `loads`, `from_str` a `to_string` o `nested-text`, o dan yr un ffurfweddiad adeiladu optimeiddiedig â'r storfa hon.
- Cyfrifir nifer y dyraniadau trwy lapwyr `GlobalAlloc`, gyda `alloc` a `realloc` ill dau yn cyfrif unwaith.
- Genir y sampl yn y cof, heb ddarllen na ysgrifennu i'r disg, gan ddileu ymyrraeth darllen ac ysgrifennu ffeiliau.
- Cyn dod i ben, gwirir bod canlyniadau dadgyfresoli'r ddau weithrediad yn gyson, bod y fersiwn benthyciol a'r fersiwn perchnogol yn unfath fesul maes, a bod modd dosrannu allbwn cyfresoli'n gylch.
