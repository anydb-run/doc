![mcut ve ana akım Rust sözcükleştirme kütüphanelerinin bellek kullanımı ve çok dilli throughput karşılaştırması](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Test platformu: **Apple M2 Max**（`darwin · arm64 · yerel ölçüm · bench profile (LTO=fat)`），her motorun bağımsız alt süreçlerde izole edilerek toplanır（[mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)）：

| Motor | Soğuk başlatma (ms) | Yerleşik Live Yığın (KB) | Maks. RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Kararlı durumda atama |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 kez / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 kez / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 kez / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 kez / 662424 B |

- **Sıfır yığın yerleşimi ve çok düşük RSS**: `mcut-stream` / `mcut-sm` yalnızca `&'static [u8]` salt okunur sayfa hatası haritalaması üzerinden çalışır, `Init Heap = 0.0 KB`; `jieba-rs` (32.5 MB yığın) ve `charabia` (44.7 MB yığın) ile karşılaştırıldığında yaklaşık bir büyüklük mertebesi fiziksel bellek tasarrufu sağlar.
- **Sıcak yolda sıfır yığın ataması**: `cut_each` akış arabirimi, her belge bölmesinde `0` kez yığın ataması gerçekleştirir; `jieba-rs` ve `charabia` sırasıyla `1` kez ve binlerce kez yığın ataması üretir.
- **Basitleştirilmiş ve geleneksel Çince ile çoklu dilde tam kapsam**: `mcut-stream` ve `mcut-sm`, basitleştirilmiş Çince, geleneksel Çince, Japonca, Tayca ve yedi dilli karışık metinleri yerel olarak destekler; `charabia`, çevrimdışı varsayılan özelliklerinde Japonca içermez, ayrıntılar için [tam değerlendirme detaylarına](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md) bakınız.
