![Comparación del uso de memoria y el rendimiento multilingüe de mcut frente a las principales bibliotecas de tokenización de Rust](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Plataforma de pruebas: **Apple M2 Max** (`darwin · arm64 · pruebas locales · perfil de rendimiento (LTO=fat)`), cada motor se aísla y se mide en un subproceso independiente ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motor | Arranque en frío (ms) | Live Heap residente (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Asignaciones por iteración en estado estacionario |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 veces / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 veces / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 vez / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 veces / 662424 B |

- **Cero heap residente y RSS muy bajo**: `mcut-stream` / `mcut-sm` solo a través de un mapeo de solo lectura con faltas de página sobre `&'static [u8]`, `Init Heap = 0.0 KB`, lo que ahorra aproximadamente un orden de magnitud de memoria física frente a `jieba-rs` (32,5 MB de heap) y `charabia` (44,7 MB de heap).
- **Cero asignaciones al heap en la ruta crítica**: `cut_each`, la interfaz de flujo, realiza `0` asignaciones al heap por documento segmentado; `jieba-rs` y `charabia` generan `1` y más de mil asignaciones al heap respectivamente por iteración.
- **Cobertura completa de chino simplificado, tradicional y multilingüe**: `mcut-stream` y `mcut-sm` admiten de forma nativa texto en chino simplificado, chino tradicional, japonés, tailandés y combinaciones de hasta siete idiomas; `charabia` no incluye japonés en su configuración predeterminada sin conexión. Consulte los [detalles completos de las pruebas](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
