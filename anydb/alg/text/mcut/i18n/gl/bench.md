![Comparación do uso de memoria e do rendemento multilingüe entre mcut e as principais bibliotecas de segmentación de palabras de Rust](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Plataforma de proba real: **Apple M2 Max** (`darwin · arm64 · proba real na máquina · perfil de probas (LTO=fat)`), cada motor recóllese de forma illada nun subproceso independente ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench))：

| Motor | Arranque en frío (ms) | Pila en vivo residente (KB) | RSS máx. (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Asignacións por chamada en réxime estable |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 veces / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 veces / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 vez / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 veces / 662424 B |

- **Cero pila residente e RSS moi baixo**: `mcut-stream` / `mcut-sm` só fan un mapeo de soamento con `&'static [u8]`, `Pila inicial = 0.0 KB`, o que aforra cerca dunha orde de magnitude en memoria física fronte a `jieba-rs` (32,5 MB de pila) e `charabia` (44,7 MB de pila).
- **Cero asignacións na pila no camiño quente**: a interface de fluxo `cut_each` executa `0` asignacións na pila en cada partición de documento; `jieba-rs` e `charabia` xeran `1` e máis dun mil asignacións na pila por chamada, respectivamente.
- **Cobertura completa do chinés simplificado, do chinés tradicional e dos textos multilingües**：`mcut-stream` e `mcut-sm` admiten de forma nativa textos en chinés simplificado, chinés tradicional, xaponés, tailandés e mesturas de sete idiomas; `charabia` non inclúe xaponés coas súas características predeterminadas sen conexión, consulta os [detalles completos da avaliación](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
