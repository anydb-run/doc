# mcut_bench

Alat penilaian penanda aras bebas, membandingkan secara mendatar [mcut](https://atomgit.com/anydb/alg-text/tree/main/mcut) dengan pustaka pemecahan perkataan Rust arus perdana ([jieba-rs](https://docs.rs/jieba-rs), [charabia](https://docs.rs/charabia), [unicode-segmentation](https://docs.rs/unicode-segmentation)) dari segi daya pemprosesan, penggunaan memori timbunan semasa permulaan sejuk, dan penggunaan RSS proses di bawah korpus dan tetapan pengoptimuman kompilasi yang sama.

Alat ini hanya digunakan untuk pengujian dan pengumpulan data secara tempatan, tidak diterbitkan secara umum.

## Cara Menjalankan

```bash
# Jalankan penilaian memori dan throughput anak proses berasingan bagi semua enjin
cargo run --profile bench -p mcut_bench

# Keluarkan hasil pengumpulan JSON untuk graf SVG dan penjana dokumen
cargo run --profile bench -p mcut_bench -- --json data/local.json

# Jana graf SVG perbandingan dan tulis ke dokumen penilaian dwibahasa (Cina-Inggeris)
./bench/bench.js --local

# Cetak hasil segmentasi Precise / Search bagi ayat pengujian bahasa Cina ringkas/tradisional dan campuran yang biasa
cargo run --profile bench -p mcut_bench -- --sample
```

## Reka Bentuk Penilaian

- Pemisahan proses: Mod utama lalai menghasilkan anak proses `--worker <engine>` yang berasingan bagi setiap enjin, bagi mengelakkan cache statik dalaman atau kamus yang telah dimuatkan antara perpustakaan saling mengontaminasikan memori heap dan `Max RSS`.
- Perkiraan memori: Menggunakan kiraan atomik melalui `#[global_allocator]` tersuai untuk merekodkan secara masa nyata bait heap yang hidup, puncak heap dan bilangan alokasi, serta menggunakan `libc::getrusage` untuk mengumpul set tinggal air tinggi sebenar sistem（`Max RSS`）.
- Skop senario: Membandingkan serentak `mcut-stream`（kamus besar lalai）、`mcut-sm`（kamus kecil）、`mcut-zh` dengan garis dasar utama, meliputi ayat pendek Cina ringkas（`zh_short`）、artikel panjang Cina ringkas（`zh_doc`）、artikel panjang Cina tradisional（`zht_doc`）、mod carian Cina（`zh_search`）、artikel panjang Jepun（`ja_doc`）、artikel panjang Thai（`th_doc`）dan artikel panjang bercampur tujuh bahasa（`mixed_doc`）.
- Skop perbandingan: `charabia` mengaktifkan `chinese,thai,hebrew,greek,vietnamese,khmer,german-segmentation,turkish,swedish-recomposition` dalam lingkungan luar talian yang tersedia（tidak termasuk ciri `japanese` dan `korean` yang memerlukan muat turun kamus besar semasa pembinaan melalui talian）.
