# mcut

Perpustakaan pementokan salinan sifar, memori rendah, belanjawan tinggi, menyokong bercampur pelbagai bahasa (Cina Mudah, Cina Tradisional, Jepun, Thai, dll.), terarah kepada carian teks penuh, penyorotan kedudukan dan skop sumber terhad.

Perkataan baharu dan istilah popular media sosial kontemporari boleh dipotong secara semula jadi tanpa peraturan manual (seperti `企业的护城河是什么` → `企业 / 的 / 护城河 / 是 / 什么`, `新能源汽车供应链、高性价比微服务、去中心化区块链与半导体光刻机` → `新能源汽车 / 供应链 / 高性价比 / 微服务 / 去中心化 / 区块链 / 与 / 半导体 / 光刻机`, `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，逛小红书看脆友聊智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 逛 / 小红书 / 看 / 脆友 / 聊 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Untuk istilah khas lintas skrip seperti `C++`, `Rust语言`, `GPT-4o模型`, boleh dikunci sebagai kata utuh melalui kamus pengguna `.mdict` prabinaan.

Hanya mendedahkan antara muka pengenal pasti automatik pelbagai bahasa yang seragam: instans global `MCUT` sedia guna dan `Cutter::builder()` boleh dikonfigurasikan kedua-duanya mengimplementasikan trait `Cut` pembahagian statik kos sifar. Crate logik teras `mcut` dinyahgandingkan sepenuhnya daripada pakej model pilihan yang dibahagikan mengikut bahasa (secara lalai terbenam kamus besar, juga boleh pilih kamus kecil atau buang sepenuhnya dan gantung luar); semua model melalui slis hanya-baca `&'static [u8]` dipetakan halaman kurang ikut keperluan, permulaan sejuk sifar alokasi tumpukan, penalaran menggunakan laluan laju atas timbunan kanji tulen + penentuan sempadan vektor `fearless_simd`, `cut_each` keadaan mantap sifar alokasi tumpukan, seluruh perpustakaan `#![forbid(unsafe_code)]`.

## Penilaian Prestasi

${ ./bench.md }

## Penggunaan dan Mod Pementokan

Contoh di bawah ini mempunyai logik yang konsisten dengan [cut.rs](https://atomgit.com/anydb/alg-text/blob/main/mcut/examples/cut.rs):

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
  // 1. Instans global MCUT sedia guna: demonstrasi mod tepat, pemotongan penuh dan carian
  let text = "Jambatan Sungai Yangtze Nanjing";
  for mode in CutMode::ALL {
    let word_li: Vec<&str> = MCUT.cut(text, *mode).into_iter().map(|t| t.text).collect();
    println!("zh [{mode}]: {word_li:?}");
  }

  // 2. Pengenal pastian automatik bahasa bercampur, Cina Tradisional dan penyusun penanda Inggeris/nombor/senarai versi
  let mixed = "Qdrantのコードで単体テスト，Rust 1.85 menyokong UTF-8 dan GPT-4o";
  let auto_li: Vec<&str> = MCUT
    .cut(mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("auto: {auto_li:?}");

  let zht_mixed = "Cina Tradisional dan 日本語テスト serta enjin carian bercampur Rust 1.85";
  let zht_li: Vec<&str> = MCUT
    .cut(zht_mixed, CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("zht+ja+en: {zht_li:?}");

  // 3. Output strim alokasi tumpukan sifar, serentak mengekalkan perpindahan bait ruang dan tanda baca
  let opt = CutOption::precise().with_separator();
  print!("stream: ");
  MCUT.cut_each("Hello, dunia 2026!", opt, |tok| {
    print!("[{}:{}] ", tok.text, tok.start);
  });
  println!();

  // 4. Prabina liputan kamus pengguna salinan sifar .mdict (menyokong perkataan khusus rentas skrip seperti bahasa Rust / model GPT-4o dll.)
  let owned = OwnedUserDict::from_word_li(["Rust语言", "GPT-4o模型"]).expect("kamus pengguna sah");
  let mdict_byte = owned.as_slice();
  let user_dict = UserDict::from_slice(mdict_byte).expect("valid mdict");
  let custom = Cutter::builder().with_user_dict(user_dict).build();
  let custom_li: Vec<&str> = custom
    .cut("Saya suka menggunakan bahasa Rust untuk memanggil model GPT-4o", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("user_dict: {custom_li:?}");

  // 5. Menyambung bahasa baharu melalui LangCut, mengekalkan laluan bercampur pelbagai bahasa terbina
  let ext = Cutter::builder().with_lang(LaoCut).build();
  let ext_li: Vec<&str> = ext
    .cut("Hello ສະບາຍດີ Nanjing!", CutMode::Precise)
    .into_iter()
    .map(|t| t.text)
    .collect();
  println!("ext_lang: {ext_li:?}");

  // 6. Lihat maklumat statistik model salinan sifar kosong
  let empty = Model::empty(Lang::Zh);
  println!("empty stat: {}", empty.stat());
}
```

### Mod Pementokan

- `CutMode::Precise`: Pemotongan optimum laluan tunggal berdasarkan skor sempadan titik, seiring perlindungan kelompok suku kata TCC Thai dan sempadan keras kamus pengguna.
- `CutMode::Search`: Atas asas kata tepat, menambah subkata 2/3 aksara yang terserang kamus untuk kata yang lebih panjang daripada 2 aksara; kata tak berdaftar panjang yang tidak terserang subkata kamus dibahagikan mengikut ambang negatif pada sempadan lemah kemudian mengeluarkan kata asal, meningkatkan panggil balik terbalik enjin carian.
- `CutMode::Full`: Senaraikan semua padanan imbuhan kamus (termasuk kamus pengguna lintas skrip), sesuai untuk analisis serangan kamus; aksara Cina tanpa serangan kamus jatuh kembali kepada aksara tunggal, Jepun kepada segmen skrip halus, Thai kepada kelompok TCC.

Rumi berasingan ruang (Korea, Inggeris, Rusia, Arab, Yunani, Ibrani, Devanagari, dll.) pada mod tepat dan carian secara automatik mengekalkan tanda apostrof, sengkang, garisan bawah dan penghubung pemisah perpuluhan/titik perpuluhan dalam kata (seperti `UTF-8`, `GPT-4o`, `v1.20.3`, `1,000,000`, `3.5`, `don't`, `по-русски`, `foo_bar`), nombor diseragam tandakan sebagai `TokenKind::Number`.

### Pembungkusan Berlapis Kamus dan Pemotongan Ciri

Bobot model dibahagikan mengikut "bahasa × saiz" kepada 6 crate data `#![no_std]` sifar kebergantungan, ditarik ikut keperluan melalui pengawalan ketat `dep:`; pada masa hadapan hanya menaikkan crate algoritma tanpa perlu muat turun semula data kamus. Apabila ciri besar/kecil bahasa yang sama dibuka serentak (seperti `--all-features` atau pencampuran pelbagai kebergantungan), kamus besar diberi keutamaan kebolehtambahan dan kod mati kamus kecil dihapus oleh pautan:

| Ciri / Pakej Kamus | Saiz Kamus / Slot | Saiz Asal | Muat Turun Mampat (`gz`) | Penilaian `word_F1` Disimpan |
|---|---|---:|---:|---|
`mcut_zh` (`zh`, lalai) | 158,000 perkataan / 328,032 slot | 4.15 MiB | 2.12 MiB | Cina Ringkas `0.9804` (sempadan `0.9930`) · Cina Tradisional `0.9591` |
`mcut_ja` (`ja`, lalai) | 60,000 perkataan / 161,960 slot | 2.09 MiB | 1.03 MiB | Jepun `0.9843` (sempadan `0.9943`) |
`mcut_th` (`th`, lalai) | 35,000 perkataan / 158,360 slot | 1.99 MiB | 1.00 MiB | Thai `0.9214` (sempadan `0.9703`) |
`mcut_zh_sm` (`zh-sm`) | 48,000 perkataan / 101,360 slot | 1.35 MiB | 0.68 MiB | Cina Ringkas `0.9162` (sempadan `0.9695`) · Cina Tradisional `0.8863` |
`mcut_ja_sm` (`ja-sm`) | 25,000 perkataan / 60,328 slot | 0.82 MiB | 0.39 MiB | Jepun `0.9816` (sempadan `0.9933`) |
`mcut_th_sm` (`th-sm`) | 24,000 perkataan / 108,576 slot | 1.37 MiB | 0.68 MiB | Thai `0.9015` (sempadan `0.9629`) |

- Ciri lalai: `default = ["global", "lg"]` (mengaktifkan `MCUT` global dan senarai perkataan besar `zh`/`ja`/`th`, jumlah tiga bahasa `8.23 MiB` asal / `4.15 MiB` muat turun `gz`).
- Pembinaan tepi ringan: `default-features = false, features = ["global", "sm"]` (jumlah kamus kecil tiga bahasa `3.54 MiB` asal / `1.76 MiB` muat turun `gz`).
- Pemotongan dan pencampuran mengikut bahasa: menyokong buka tunggal `zh`, atau campur seperti `["global", "zh", "ja-sm"]`.
- Sifar terbenam luar: `default-features = false` sama sekali tidak terbenam model dan `MCUT`, dipadankan `Model::from_slice` / `UserDict::from_slice` untuk pemetaan salinan sifar terus slis `mmap` masa larian; apabila menimpa bahasa tertentu melalui `Cutter::builder().with_model(model)`, halaman `.rodata` terbina sepadan tidak diakses langsung.

## Kesan Pementokan Ayat Cina Biasa

Berikut adalah output nyata `MCUT` daripada `mcut_bench -- --sample` pada ayat ambiguiti Cina biasa, ayat Tradisional dan ayat bercampur pelbagai bahasa:

| Asal | Mod Precise | Mod Search |
|---|---|---|
| Jambatan Yangtze Nanjing | Nanjing / Jambatan Yangtze | Nanjing / Nanjing / Yangtze / Jambatan Besar / Jambatan Yangtze |
| yang berkahwin dan yang belum berkahwin | berkahwin / yang / dan / belum / berkahwin / yang | berkahwin / yang / dan / belum / berkahwin / yang |
| Kajian asalan kehidupan | kajian / kehidupan / yang / asalan | kajian / kehidupan / yang / asalan |
| Lelang pingpong tamat | pingpong / lelang / tamat | ping / pingpong / lelang / tamat |
| Hari hujan tahan tetamu hari tahan orang tidak tahan | hari hujan / tahan / tetamu / hari / tahan orang / tidak tahan | hujan / hari hujan / hari hujan / tahan / tetamu / hari / tahan orang / tidak tahan |
| Pegawai virgin MIIT setiap bulan melalui jabatan bawahan mesti secara peribadi serahkan kerja pemasangan komponen teknikal seperti 24 unit suis | kerja / maklumat / virgin / pegawai / setiap bulan / melalui / bawah / jabatan / semua / mesti / peribadi / serah / 24 / unit / suis / dan lain-lain / teknikal / komponen / yang / pemasangan / kerja | kerja / maklumat / virgin / pegawai / setiap bulan / melalui / bawah / jabatan / semua / mesti / peribadi / serah / 24 / unit / tukar / suis / dan lain-lain / teknologi / teknikal / komponen / yang / pemasangan / kerja |
| Bank Rakyat China umumkan penurunan kadar simpanan wajib | Bank Rakyat China / umumkan / turunkan / simpanan / simpanan wajib / kadar | China / rakyat / rakyat / bank / orang Cina / Bank Rakyat China / umumkan / turunkan / simpanan / persediaan / simpanan wajib / kadar |
| Rust 1.85 menyokong carian teks penuh berprestasi tinggi UTF-8, GPT-4o dan v1.20.3 | Rust / 1.85 / menyokong / UTF-8 / GPT-4o / dan / v1.20.3 / berprestasi tinggi / teks penuh / carian | Rust / 1.85 / menyokong / UTF-8 / UTF / 8 / GPT-4o / GPT / 4o / dan / v1.20.3 / v1 / 20 / 3 / prestasi / berprestasi tinggi / teks penuh / carian |
| Saya guna C++ dan bahasa Rust untuk bina enjin carian | saya / guna / C / dan / Rust / bahasa / bina / enjin carian | saya / guna / C / dan / Rust / bahasa / bina / carian / indeks / enjin / enjin carian |
| Hari ini pergi ke Jambatan Yangtze, Nanjing. Esok akan melakukan ujian di Tokyo. | hari ini / pergi / Nanjing / Jambatan Yangtze / esok / は / Tokyo / で / ujian / し / ます | hari ini / pergi / Nanjing / Nanjing / Yangtze / Jambatan Besar / Jambatan Yangtze / esok / は / Tokyo / で / tes / to / ujian / し / ます |
| Sistem pangkalan data enjin carian Cina Tradisional dan kecerdasan buatan | Tradisional / Cina / carian / enjin / dan / kecerdasan buatan / pangkalan data / sistem | Tradisional / Cina / carian / enjin / dan / artifisial / bijak / kecerdasan buatan / data / pangkalan data / sistem |
| Kerajaan Taipei menggalakkan teknologi kereta api laju tinggi dan pemprosesan bahasa semula jadi | Taipei / kerajaan / menggalakkan / kereta api laju tinggi / dan / bahasa semula jadi / pemprosesan / teknologi | Taipei / Taipei / kerajaan / menggalakkan / laju tinggi / kereta api / kereta api laju tinggi / dan / semula jadi / bahasa / bahasa semula jadi / pemprosesan / teknologi |
| Enjin carian hibrid Cina Tradisional, bahasa Jepun dan Rust 1.85 | Tradisional / Cina / dan / Jepun / bahasa / テスト / dan / Rust / 1.85 / hibrid / carian / enjin | Tradisional / Cina / dan / Jepun / bahasa / テス / スト / テスト / dan / Rust / 1.85 / hibrid / carian / enjin |

Perkataan baharu dan istilah panas media sosial kontemporari juga boleh dipecahkan secara semula jadi tanpa peraturan manual (contohnya `这一届网友都说嘉豪很有松弛感，打工人面对草台班子，需要情绪价值也被视频硬控，逛小红书看脆友聊大模型、智能体和豆包还有青鳥行动` → `这 / 一届 / 网友 / 都 / 说 / 嘉豪 / 很 / 有 / 松弛感 / 打工人 / 面对 / 草台班子 / 需要 / 情绪价值 / 也 / 被 / 视频 / 硬控 / 逛 / 小红书 / 看 / 脆友 / 聊 / 大模型 / 智能体 / 和 / 豆包 / 还有 / 青鳥 / 行动`). Bagi istilah khusus merentas skrip seperti `C++`, `Rust语言`, `GPT-4o模型`, perkataan penuh boleh dikunci terus melalui kamus pengguna `.mdict` yang dibina terlebih dahulu (lihat langkah 4 dalam bahagian sebelumnya).

## Algoritma dan Reka Bentuk

- Pengvektoran blok klasifikasi linear per-titik (PLC): Mengambil idea dari [Vaporetto](https://arxiv.org/abs/2406.17185) yang memodelkan segmentasi sebagai penilaian linear pada setiap jurang aksara, menghapuskan sepenuhnya kisi Viterbi dan array dinamik heap. Laluan standard menggunakan penyangga tumpukan bersepadu 128 slot tetap dengan penentuan sempadun berkelompok pemotongan awalan [fearless_simd](https://crates.io/crates/fearless_simd) `i16x8`; ayat pendek aksara CJK BMP tulen masuk ke lalan pantas tumpukan ultra-minimum, mengesan terus dengan langkah 3 bait, pralipat bias jenis `HAN4`, dan menggunakan penambahan `wrapping_add` arahan tunggal di bawah syarat bebas langkau `i16` yang dibuktikan secara matematik, dengan memori kerja tambahan malar $O(1)$. Mod `Search` menggunakan semula hasil padanan kamus 2/3 perkat yang direkodkan ke dalam topeng bit `u64`/`u128` pada peringkat penilaian, menghilangkan pencarian kamus kedua untuk perkataan panjang.
- Trie berpadu SwissTable 8 slot SWAR (`FusedTrie`): Menggabungkan berat perkataan tunggal, berat n-gram 2/3, dan padanan awalan kamus dua lapis ke dalam struktur statik nol salinan yang sama, serta melakukan pengesahan potongan kumpulan slot tetap semasa fasa muat, elakkan kos penyegmendan dan pembahagian pada lalan panas. Aksara CJK BMP pada zon panas dipetakan terus melalui array akses langsung ke ID aksara padat 14-bit; jadual berat perkataan tunggal 4 bait sentiasa berada dalam cache L1; slot peralihan dalam ≥ 2 menggunakan perbandingan serentak tag 7-bit SWAR bebas bawa `u64` 8 slot per kumpulan, kira-kira 95% pertanyaan tidak padan berhenti setelah memuatkan bait kawalan perkataan tunggal tanpa menyentuh jadual slot utama; nod dalaman turut membawa penapis Bloom anak 20-bit dan bit peringkat kekuatan kamus 2-bit, dipadankan dengan pra-ambat perisian 4 perkat awal untuk menyembunyikan latensi akses memori.
- Imbasan Sempadan Ayat SIMD dan Laluan Lintas Skrip: Dokumen tanpa kana dipateni cepat keseluruhan melalui `fearless_simd` `u8x16` terus melangkau pemotongan mengikut ayat, tanda CJK dan simbol lebar penuh melalui laluan laju selang mengelak carian jadual Unicode perlahan; dokumen berisi kana digabungkan dengan kana dan 515 aksara Cina-Jepun saling eksklusif (peta bit masa kumpil `[u64; 328]` carian `O(1)`) secara automatik menentukan laluan potongan bercampur dalam ayat Cina, Jepun.
- Abstrak Trait Kos Sifar Seragam: `Cut` menyatukan masuk `MCUT`, `Cutter`, `PlcSegmenter`, `LangCut` dan `LangPack` mengembang bahasa baharu melalui rantaian generik masa kumpil `LangChain<L, E>` (atau slis/`Vec`), placeholder saiz sifar `NoLang::IS_EMPTY` menghapuskan cawangan lebihan pada masa kumpil.
- Format binari `.mcut` dan `.mdict`: `.mcut` (kepala fail 80 bait mengandungi bobot kamus dua lapisan 30 bait + jadual jenis + `FusedTrie`) dan `.mdict` (kepala fail 32 bait + tanda skrip bercampur + FST tanpa kitaran minimum Daciuk) kedua-duanya membawa nombor sihir, pengesahan luar sempadan masa muat dan jumlah pengesahan `ihash::hash32`, lepas pengesahan boleh rujukan salinan sifar.

## Latihan Luar Talian dan Kamus Prabinaan

Kamus yang dibina terlebih dahulu terus dikemas kini secara berterusan, dan korpusnya dikemas kini dengan lebih pantas berbanding pangkalan perkataan statik tradisional: selain `Ultra-FineWeb-zh`, `FineWeb-2` dan korpus asas Universal Dependencies, ia juga disambungkan dengan istilah panas masa nyata daripada rangkaian sosial sebenar [Bluesky](https://bsky.network/), menjadikan perkataan baharu kontemporari seperti `嘉豪`, `情绪价值`, `硬控`, `草台班子`, `打工人`, `大模型`, `小红书`, `脆友`, `松弛感`, `智能体`, `豆包`, `青鳥` dapat dipecahkan dengan tepat secara terus.

Korpus penuh, pembida dan alat latihan telah diturunkan secara berasingan di [mcut_train](https://atomgit.com/i18n-site/mcut_train):

- Pengumpulan korpus sosial berasaskan PageRank (`mcut_train crawl`): menggabungkan strim langsung dan benih topik untuk membina graf hubungan pengikut berbilang bahasa, menapis akaun aktif melalui Personalized PageRank peka topik (lalai `min_follower = 10`, Cina Ringkas dan Tradisional tanpa had, ambil sebanyak yang ada), selepas menapis akaun yang kurang membuat siaran dan akaun pengikut tiruan, disimpan mengikut direktori bahasa `data/{zh,zh-TW,ja,th}` dengan satu fail [NestedText](https://nestedtext.org/) (`.nt`) bagi setiap orang; sebelum menulis, secara automatik melakukan deduplikasi siaran asal dalam kalangan pengarang yang sama dan SimHash serta menyokong kemas kini inkremental mengikut titik putus `last_rkey`.
- Nyahduplikasi hesis semantik (`mcut_train dedup`): Menggunakan Charikar SimHash 64-bit dan LSH 5 segmen (jarak Hamming tidak melebihi 4 untuk menentukan persamaan) nyahduplikasi lintas hujung dan membahagikan frasa bebas, serentak mengeluarkan aliran korpus bertanda pengarang untuk mengukur taburan lintas pengarang.
- Galian perkataan baharu tidak bersemasa dwi-aliran (`mcut_train mine`): Menggabungkan korpus web pelbagai shard dan aliran korpus pelbagai pengarang sosial, menggabungkan maklumat bersama Min-Split (PMI), entropi cawangan kiri/kanan ([Jin & Tanaka-Ishii 2006](https://aclanthology.org/P06-2056/)), bilangan jenis jiran ([Feng et al. 2004](https://aclanthology.org/J04-1004/)) dan pembetulan serapan substrung C-value untuk mengesan perkataan baharu, dan melalui `filter/*.txt` serta pengauditan kamus manual menapis serpihan dan bising.
- Sempadan Kelas Perkataan AutoPhrase + Pemurnian MDL Tahap Kata EM (`mcut_train em-segment`): Mengambil [AutoPhrase](https://arxiv.org/abs/1702.04457) dan LM Unigram ([Kudo 2018](https://arxiv.org/abs/1804.10959)), hanya menggabungkan perkataan baharu berkohesi tinggi yang lulus ujian sempadan kelas perkataan dan keuntungan pemampatan MDL tahap kata ke dalam kamus, melaksanakan 3 pusingan pementokan semula Viterbi EM dan melalui OpenCC (`s2twp`/`s2hk`) serta perkataan baharu sosial Cina Tradisional sebenar menghasilkan kamus dua lapisan teras/luasan.
- SVM Linear L1-L2 dan Pemotongan Daripada (`mcut_train train`): Penyelesaian penurunan koordinat SVM linear kerugian L2 teratur L1, menapis n-gram berfaedah tinggi mengikut daripada tertimbang frekuensi $\sum |w| \cdot \sqrt{f}$ dan kuantum pembungkusan kepada `.mcut`.

Apabila perlu mengambil korpus sosial terkini secara berkala dan melatih semula kemas kini kamus, laksanakan langkah-langkah berikut:

```bash
# 1. Klon repo korpus dan latihan berasingan
git clone https://atomgit.com/i18n-site/mcut_train
cd mcut_train

# 2. Ambil inkremental korpus Bluesky terkini berasaskan PageRank ke data/{zh,zh-TW,ja,th}
./script/crawl.sh

# 3. Nyahduplikasi hesis semantik, galian perkataan baharu dwi-aliran, pementokan semula EM dan latih semula 6 model ke mcut_dict
./script/train_all.sh

# 4. Audit kamus OOV baharu dan perbandingan pementokan model lama/baru (tambah perkataan bising ke filter/zh.txt kemudian laksanakan semula)
cargo run --release --bin mcut_train -- \
  audit --base-dict "${TMPDIR:-/tmp}/mcut_corpus/base_zh_dict.tsv" \
  --lexicon "${TMPDIR:-/tmp}/mcut_corpus/lexicon_zh_em.tsv" \
  --social-mined "${TMPDIR:-/tmp}/mcut_corpus/mined_bsky_zh.tsv" \
  --model ~/i18n/rs/mcut_dict/zh/model.mcut

# 5. Kumpil kamus teks kepada kamus binari salinan sifar .mdict, atau lihat maklumat statistik model/kamus
cargo run --release --bin mcut_train -- pack-dict --dict custom_words.txt --out domain.mdict
cargo run --release --bin mcut_train -- inspect --model ~/i18n/rs/mcut_dict/zh/model.mcut
```

## Butiran Penilaian Prestasi

${ ./bench/detail.md }
