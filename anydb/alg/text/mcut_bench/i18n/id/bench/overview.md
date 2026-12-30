![Perbandingan mcut dengan pustaka tokenisasi Rust utama dalam hal penggunaan memori dan throughput multibahasa](https://x-0.kdns.fr/cUu4kQ2cjTJAuT9r5OfB2h68jS6In2aFvkVw6sAVyUs)

Platform pengujian aktual: **Apple M2 Max** (`darwin · arm64 · pengujian lokal · profil bench (LTO=fat)`), setiap mesin diisolasi dan datanya dikumpulkan dalam sub-proses terpisah ([mcut_bench](https://atomgit.com/anydb/alg-text/tree/main/mcut_bench)):

| Mesin | Waktu cold start (ms) | Heap Live residen (KB) | Max RSS (KB) | zh_doc (MB/s) | zht_doc (MB/s) | mixed_doc (MB/s) | Alokasi per operasi pada kondisi stabil |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `mcut-stream` | 15.22 | 0.0 | 10560 | 234.20 | 245.84 | 84.16 | 0 kali / 0 B |
| `mcut-sm` | 6.77 | 0.0 | 5760 | 255.18 | 265.73 | 82.80 | 0 kali / 0 B |
| `jieba-rs` | 52.59 | 33273.4 | 39376 | 206.29 | 171.57 | - | 1 kali / 142416 B |
| `charabia` | 106.58 | 45791.6 | 50704 | 24.75 | 26.87 | 33.12 | 2525 kali / 662424 B |

- **Heap residen nol dan RSS sangat rendah**: `mcut-stream` / `mcut-sm` hanya menggunakan pemetaan halaman read-only sesuai permintaan melalui `&'static [u8]`, dengan `Init Heap = 0.0 KB`, sehingga menghemat memori fisik sekitar satu orde besaran dibandingkan `jieba-rs` (heap 32.5 MB) dan `charabia` (heap 44.7 MB).
- **Nol alokasi heap pada hot path**: antarmuka streaming `cut_each` melakukan `0` alokasi heap pada setiap pemotongan dokumen; `jieba-rs` dan `charabia` masing-masing menghasilkan `1` dan ribuan alokasi heap setiap kali.
- **Cakupan penuh Tionghoa Sederhana, Tradisional, dan multibahasa**: `mcut-stream` dan `mcut-sm` secara native mendukung teks Tionghoa Sederhana, Tionghoa Tradisional, Jepang, Thai, dan campuran tujuh bahasa; `charabia` tidak menyertakan bahasa Jepang dalam fitur default luring, lihat [detail evaluasi lengkap](https://atomgit.com/anydb/alg-text/blob/main/mcut/i18n/zh/bench/detail.md).
