![Cymhariaeth defnydd cof a thrwybyddiad amlieithog mcut â phrif lyfrgelloedd tocynnu Rust](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Platfform prawf gwirioneddol: **Apple M2 Max** (`darwin · arm64 · prawf gwirioneddol ar y peiriant lleol · bench profile (LTO=fat)`), casglwyd data pob injan mewn prosesau is-anedig ar wahân ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Injan | Cychwyn oer (ms) | Stwff Live parhaus (KB) | Uchafswm RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Daleu parhaus yr unwaith |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 gwaith / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 gwaith / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 gwaith / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 gwaith / 662424 B |

- **Dim stwff parhaus ac RSS isel iawn**: trwy `&'static [u8]` mapio difailo'n daclus-llinellol yn unig mae `mcut-stream` / `mcut-sm` yn gweithredu, `Init Heap = 0.0 KB`, gan arbed tua drefn maint o atgof ffisegol o gymharu â `jieba-rs` (stwff 32.5 MB) a `charabia` (stwff 44.7 MB).
- **Dim daleu stwff ar y llwybr poeth**: mae'r rhyngwyneb llwythol `cut_each` yn perfformio `0` daleu stwff yn ystod pob gwasganiad ddogfen; mae `jieba-rs` a `charabia` yn cynhyrchu `1` daleu a thrwselliad o ddaleu stwff yn ystod pob galw yn y tu.
- **Cydymffurfiaeth lawn â Tsieinëeg syml a dinesig ac iaithau lluosog**: mae `mcut-stream` a `mcut-sm` yn cefnogi'n brodorol Tsieinëeg Syml, Tsieinëeg Ddinesig, Japaneg, Thai a thestunau cymysg saith iaith; nid yw `charabia` yn cynnwys Japaneg o dan y nodweddion rhagosodedig all-lein, gweler [manylion llawn yr adolygiad](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
