![Coimeas eadar mcut agus prìomh leabharlannan earrannachaidh Rust a thaobh cleachdadh cuimhne agus troimhe-chèile ioma-chànanach](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

An t-àrd-ùrlar deuchainn fìor: **Apple M2 Max** (`darwin · arm64 · deuchainn ionadail · pròifil deuchainn (LTO=fat)`), agus tha gach einnsean air a sgaradh ann an fo-phròiseas fa leth airson cruinneachadh ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Einnisean | Tòimhseachadh fionnar (ms) | Live stac chunnraichte (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Gach sgaoileadh stàil seasmhach |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 tursan / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 tursan / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 tur / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 tursan / 662424 B |

- **Gun stac chunnraichte is RSS glè ìosal**: chan eil `mcut-stream` / `mcut-sm` a' cleachdadh ach mapadh duilleig-àicheadh leughaidh-a-mhàin tro `&'static [u8]`, `Init Heap = 0.0 KB`, a' sàbhaladh timpeall òrd meudachd de chumhachd fiosaigeach an coimeas ri `jieba-rs` (stac 32.5 MB) is `charabia` (stac 44.7 MB).
- **Slighe teth gun sgaoileadh stàca**: chan eil an eadar-aghaidh sruthach `cut_each` a' dèanamh `0` sgaoileadh stàca ann an gach roinneadh documaid; bidh `jieba-rs` is `charabia` a' gineadh `1` sgaoileadh is còrr na mìle sgaoileadh stàca gach turas.
- **Còmhdach iomlan airson Sìnonis shìmplichte, Sìnonis thraidiseanta agus iomadh cànan**: tha `mcut-stream` agus `mcut-sm` a’ toirt taic thùsail do Shìnonis shìmplichte, do Shìnonis thraidiseanta, do Sheapanais, do Thaidh agus do theacsa measgaichte ann an seachd cànanan; chan eil `charabia` a’ gabhail a-steach Seapanais fo na feartan far-loidhne mar as àbhaist, faic [mion-fhiosrachadh deuchainnean iomlan](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
