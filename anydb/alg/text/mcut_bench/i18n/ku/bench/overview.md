![Berawirdkirina bikaranîna bîrînkariyê û herikîna pirzimanî ya mcut li hember bernameyên parçekirina peyvê yên Rust ên sereke](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Platforma ceribandina rastîn: **Apple M2 Max**（`darwin · arm64 · ceribandina li ser makîneya bixwe · profîla benchmarkê (LTO=fat)`），her motor di prosesa xweya veqetandî de bi awayekî veqetandî tê berhevkirin（[mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)）:

| Motor | Destpêkê sar (ms) | Pileya Live ya mayîndar (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Veqetandina pileyê ya her car di rewşa aram de |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 car / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 car / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 car / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 car / 662424 B |

- **Pileya mayîndarê sifir û RSS a pir kêm**: `mcut-stream` / `mcut-sm` tenê bi rêya wênekirina xwendbar a serlêdana pelê bi `&'static [u8]`, `Init Heap = 0.0 KB`, ji `jieba-rs` (pileya 32.5 MB) û `charabia` (pileya 44.7 MB) nêzîkî yek pileyê bîrama fîzîkî kêm dike.
- **Veqetandina pileya sifir di rêya germ de**: Rûpêşa herikî ya `cut_each` di her veqetandina belavokê de `0` car veqetandina pileyê dixe kar; `jieba-rs` û `charabia` her car bi giştî `1` car û zêdetirî hezar car veqetandina pileyê çêdikin.
- **Pêkanîna tevahî ya Çînîya sade û kevneşopî û zimanên pirjimar**: `mcut-stream` û `mcut-sm` bi xwezayî piştgirî didin nivîsên bi Çînîya sade, Çînîya kevneşopî, Japonî, Taylandî û tevliheviya heft zimanî; `charabia` di taybetmendiyên standard ên offline de Japonî tê de nayê, ji bo hûrguliyan li [hûrguliyên nirxandina tevahî](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md) binêre.
