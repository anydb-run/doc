# mcut_bench

Alat benchmark independen untuk membandingkan secara paralel throughput, memori heap saat cold start, dan penggunaan RSS proses dari [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) serta pustaka segmentasi kata Rust populer ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) di bawah korpus dan konfigurasi optimasi kompilasi yang sama.

Alat ini hanya digunakan untuk evaluasi dan pengumpulan data lokal, tidak diterbitkan secara eksternal.

## Cara Menjalankan

```bash
# Jalankan evaluasi memori dan throughput proses anak independen untuk semua mesin
cargo run --profile bench -p mcut_bench

# Keluarkan hasil pengumpulan JSON untuk dikonsumsi oleh generator grafik SVG dan dokumen
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Buat grafik SVG perbandingan dan tuliskan ke dokumen evaluasi berbahasa Inggris dan Tiongkok
./bench/bench.js --local

# Cetak hasil tokenisasi Precise / Search untuk kalimat uji umum berbahasa Tiongkok Sederhana, Tradisional, dan campuran
cargo run --profile bench -p mcut_bench -- --sample
```

## Desain Evaluasi

- Isolasi proses: Mode pengontrol utama default memunculkan proses anak `--worker <engine>` independen untuk setiap mesin, guna mencegah cache statis internal atau kosakata yang sudah dimuat dari pustaka lain saling mencemari memori heap dan `Max RSS`.
- Statistik memori: Melalui penghitung atomik `#[global_allocator]` kustom, pencatatan byte heap aktif, puncak heap, dan jumlah alokasi dilakukan secara real-time; high-water mark resident set (`Max RSS`) sistem dikumpulkan melalui `libc::getrusage`.
- Cakupan skenario: Membandingkan secara simultan `mcut-stream` (kosakata besar default), `mcut-sm` (kosakata kecil), `mcut-zh` dengan baseline arus utama, mencakup kalimat pendek Tiongkok Sederhana (`zh_short`), dokumen panjang Tiongkok Sederhana (`zh_doc`), dokumen panjang Tiongkok Tradisional (`zht_doc`), mode pencarian Tiongkok (`zh_search`), dokumen panjang Jepang (`ja_doc`), dokumen panjang Thailand (`th_doc`), dan dokumen panjang campuran tujuh bahasa (`mixed_doc`).
- Cakupan pembanding: `charabia` mengaktifkan fitur `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` dalam rentang yang tersedia secara offline (tidak mencakup fitur `japanese` dan `korean` yang memerlukan pengunduhan kosakata besar saat kompilasi).
