# lexf

Dalam pencarian teks penuh, pengguna mencari `cut` mengharapkan hasil mengena ke `cutting`, mencari `数据库` mengharapkan hasil mengena ke `數據庫`, mencari `1000.5` mengharapkan hasil mengena ke `1,000.50`.

`lexf` memperluas setiap kata hasil pemisahan kata menjadi beberapa bentuk pencarian: pertama memberikan bentuk dasar ternormalisasi, kemudian akar kata dan varian.

Pembuatan indeks dan kueri menggunakan aturan yang sama untuk memperluas, kedua ujung selaras secara alami, mampu memuat hasil lintas fleksion, lintas tradisional-sederhana, dan lintas format penulisan.

Semua aturan berdasarkan algoritma dan tabel kode bawaan, tidak memuat kamus atau model, tanpa dependensi eksternal, tidak mengandung `unsafe`.

Secara desain, hasil segmentasi kata dari `CutMode::Search` [mcut](https://atomgit.com/anydb/alg-text/blob/main/mcut/README.md) dapat digunakan, dan output-nya dapat langsung ditulis ke dalam indeks teks lengkap yang kompatibel dengan PostgreSQL.

## Penggunaan

```rust
//! Memperluas kata pencarian menjadi bentuk ternormalisasi dan akar kata

use lexf::{LangHint, LexConfig, Mode, Scratch, detect_lang, expand, expand_each};
use mcut::{Cut, CutMode, MCUT};

fn main() {
  // Sisi indeks: setiap kata memberikan bentuk dasar serta akar kata dan varian
  let cfg = LexConfig::default();
  assert_eq!(expand("Cuting", cfg), ["cuting", "cut", "cute"]);
  assert_eq!(expand("basis data", cfg), ["basis data", "basis data"]);
  assert_eq!(expand("1,000.50", cfg), ["1,000.50", "1000.50", "1000.5"]);

  // Sisi kueri: kueri prefiks dan frasa eksak tidak mengekstrak akar kata
  let norm = LexConfig {
    mode: Mode::Norm,
    ..cfg
  };
  assert_eq!(expand("Cuting", norm), ["cuting"]);

  // Bekerja sama dengan mcut: deteksi bahasa sekali untuk seluruh teks, semua kata menggunakan ulang kelompok buffer yang sama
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

## Aturan Pelebaran

Semua kata terlebih dahulu dinormalisasi secara umum: dikonversi ke huruf kecil, karakter full-width dikonversi ke half-width, angka desimal dari berbagai skrip dikonversi ke angka ASCII, kutip miring, berbagai jenis tanda hubung dan spasi disatukan, dihilangkan simbol tambahan yang dikomposisi.

Kemudian diproses berdasarkan skrip yang muncul dalam kata:

| Skrip | Normalisasi | Akar kata |
|---|---|---|
| Huruf Latin | Hapus diaksritis (`café` → `cafe`); huruf kembar Jerman (`häuser` → `haeuser`); gabungkan kata dua bagian dengan tanda hubung (`e-mail` → `email`) | Inggris menggunakan Snowball Porter2 plus restorasi bentuk kata (`studies` → `study`); Jerman, Prancis, Spanyol, Portugis, Italia, Belanda, Swedia, Turki menggunakan aturan Snowball yang disederhanakan |
| Huruf Han | Konversi dari tradisional ke sederhana (tabel kode OpenCC) | Tidak ada |
| Kana Jepang | Katakana half-width dikonversi ke full-width, katakana dikonversi ke hiragana | Hapus akhiran bentuk hormat dan konjugasi (`ます`, `ました`, dll.) |
| Hangul | Tidak ada | Hapus partikel dan akhiran kata (`를`, `에서`, dll.) |
| Huruf Cyrillic | `ё` → `е` | Snowball Rusia |
| Huruf Arab | Hapus tanda vokal, satukan varian alef, taa marbuta, dll. | Light10 pelepasan prefiks dan sufiks |
| Huruf Yunani | Hapus tanda aksen, `ς` → `σ` | Sufiks fleksion umum |

Kata yang terdiri dari angka dan alfan

- Angka murni: hapus koma pemisah ribuan (hanya jika setelah koma berupa kelompok tiga digit, `3,14` tidak terpengaruh), hapus 0 di belakang desimal.
- Campuran alfanumerik (`gpt-4o`, `v1.2.0`): hanya dinormalisasi, tidak mengekstrak akar kata.

Kata Latin dengan tanda hubung tidak diekstrak akar katanya.

## Antarmuka

### expand_each

```rust
pub fn expand_each(token: &str, cfg: LexConfig, scratch: &mut Scratch, emit: impl FnMut(&str))
```

Memperluas satu kata, setiap kali memperoleh sebuah bentuk, panggil `emit` sekali.

Urutan output tetap: bentuk dasar ternormalisasi di depan, kemudian varian ternormalisasi, terakhir akar kata.

Output telah deduplikasi, bentuk kosong tidak dikeluarkan, maksimal `cfg.max_form` bentuk.

Spasi di awal dan akhir diabaikan, kata spasi tidak mengeluarkan bentuk apa pun.

### expand

```rust
pub fn expand(token: &str, cfg: LexConfig) -> Vec<String>
```

Versi praktis dari `expand_each`, hasil dikumpulkan sebagai `Vec<String>`.

Setiap panggilan membuat buffer baru; gunakan `expand_each` untuk pemrosesan massal.

### LexConfig

```rust
pub struct LexConfig {
  pub lang: LangHint,
  pub max_form: usize,
  pub mode: Mode,
}
```

- `lang`: petanda bahasa, default `LangHint::Auto`. Huruf Han, kana, Hangul, dsb. cara pemrosesannya ditentukan oleh skrip itu sendiri; field ini terutama memengaruhi aturan akar kata bahasa mana yang dipakai untuk kata berhuruf Latin.
- `max_form`: jumlah maksimal bentuk yang dikeluarkan per kata, default `DEFAULT_MAX_FORM` (6). Jika 0, tidak ada output.
- `mode`: kedalaman pelebaran, default `Mode::NormAndStem`.

Ketika `lang` adalah `Auto`, kata berhuruf Latin ditentukan bahasanya per kata berdasarkan diaksritisnya; tanpa diaksritis, diproses sebagai bahasa Inggris.

Ketika `lang` ditetapkan sebagai bahasa non-Latin seperti Mandarin, Jepang, dsb., kata berhuruf Latin di dalamnya diproses sebagai bahasa Inggris.

### Mode

```rust
pub enum Mode {
  Norm,
  NormAndStem,
}
```

- `Norm`: hanya normalisasi. Dipakai untuk kueri prefiks (mis. `'cutin':*`) dan frasa eksak, agar akar kata tidak mengubah prefiks.
- `NormAndStem`: normalisasi plus akar kata, digunakan untuk pembuatan indeks dan kueri biasa.

### Scratch

```rust
pub struct Scratch
```

Buffer kerja yang dapat digunakan ulang.

Di dalam perulangan, berikan `Scratch` yang sama secara berulang sehingga memproses setiap kata tidak lagi mengalokasikan memori heap.

### LangHint

```rust
pub enum LangHint {
  Auto, En, De, Fr, Es, Pt, It, Nl, Sv, Tr, Zh, Ja, Ko, Ru, Ar, El, Other,
}
```

Petanda bahasa.

`LangHint::from_code` menerima kode ISO atau nama konfigurasi pencarian teks penuh PostgreSQL, tanpa membedakan huruf besar/kecil, mis. `"de"`, `"German"`; jika tidak dapat dikenali, mengembalikan `None`.

### detect_lang

```rust
pub fn detect_lang(text: &str) -> LangHint
```

Mendeteksi bahasa utama sebuah teks; cocok untuk mendeteksi sekali pada seluruh dokumen, lalu masukkan hasilnya ke `LexConfig::lang`.

Skrip non-Latin dihitung berdasarkan blok Unicode tempat karakter berada, ambil yang terbanyak. Jika proporsi kana sudah memadai, huruf Han dalam paragraf yang sama dihitung sebagai Jepang.

Skrip Latin diberi skor dengan menggabungkan diaksritis khas tiap bahasa dan kata fungsi unik tiap bahasa dalam daftar kata henti Snowball.

Jika tidak mengandung huruf dari skrip yang didukung, kembalikan `LangHint::Other`; jika skrip Latin tidak dapat dibedakan, kembalikan `LangHint::En`.
