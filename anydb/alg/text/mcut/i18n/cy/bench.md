![Cymhariaeth mcut gyda lefarfeydd tokenization Rust prifnodedig o ran defnydd atgof a thrwyth aml-ieithol](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Platfform prawf gwirioneddol:**Apple M2 Max**（`darwin · arm64 · prawf gwirioneddol ar y peiriant · proffil bench (LTO=fat)`），cafodd pob injan ei chasglu ar wahân mewn prosesau is-anedig（[mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)）：

| Egin | Cychwyn oer (ms) | Stac Live cyson (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Dosbarthiadau fesul cyrch mewn cyflwr gyson |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 gwaith / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 gwaith / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 gwaith / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 gwaith / 662424 B |

- **Dim stac cyson a RSS isel iawn**: dim ond trwy fapio darllen yn unig o dudalennau ar ddefnydd `&'static [u8]` mae `mcut-stream` / `mcut-sm`, `Init Heap = 0.0 KB`, sy'n arbed tua digradd o gof ffisegol o gymharu â `jieba-rs` (stac 32.5 MB) a `charabia` (stac 44.7 MB).
- **Dim dosbarthiad stac ar y llwybr poeth**: mae'r rhyngwyneb llifo `cut_each` yn gwneud `0` dosbarthiad stac wrth segmentio pob dogfen; mae `jieba-rs` a `charabia` yn cynhyrchu `1` a deg miloedd o ddatganiadau stac yn wahanol.
- **Cywmpas llawn Tsieineaidd syml a threiddiol a lluosog iaith**：Mae `mcut-stream` a `mcut-sm` yn cefnogi'n brodorol Tsieineaidd syml, Tsieineaidd treiddiol, Japaneg, Thai a thestun cymysg saith iaith；heb Japaneg yn `charabia` o dan nodweddion rhagosgl all-lein, gweler[manylion cyflawn yr adolygiad](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
