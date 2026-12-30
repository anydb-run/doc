# mcut

Zero-copy, memori rendah, throughput tinggi, mendukung perpotongan kata campuran multibahasa (Mandarin Sederhana, Mandarin Tradisional, Jepang, Thai, dll.), ditujukan untuk pencarian teks lengkap, penentuan posisi sorot, dan skenario sumber daya terbatas.

Kata baru dan kata populer sosial kontemporer dapat dipotong secara alami tanpa aturan manual (misalnya `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Untuk istilah khusus lintas skrip seperti `C++`, `Rust语言`, `GPT-4o模型`, dapat dikunci utuh melalui kamus pengguna `.mdict` yang telah dibangun sebelumnya.

Hanya menyediakan antarmuka identifikasi multibahasa otomatis yang terpadu: instans global `MCUT` yang siap pakai dan `Cutter::builder()` yang dapat dikonfigurasi sama-sama mengimplementasikan trait `Cut` dengan dispatch statis tanpa biaya. Crate logika inti `mcut` sepenuhnya terpisah dari paket model opsional yang dibagi per bahasa (secara default menyematkan kosakata besar; kosakata kecil juga dapat dipilih, atau semuanya dihilangkan dan dipasang secara eksternal); semua model dipetakan melalui page fault sesuai kebutuhan sebagai slice hanya-baca `&'static [u8]`, tanpa alokasi heap saat cold start. Inferensi menggunakan fast path di stack khusus karakter Han + penentuan batas tervektorisasi `fearless_simd`; `cut_each` tidak melakukan alokasi heap pada kondisi stabil, dan seluruh pustaka menggunakan `#![forbid(unsafe_code)]`.

## Benchmark Performa

${ ./bench.md }

## Penggunaan dan Mode Tokenisasi

Contoh berikut memiliki logika yang konsisten dengan [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

```rust
use mcut::{
  Cut, CutMode, CutOption, Cutter, Lang, LangCut, MCUT, Model, OwnedUserDict, Token, UserDict,
};

struct LaoCut;

impl LangCut for LaoCut {
  fn matches(&self, ch: char) -> bool {
    matches!(ch as u32, 0x0E80..=0x0EFF)
  }

  fn cut_run<'a, F: FnMut(Token<'a>)>(&self, run: &'a str, _mode: CutMode, mut emit: F) {
    emit(Token::word(run, 0, run.len()));
  }
}

fn main() {
  // 1. Instans global MCUT siap pakai mendemonstrasikan mode presisi, pemotongan penuh, dan pencarian
  let text = "Jembatan Sungai Yangtze Nanjing";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Mengenali secara otomatis campuran bahasa, bahasa Tionghoa Tradisional, serta pengenal berbahasa Inggris, angka, dan nomor versi
  let mixed = "Qdrantのコードで単体テスト，Rust 1.85 mendukung UTF-8 dan GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Bahasa Tionghoa Tradisional dan 日本語テスト serta mesin pencari campuran Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Output streaming tanpa alokasi heap, sekaligus mempertahankan offset byte spasi dan tanda baca
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, dunia 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Penimpaan dengan kamus pengguna zero-copy .mdict prabangun (mendukung istilah khusus lintas aksara seperti bahasa Rust / model GPT-4o)
  let owned = OwnedUserDict::from_word_li(["bahasa Rust", "model GPT-4o"]).expect("kamus pengguna valid");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Saya suka menggunakan bahasa Rust untuk memanggil model GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Tambahkan bahasa baru melalui LangCut sambil tetap mempertahankan perutean campuran multibahasa bawaan
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Kota Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Lihat statistik model kosong zero-copy
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Mode Tokenisasi

- `CutMode::Precise`: melakukan pemotongan optimal satu lintasan berdasarkan skor batas per titik, dengan tetap melindungi gugus suku kata TCC bahasa Thailand dan batas keras kamus pengguna.
- `CutMode::Search`: berdasarkan kata hasil mode presisi, menambahkan subkata 2/3 karakter yang ditemukan dalam kamus untuk kata dengan panjang lebih dari 2 karakter; kata panjang tak dikenal yang subkatanya tidak ditemukan dalam kamus dipecah pada batas lemah sesuai ambang negatif, kemudian kata aslinya dikeluarkan untuk meningkatkan recall indeks terbalik mesin pencari.
- `CutMode::Full`: mengenumerasi semua kecocokan awalan kamus (termasuk kamus pengguna lintas aksara), cocok untuk analisis kecocokan kamus; karakter Han tanpa kecocokan kamus dikembalikan sebagai karakter tunggal, bahasa Jepang sebagai segmen aksara yang lebih halus, dan bahasa Thailand sebagai gugus TCC.

Bahasa yang tidak dipisahkan oleh spasi (Korea, Inggris, Rusia, Arab, Yunani, Ibrani, Devanagari, dll.) secara otomatis mempertahankan apostrof, tanda hubung, garis bawah, serta sambungan pemisah ribuan/titik desimal di dalam kata pada mode presisi dan pencarian (seperti `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), dan semua angka ditandai sebagai `TokenKind::Number`.

### Pemisahan Paket Kosakata Berlapis dan Penyesuaian Fitur

Bobot model dibagi menjadi 6 crate data `#![no_std]` tanpa dependensi berdasarkan "bahasa × skala", dan diambil sesuai kebutuhan melalui pengendalian ketat `dep:`; selanjutnya, saat hanya crate algoritma yang ditingkatkan, data kamus tidak perlu diunduh ulang. Jika fitur besar/kecil untuk bahasa yang sama diaktifkan bersamaan (misalnya `--all-features` atau penggabungan dependensi dari beberapa pihak), kosakata besar diprioritaskan berdasarkan sifat aditif fitur dan linker menghapus kosakata kecil melalui eliminasi kode mati:

| Fitur / paket kosakata | Kosakata / ukuran slot | Ukuran asli | Unduhan terkompresi (`gz`) | `word_F1` evaluasi yang dipertahankan |
|---|---|---:|---:|---|
| `mcut_zh` (`zh`, default) | 158,000 kata / 328,032 slot | 4.15 MiB | 2.12 MiB | Sederhana `0.9804` (batas `0.9930`) · Tradisional `0.9591` |
| `mcut_ja` (`ja`, default) | 60,000 kata / 161,960 slot | 2.09 MiB | 1.03 MiB | Jepang `0.9843` (batas `0.9943`) |
| `mcut_th` (`th`, default) | 35,000 kata / 158,360 slot | 1.99 MiB | 1.00 MiB | Thai `0.9214` (batas `0.9703`) |
| `mcut_zh_sm` (`zh-sm`) | 48,000 kata / 101,360 slot | 1.35 MiB | 0.68 MiB | Sederhana `0.9162` (batas `0.9695`) · Tradisional `0.8863` |
| `mcut_ja_sm` (`ja-sm`) | 25,000 kata / 60,328 slot | 0.82 MiB | 0.39 MiB | Jepang `0.9816` (batas `0.9933`) |
| `mcut_th_sm` (`th-sm`) | 24,000 kata / 108,576 slot | 1.37 MiB | 0.68 MiB | Thai `0.9015` (batas `0.9629`) |

- Fitur default: `default = ["global", "lg"]` (mengaktifkan `MCUT` global dan kosakata besar `zh`/`ja`/`th`; total ketiga bahasa `8.23 MiB` mentah / `4.15 MiB` unduhan `gz`).
- Konstruksi tepi ringan: `default-features = false, features = ["global", "sm"]` (total kamus kecil tiga bahasa `3.54 MiB` mentah / unduhan `1.76 MiB` `gz`).
- Pengurangan dan kombinasi per bahasa: mendukung pengaktifan `zh` saja, atau kombinasi seperti `["global", "zh", "ja-sm"]`.
- Nol penyematan dengan model eksternal: `default-features = false` sama sekali tidak menyematkan model maupun `MCUT`; digunakan bersama `Model::from_slice` / `UserDict::from_slice` untuk memetakan slice `mmap` runtime secara zero-copy secara langsung; saat `Cutter::builder().with_model(model)` menimpa model untuk suatu bahasa, halaman `.rodata` bawaan yang terkait sama sekali tidak diakses.

## Hasil Tokenisasi Kalimat Umum Bahasa Tionghoa

Berikut adalah output terukur `MCUT` dari `mcut_bench -- --sample` untuk kalimat ambigu umum dalam bahasa Tionghoa, kalimat Tradisional, dan kalimat campuran multibahasa:

| Teks asli | Mode Precise | Mode Search |
|---|---|---|
| Jembatan Sungai Yangtze Nanjing | Kota Nanjing / Jembatan Sungai Yangtze | Nanjing / Kota Nanjing / Sungai Yangtze / jembatan besar / Jembatan Sungai Yangtze |
| Orang yang sudah menikah dan yang belum menikah | menikah / yang / dan / belum / menikah / yang | menikah / yang / dan / belum / menikah / yang |
| meneliti asal-usul kehidupan | meneliti / kehidupan / dari / asal-usul | meneliti / kehidupan / dari / asal-usul |
| Lelang tenis meja telah selesai | tenis meja / lelang / selesai | pingpong / tenis meja / lelang / selesai |
| Hari hujan menahan tamu, hari menahan orang tetapi tidak | hari hujan / menahan / tamu / hari / menahan orang / tidak menahan | turun hujan / hari hujan / hari hujan / menahan / tamu / hari / menahan orang / tidak menahan |
| Petugas perawan di sektor industri dan informatika setiap bulan melewati departemen bawahannya dan selalu harus menjelaskan secara langsung pekerjaan pemasangan perangkat teknis seperti switch 24-port | industri / informasi / perawan / petugas / setiap bulan / melewati / bawahan / departemen / selalu / harus / secara langsung / menjelaskan / 24 / port / switch / seperti / teknis / perangkat / dari / pemasangan / pekerjaan | industri / informasi / perawan / petugas / setiap bulan / melewati / bawahan / departemen / selalu / harus / secara langsung / menjelaskan / 24 / port / pertukaran / switch / seperti / teknologi / teknis / perangkat / dari / pemasangan / pekerjaan |
| Bank Rakyat Tiongkok mengumumkan penurunan rasio cadangan deposito | Bank Rakyat Tiongkok / mengumumkan / menurunkan / deposito / cadangan / rasio | Tiongkok / warga negara / rakyat / bank / orang Tiongkok / Bank Rakyat Tiongkok / mengumumkan / menurunkan / deposito / persiapan / cadangan / rasio |
| Rust 1.85 mendukung UTF-8, GPT-4o, dan v1.20.3 pencarian teks lengkap berperforma tinggi | Rust / 1.85 / mendukung / UTF-8 / GPT-4o / dan / v1.20.3 / berperforma tinggi / teks lengkap / pencarian | Rust / 1.85 / mendukung / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / dan / v1.20.3 / v1 / 20 / 3 / performa / berperforma tinggi / teks lengkap / pencarian |
| Saya mengembangkan mesin pencari dengan C++ dan bahasa Rust | saya / menggunakan / C / dan / Rust / bahasa / mengembangkan / mesin pencari | saya / menggunakan / C / dan / Rust / bahasa / mengembangkan / pencarian / indeks / mesin / mesin pencari |
| Hari ini pergi ke Jembatan Sungai Yangtze di Kota Nanjing. Besok akan menguji di Tokyo. | Hari ini / pergi / Kota Nanjing / Jembatan Sungai Yangtze / besok / akan / Tokyo / di / menguji / -kan / - | Hari ini / pergi / Nanjing / Kota Nanjing / Sungai / Jembatan / Jembatan Sungai Yangtze / besok / akan / Tokyo / di / te / s / tes / -kan / - |
| Sistem basis data mesin pencari dan kecerdasan buatan bahasa Tionghoa Tradisional | tradisional / bahasa Tionghoa / pencarian / mesin / dan / kecerdasan buatan / basis data / sistem | tradisional / bahasa Tionghoa / pencarian / mesin / dan / buatan / kecerdasan / kecerdasan buatan / data / basis data / sistem |
| Pemerintah Kota Taipei mendorong teknologi kereta api cepat dan pemrosesan bahasa alami | Kota Taipei / pemerintah / mendorong / kereta api cepat / dan / bahasa alami / pemrosesan / teknologi | Taipei / Kota Taipei / pemerintah / mendorong / kecepatan tinggi / kereta api / kereta api cepat / dan / alami / bahasa / bahasa alami / pemrosesan / teknologi |
| Mesin Pencari Campuran Tionghoa Tradisional, Tes Bahasa Jepang, dan Rust 1.85 | Tionghoa / Tradisional / dan / Bahasa / Jepang / tes / serta / Rust / 1.85 / campuran / mesin / pencari | Tionghoa / Tradisional / dan / Bahasa / Jepang / te / s / tes / serta / Rust / 1.85 / campuran / mesin / pencari |

Kata baru dan kata populer media sosial masa kini juga dapat disegmentasi secara alami tanpa aturan manual (misalnya `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Untuk istilah khusus lintas aksara seperti `C++`, `Rust语言`, dan `GPT-4o模型`, seluruh kata dapat dikunci langsung melalui kamus pengguna `.mdict` yang telah dibangun (lihat langkah 4 di bagian sebelumnya).

## Algoritma dan Desain

- Klasifikasi Linear Poin-per-Titik Vektorisasi Blok (PLC): Mengadopsi [Vaporetto](https://arxiv.org/abs/2406.17185) untuk memodelkan pemecahan kata sebagai pengskoran linear di setiap celah karakter, menghilangkan sepenuhnya kisi Viterbi dan array dinamis di heap. Jalur reguler menggunakan buffer stack kontiguus 128 slot tetap dan pemangkasan prefix `i16x8` [fearless_simd](https://crates.io/crates/fearless_simd) untuk penentuan batas batch; kalimat pendek karakter Han BMP murni lebih lanjut masuk ke jalur cepat stack superminim, mendekode langsung dengan step 3 byte, pre-lipatan bias tipe `HAN4`, dan, dengan pembuktian matematis bahwa tidak ada overflow `i16`, menggunakan pengakumulasian single-instruction `wrapping_add`, dengan memori kerja tambahan konstan $O(1)$. Mode `Search` memanfaatkan ulang hasil hit dictionary 2/3 kata yang terekam dalam bitmask `u64`/`u128` pada fase pengskoran, sehingga tidak perlu pencarian kedua untuk kata panjang.
- Pohon Prefix Terpadu `FusedTrie` SWAR SwissTable 8 Slot: Mengintegrasikan bobot karakter tunggal, bobot 2/3-gram, dan pencocokan prefix dictionary dua tingkat ke dalam satu struktur statis zero-copy, serta melakukan validasi slice berdasarkan kelompok slot tetap saat fase pemuatan, sehingga menghindari overhead segmentasi dan pembagian di jalur panas. Karakter Han BMP di zona panas dipetakan ke ID karakter kompak 14-bit dalam satu langkah melalui array akses langsung; tabel bobot karakter tunggal 4 byte tetap berada di cache L1; slot transisi dengan kedalaman ≥ 2 menggunakan perbandingan serentak tag 7-bit SWAR tanpa carry `u64` dalam kelompok 8 slot, di mana sekitar 95% kueri miss dihentikan setelah memuat byte kontrol karakter tunggal tanpa menyentuh tabel slot utama; node internal juga dilengkapi filter Bloom anak 20-bit dan bit tingkat kekuatan kamus 2-bit, dipadukan dengan prefetch perangkat lunak 4 kata di depan untuk menyamarkan latensi akses memori.
- Pemindaian batas kalimat SIMD dan perutean lintas aksara: dokumen tanpa kana langsung melewati pemotongan per kalimat melalui pemeriksaan cepat seluruh segmen `u8x16` `fearless_simd`; tanda baca CJK dan simbol lebar penuh menggunakan fast path rentang untuk menghindari pencarian tabel Unicode yang lambat. Dokumen yang mengandung kana menggabungkan kana dengan 515 karakter Han yang saling eksklusif antara Tionghoa dan Jepang (pencarian tabel bitmap `[u64; 328]` `O(1)` pada waktu kompilasi) untuk secara otomatis menentukan perutean pemotongan segmen Tionghoa, Jepang, atau campuran dalam kalimat.
- Abstraksi trait terpadu tanpa biaya: `Cut` menyatukan titik masuk `MCUT`, `Cutter`, dan `PlcSegmenter`; `LangCut` dan `LangPack` memperluas bahasa baru melalui rantai generik waktu kompilasi `LangChain<L, E>` (atau slice/`Vec`); placeholder berukuran nol `NoLang::IS_EMPTY` menghilangkan cabang yang tidak perlu pada waktu kompilasi.
- Format biner `.mcut` dan `.mdict`: `.mcut` (header file 80 byte yang mencakup bobot kamus dua tingkat 30 byte + tabel tipe + `FusedTrie`) dan `.mdict` (header file 32 byte + penanda aksara campuran + FST asiklik minimal Daciuk) sama-sama memiliki magic number, validasi out-of-bounds saat pemuatan, dan checksum `ihash::hash32`; setelah validasi berhasil, keduanya dapat dirujuk secara zero-copy.

## Pelatihan Offline dan Kamus Prabangun

Kamus yang telah disiapkan terus diperbarui secara berkelanjutan dan korpusnya lebih mutakhir daripada leksikon statis tradisional: selain korpus dasar `Ultra-FineWeb-zh`, `FineWeb-2`, dan Universal Dependencies, kamus ini juga mengintegrasikan istilah populer waktu nyata dari jejaring sosial nyata [Bluesky](https://bsky.network/), sehingga kata-kata baru kontemporer seperti `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥`, dan lain-lain langsung tersegmentasi secara akurat sejak awal.

Korpuses lengkap, crawler, dan alat pelatihan telah dihosting secara terpisah di [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Pengumpulan korpus sosial berbasis PageRank (`mcut_train crawl`): menggabungkan aliran live dan benih topik untuk membangun graf relasi follow multibahasa, menyaring akun aktif melalui Personalized PageRank yang sensitif terhadap topik (default `min_follower = 10`; untuk Tionghoa Sederhana/Tradisional tanpa batas atas, ambil sebanyak yang ada), memfilter akun dengan sedikit postingan dan akun dengan follow palsu, lalu menyimpannya dalam direktori per bahasa `data/{zh,zh-TW,ja,th}` dengan satu file [NestedText](https://nestedtext.org/) (`.nt`) per orang; sebelum ditulis, otomatis melakukan deduplikasi postingan asli dalam satu penulis dan SimHash serta mendukung pembaruan inkremental dari titik henti berdasarkan `last_rkey`.
- Deduplikasi hash semantik (`mcut_train dedup`): menggunakan Charikar SimHash 64-bit dan LSH 5 segmen (jarak Hamming tidak melebihi 4 dianggap serupa) untuk deduplikasi lintas posting dan pemisahan frasa independen, secara simultan mengeluarkan aliran korpuses dengan identifikasi penulis untuk mengukur distribusi lintas penulis.
- Penambangan kata baru tanpa supervisi dua aliran (`mcut_train mine`): menggabungkan korpuses web multi-shard dan aliran korpuses multi-penulis sosial, secara komprehensif menggunakan Min-Split mutual information (PMI), entropi cabang kiri-kanan ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), jumlah jenis adjakan ([Feng et al. 2004](https://aclanthology.org/J04-1004/)), dan koreksi penyerapan substrat C-value untuk menemukan kata baru, kemudian memfilter fragmen dan noise melalui `filter/*.txt` serta audit kamus manual.
- Batasi pos kata AutoPhrase + distilasi diri EM MDL tingkat kata (`mcut_train em-segment`): terinspirasi [AutoPhrase](https://arxiv.org/abs/1702.04457) dan Unigram LM ([Kudo 2018](https://arxiv.org/abs/1804.10959)), hanya kata baru berkoherensi tinggi yang lolos uji batasi pos kata dan gain kompresi MDL tingkat kata yang digabungkan ke kamus, menjalankan 3 putaran EM Viterbi resegmentasi dan melalui OpenCC (`s2twp`/`s2hk`) digabungkan dengan kata baru sosial Mandarin Tradisional nyata untuk menghasilkan kamus inti/ekstensi dua tingkat.
- SVM linear L1-L2 dan pemotongan pengaruh (`mcut_train train`): penyelesaian descent koordinat untuk SVM linear L1-regularized L2-loss, menyaring n-gram berimbalan tinggi berdasarkan pengaruh berbobot frekuensi $\sum |w| \cdot \sqrt{f}$ dan mengkuantisasi paket menjadi `.mcut`.

Saat perlu mengambil korpuses sosial terbaru dan melatih ulang kamus secara berkala, lakukan langkah-langkah di bawah:

```bash
# 1. Clone repositori korpuses dan pelatihan independen
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Pengambilan incremental korpuses Bluesky terbaru berbasis PageRank ke data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Deduplikasi hash semantik, penambangan kata baru dua aliran, resegmentasi EM, dan melatih ulang 6 model ke mcut_dict
./script/train_all.sh

# 4. Audit kamus OOV baru dan perbandingan segmentasi model lama vs baru (cukup tambahkan kata noise ke filter/zh.txt lalu jalankan ulang)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Kompilasi kamus teks menjadi kamus biner .mdict zero-copy, atau lihat statistik model/kamus
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Rincian Benchmark Performa

${ ./bench/detail.md }
