![Confronto tra mcut e le principali librerie di tokenizzazione Rust per occupazione di memoria e throughput multilingua](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Piattaforma di test reale: **Apple M2 Max** (`darwin · arm64 · test locale · bench profile (LTO=fat)`), ogni motore viene isolato e misurato in un sottoprocesso separato ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motore | Avvio a freddo (ms) | Heap live residente (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Allocazioni in regime stazionario |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 volte / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 volte / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 volta / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 volte / 662424 B |

- **Heap residente zero e RSS minimo**: `mcut-stream` / `mcut-sm` operano esclusivamente tramite mappature read-only di pagine di tipo `&'static [u8]`, con `Init Heap = 0.0 KB`, riducendo la memoria fisica di circa un ordine di grandezza rispetto a `jieba-rs` (heap di 32,5 MB) e `charabia` (heap di 44,7 MB).
- **Zero allocazioni in heap sul percorso critico**: l'interfaccia stream `cut_each` esegue `0` allocazioni in heap per ogni tokenizzazione di un documento; `jieba-rs` e `charabia` producono rispettivamente `1` e oltre mille allocazioni in heap a ogni passaggio.
- **Copertura completa di cinese semplificato/tradizionale e multilingua**: `mcut-stream` e `mcut-sm` supportano nativamente il cinese semplificato, il cinese tradizionale, il giapponese, il thailandese e testi misti in sette lingue; `charabia`, con le impostazioni predefinite offline, non include il giapponese. Per i dettagli, consultare [il report completo della valutazione](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
