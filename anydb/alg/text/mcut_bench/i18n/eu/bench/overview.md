![mcut eta Rust-eko tokenizazio-liburutegi nagusien memoria-erabileraren eta hizkuntza anitzeko prozesatze-tasaren konparazioa](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Proba-plataforma: **Apple M2 Max** (`darwin · arm64 · proba lokal · bench profile (LTO=fat)`), motor bakoitza prozesu azpi independenteetan bereizita biltzen da ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motorra | Hot-hasiera (ms) | Live heap iraunkorra (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Egoera egonkorreko banaketa |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 aldiz / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 aldiz / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 aldiz / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 aldiz / 662424 B |

- **Heap iraunkorra zerua eta RSS oso baxua**: `mcut-stream` / `mcut-sm` soilik `&'static [u8]` irakurketa-soiliko orri-mapaketa bidez, `Init Heap = 0.0 KB`; `jieba-rs`（32.5 MB heap）eta `charabia`（44.7 MB heap） baino memoria fisiko ordena batzera gutxienez aurrezten dute.
- **Bide beroan heap banaketa zerua**: `cut_each` fluxu-interfazeak dokumentu bakoitzaren segmentazioan `0` heap-banaketa egiten du; `jieba-rs` eta `charabia` aldi bakoitzean bereizki `1` eta milaka heap-banaketa sortzen dituzte.
- **Txinerar sinplifikatua, tradizionala eta hizkuntza anitzen estaldura osoa**: `mcut-stream` eta `mcut-sm` motorrek txinerar sinplifikatua, txinerar tradizionala, japoniera, tailandera eta zazpi hizkuntzako testu nahasiak onartzen dituzte modu natiboan; `charabia`-k, berriz, deskonektatutako moduko ezaugarri lehenetsietan ez du japoniera barne. Ikusi [balorazio osoaren xehetasunak](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
