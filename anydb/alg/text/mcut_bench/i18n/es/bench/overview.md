![Comparación de ocupación de memoria y rendimiento multilingüe de mcut frente a las principales bibliotecas de segmentación de Rust](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Plataforma de pruebas reales: **Apple M2 Max** (`darwin · arm64 · medición local · bench profile (LTO=fat)`), cada motor se mide de forma aislada en un subproceso independiente ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Motor | Arranque en frío (ms) | Heap Live residente (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Asignaciones/operación en estado estacionario |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 veces / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 veces / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 vez / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 veces / 662424 B |

- **Cero heap residente y RSS extremadamente bajo**: `mcut-stream` / `mcut-sm` solo mediante mapeo de solo lectura con paginación bajo demanda de `&'static [u8]`, `Init Heap = 0.0 KB`; ahorra aproximadamente un orden de magnitud de memoria física frente a `jieba-rs` (32.5 MB de heap) y `charabia` (44.7 MB de heap).
- **Cero asignaciones de heap en la ruta caliente**: la interfaz de flujo `cut_each` realiza `0` asignaciones de heap en cada segmentación de documento; `jieba-rs` y `charabia` generan respectivamente `1` y miles de asignaciones de heap por operación.
- **Cobertura completa de simplificado, tradicional y multilingüe**: `mcut-stream` y `mcut-sm` admiten de forma nativa chino simplificado, chino tradicional, japonés, tailandés y texto mezclado en siete idiomas; `charabia` no incluye japonés en sus características por defecto sin conexión, véase [detalles completos de la evaluación](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
