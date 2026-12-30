![Berawirdkirina mcut bi pirtûkxaneyên sereke yên Rust ên parçekirina peyvan re ji aliyê bikaranîna bîrê û berhemanîna pirzimanî ve](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Platforma pîvandina rastîn:**Apple M2 Max**（`darwin · arm64 · pîvandina li ser meymara xwe · bench profile (LTO=fat)`），her motor di sub-prosesekî veqetandî de bi awayekî veqetandî tê berhevkirin（[mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)）：

| Motor | Destpêkirina sar (ms) | Stûna Live ya mayînde (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Her destnûbar kirina di rewşa aram de |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 caran / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 caran / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 caran / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 caran / 662424 B |

- **Bê stûn a mayînde û RSS pir nizm**: `mcut-stream` / `mcut-sm` tenê bi rêya `&'static [u8]` ya xwendina-tenê ya nexşeya rûpelê (page fault), `Init Heap = 0.0 KB`, nêzîkî hejmarekê xweza-fizîkî kêmtir ji `jieba-rs` (32.5 MB stûn) û `charabia` (44.7 MB stûn).
- **Bê stûn a destnûbar kirinê di rêça germ de**: rêwî `cut_each` di her perçevandina belgeyê de `0` car destnûbar kirina stûnê dike; `jieba-rs` û `charabia` her carê bi rêzê `1` car û zêdetir ji hezar car destnûbar kirina stûnê çêdike.
- **Pêkanîna tevahî ya Çînî ya sade û kevneşopî û pirzimanî**：`mcut-stream` û `mcut-sm` bi xwezayî piştgirî didin nivîsên bi Çînî ya sade, Çînî ya kevneşopî, Japonî, Taylandî û tevliheviya heft zimanan；`charabia` di taybetmendiyên standard ên offline de Japonî nahewîne，ji bo hûrguliyan binêre [hûrguliyên pîvanên tevahî](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md)。
