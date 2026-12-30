![mcut eta Rusteko tokenizazio liburutegi nagusien memoria erabilera eta hizkuntza anitzeko igorpenaren konparaketa](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Proba-plataforma: **Apple M2 Max**（`darwin · arm64 · tokiko proba · bench profile (LTO=fat)`），motor bakoitzaren emaitzak prozesu azpi independenteetan isolatuta bildu dira（[mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)）：

| Motorra | Hasiera hotza (ms) | Live hirpil iraganeko (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Egoera egonkorreko banaketa bakoitza |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 aldiz / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 aldiz / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 aldiz / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 aldiz / 662424 B |

- **Hirpil zeroko iraganeko eta oso baxu RSS**:`mcut-stream` / `mcut-sm` soilik `&'static [u8]` irakurketarako orri-ehundu irakurgaizkoaren bidez lan egiten du, `Init Heap = 0.0 KB`, `jieba-rs`（32.5 MB hirpila）eta `charabia`（44.7 MB hirpila）baino ingurumena orden magnitude bat memoria fisikoa aurrezten du.
- **Bide beroan zer hirpil-banaketa**:`cut_each` interfaze itsasokorrak dokumentu-ebaketa bakoitzean `0` hirpil-banaketa egiten ditu; `jieba-rs` eta `charabia` bakoitzak `1` banaketa eta milaka banaketa eragiten ditu.
- **Sinplifikatutako eta tradizionaloko txinera, baita hizkuntza anitzak ere, guztiz estaltzen dira**：`mcut-stream` eta `mcut-sm` jatorriz onartzen dituzte txineraren bertsio sinplifikatua, tradizionala, japoniera, tailandiera eta zazpi hizkuntzaren nahasketa duten testuak；`charabia`-k deskonektatutako moduko berezko ezaugarrietan japoniera ez du barne; xehetasunak [balorazio osoaren xehetasunak](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md)-n ikus daitezke.
