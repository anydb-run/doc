![Coimeas eadar mcut agus prìomh leabharlannan earrannaidh Rust a thaobh cleachdadh cuimhne agus trìd-sgeul ioma-chànanach](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Àrd-ùrlar deuchainn fìor: **Apple M2 Max** (`darwin · arm64 · deuchainn ionadail · bench profile (LTO=fat)`), tha gach einnsean air a shgaradh ann am pròiseasan fo-sgriosail airson cruinneachadh sgarraichte ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Eanainn | Tòiseachadh fuar (ms) | Stac Live buan (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Gealltainn staid sheasmhaich gach uair |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 uair / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 uair / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 uair / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 uair / 662424 B |

- **Stac niallach buan is RSS gu math ìosal**: tro `&'static [u8]` mapadh leugh-a-mhàin le pàigeadh air iarratas a-mhàin, tha `Init Heap = 0.0 KB` aig `mcut-stream` / `mcut-sm`, a' sàbhaladh mu ord aon mheud de chùis fhisiceach dhaibh `jieba-rs`（stac 32.5 MB）is `charabia`（stac 44.7 MB）.
- **Slig theath gun ghealltainn staca**: a' dèanamh `0` ghealltainn staca gach roinn sgrìobhainn leis an eadar-aghaidh sruthach `cut_each`; a' gintinn `1` is nas mìlte ghealltainn staca fa leth le `jieba-rs` is `charabia`.
- **Còmhdach iomlan airson Shìmple, Thraidiseanta agus iomadh chànan**: tha `mcut-stream` agus `mcut-sm` a' toirt taic tùsail do Shìonais Shimplichte, Sìonais Thraidiseanta, Seapanais, Thai agus teacsa measgaichte ann an seachd chànan; chan eil Seapanais a-staigh aig `charabia` fo na feartan àbhaisteach far-loidhne, faic [mion-sgrùdadh iomlan a' mheasaidh](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
