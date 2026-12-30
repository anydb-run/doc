# lexf

Dalam carian teks penuh, pengguna mencari `cut` berharap padanan `cutting`, mencari `数据库` berharap padanan `數據庫`, mencari `1000.5` berharap padanan `1,000.50`.

`lexf` mengembangkan setiap perkataan hasil pembahagian kata menjadi beberapa bentuk carian: berikan bentuk asal ternormalkan dahulu, kemudian batang kata dan variasinya.

Pembinaan indeks dan carian menggunakan set aturan yang sama untuk pengembangan, kedua-dua hujung sejajar secara semula jadi, pemulihan dicapai merentasi konjugasi, tradisional/sederhana, dan format penulisan.

Semua aturan berasaskan algoritma dan jadual kod terbina dalam, tiada kamus atau model dimuatkan, tiada kebergantungan luaran, tiada `unsafe`.

Direka untuk digunakan bersama hasil pemecahan perkataan daripada `CutMode::Search` [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md), dan outputnya boleh ditulis terus ke dalam indeks teks penuh yang serasi dengan PostgreSQL.

## Penggunaan

```rust
//! Kembangkan perkataan carian menjadi bentuk ternormalkan dan batang kata

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Hujung indeks: setiap perkataan diberi bentuk asal, batang kata, dan variasi
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("pangkalan data", cfg), ["pangkalan data", "pangkalan data"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Hujung carian: carian awalan dan frasa tepat tidak mengekstrak batang kata
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Digabungkan dengan mcut: deteksi bahasa sekali untuk keseluruhan teks, semua perkataan menggunakan semula satu set penyangka
  let doc = "Die Häuser und der Wald";
  let cfg = LexConfig {
    lang: detect_lang(doc),
    ..cfg
  };
  assert_eq!(cfg.lang, LangHint::De);
  let mut scratch = Scratch::new();
  for tok in MCUT.cut(doc, CutMode::Search) {
    let mut form_li = Vec::new();
    expand_each(tok.text, cfg, &mut scratch, |form| form_li.push(form.to_owned()));
    println!("{} -> {form_li:?}", tok.text);
  }
}
```

```bash
cargo run -p lexf --example basic
```

Output:

```
Die -> ["die"]
Häuser -> ["häuser", "hauser", "haeuser", "haus"]
und -> ["und"]
der -> ["der"]
Wald -> ["wald"]
```

## Aturan Pengembangan

Semua perkataan terlebih dahulu dinormalkan secara umum: tukar ke huruf kecil, aksara lebar penuh ke lebar separuh, digit perpuluhan setiap skrip ke digit ASCII, seragamkan petik melengkung, pelbagai tanda sambung dan ruang, buang tanda diakritika gabungan.

Seterusnya, proses dibahagikan mengikut skrip yang muncul dalam perkataan:

| Skrip | Penormalan | Batang kata |
|---|---|---|
| Huruf Latin | Buang tanda diakritika (`café` → `cafe`); huruf berganda Jerman (`häuser` → `haeuser`); perkataan dua bahagian bertanda sambung digabungkan (`e-mail` → `email`) | Bahasa Inggeris guna Snowball Porter2 dengan pembalikan bentuk kata (`studies` → `study`); Jerman, Perancis, Sepanyol, Portugis, Itali, Belanda, Sweden, Turki guna aturan Snowball ringkas |
| Aksara Cina | Tradisional ke sederhana (jadual kod OpenCC) | Tiada |
| Kana Jepun | Katakana lebar separuh ke lebar penuh, katakana ke hiragana | Buang akhiran bentuk sopan dan kata aktif (`ます`, `ました`, dll.) |
| Hangul | Tiada | Buang partikel dan akhiran kata (`를`, `에서`, dll.) |
| Huruf Sirilik | `ё` → `е` | Snowball bahasa Rusia |
| Huruf Arab | Buang tanda vokal, seragamkan variasi alef, taa marbuta, dll. | Light10 penganggalan awalan dan akhiran |
| Huruf Yunani | Buang tona, `ς` → `σ` | Akhiran konjugasi biasa |

Perkataan nombor dan gabungan huruf-nombor ditangani secara berasingan:

- Nombor sahaja: buang koma pemisah ribu (hanya jika selepas koma semuanya berkumpulan tiga digit, `3,14` tidak terjejas), buang 0 di penghujung perpuluhan.
- Gabungan huruf-nombor (`gpt-4o`, `v1.2.0`): hanya penormalan, tidak mengekstrak batang kata.

Perkataan Latin bertanda sambung tidak diekstrak batang katanya.

## Antara Muka

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Kembangkan satu perkataan; setiap kali satu bentuk diperoleh, panggil `emit` sekali.

Urutan output tetap: bentuk asal ternormalkan dahulu, kemudian variasi ternormalkan, dan akhirnya batang kata.

Output telah dibuang duplikat, bentuk kosong tidak dikeluarkan, maksimum `cfg.max_form` bentuk.

Ruang kosong di hakhakhakhir awal dan akhir diabaikan; perkataan kosong tidak mengeluarkan apa-apa bentuk.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Versi ringkas `expand_each`, hasil dikumpulkan sebagai `Vec<String>`.

Setiap panggilan akan mewujudkan penyangka baharu; untuk pemprosesan batch, gunakan `expand_each`.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: isyarat bahasa, lalai `LangHint::Auto`. Aksara Cina, kana, Hangul, dll. ditentukan oleh skrip itu sendiri; medan ini terutamanya mempengaruhi aturan batang kata bahasa mana yang dipilih untuk perkataan huruf Latin.
- `max_form`: bilangan maksimum bentuk yang dikeluarkan per perkataan, lalai `DEFAULT_MAX_FORM` (6). Jika 0, tiada output.
- `mode`: kedalaman pengembangan, lalai `Mode::NormAndStem`.

Apabila `lang` ialah `Auto`, perkataan huruf Latin dinilai bahasa secara per-perkataan mengikut tanda diakritika sendiri; jika tiada tanda diakritika, ditangani sebagai bahasa Inggeris.

Apabila `lang` ditetapkan sebagai bahasa bukan Latin seperti Cina atau Jepun, perkataan huruf Latin di dalamnya ditangani sebagai bahasa Inggeris.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: hanya penormalan. Digunakan untuk carian awalan (seperti `'cutin':*`) dan frasa tepat, untuk mengelakkan batang kata mengubah awalan.
- `NormAndStem`: penormalan ditambah batang kata, digunakan untuk pembinaan indeks dan carian biasa.

### Scratch

```rust
pub struct Scratch
```

Penyangka kerja boleh digunakan semula.

Dalam gelungan, hantar `Scratch` yang sama berulang kali; apabila memproses setiap perkataan, tiada lagi peruntukan memori tumpuan.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Isyarat bahasa.

`LangHint::from_code` menerima kod ISO atau nama konfigurasi carian teks penuh PostgreSQL, tidak mengira huruf besar/kecil, seperti `"de"`, `"German"`; jika tidak dapat dikenal pasti, kembalikan `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Deteksi bahasa utama satu segmen teks; sesuai dikedeteksi sekali untuk keseluruhan dokumen, kemudian masukkan hasilnya ke `LexConfig::lang`.

Skrip bukan Latin dikira mengikut blok Unicode yang dimiliki setiap aksara; ambil yang paling banyak. Apabila peratusan kana mencukupi, aksara Cina dalam segmen yang sama dikira sebagai Jepun.

Skrip Latin menggunakan tanda diakritika khas bahasa dan kata berfungsi unik setiap bahasa dalam senarai kata henti Snowball untuk penskoran.

Jika tidak mengandungi huruf skrip yang disokong, kembalikan `LangHint::Other`; jika skrip Latin tidak dapat dibezakan, kembalikan `LangHint::En`.
