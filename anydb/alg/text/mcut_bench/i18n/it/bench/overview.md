![Confronto tra mcut e le principali librerie di tokenizzazione Rust in termini di occupazione di memoria e throughput multilingue](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Pianettaforma di test effettivo: **Apple M2 Max** (`darwin · arm64 · test locale · bench profile (LTO=fat)`), ciascun motore viene misurato in un sottoprocesso isolato ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motore | Avvio a freddo (ms) | Heap Live residente (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Allocazioni in regime stazionario |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 volte / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 volte / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 volta / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 volte / 662424 B |

- **Zero heap residente e RSS estremamente basso**: `mcut-stream` / `mcut-sm` utilizzano solo un mapping read-only basato su page fault tramite `&'static [u8]`, con `Init Heap = 0.0 KB`, risparmiando circa un ordine di grandezza di memoria fisica rispetto a `jieba-rs` (heap da 32,5 MB) e `charabia` (heap da 44,7 MB).
- **Zero allocazioni in heap sul percorso caldo**: l'interfaccia streaming `cut_each` esegue `0` allocazioni in heap per ogni tokenizzazione del documento; `jieba-rs` e `charabia` generano rispettivamente `1` e oltre mille allocazioni in heap per operazione.
- **Copertura completa di cinese semplificato/tradizionale e multilingua**: `mcut-stream` e `mcut-sm` supportano nativamente il cinese semplificato, il cinese tradizionale, il giapponese, il tailandese e testi misti in sette lingue; `charabia`, con le funzionalità predefinite offline, non include il giapponese. Per i dettagli, consultare [il report completo della valutazione](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
