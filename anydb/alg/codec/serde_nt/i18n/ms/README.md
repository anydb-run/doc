# serde_nt

[NestedText](https://nestedtext.org) direksi untuk fail konfigurasi dan teks penyuntingan manual.

Semasa berintegrasi dengan ekosistem [serde](https://serde.rs), pembinaan pohon intermediat sebelum penukaran menambah beban alokasi heap dan salinan.

`serde_nt` menyediakan nyahjujukan dan jujukan strim berdasarkan [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

Deserialisasi menyokong pinjam bebas salinan `&str` dan `Cow<str>`; nilai daun dipetakan sebagai ayat ke nombor, bulean, aksara, dan enum.

## Penggunaan

Kod demonstrasi boleh didapati di [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Perintah laksanakan: `cargo run -p serde_nt --example conf`

```rust
//! Deserikan NestedText ke struktur, kemudian sirikan semula kepada teks

use serde::{Deserialize, Serialize};

#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Conf {
  host: String,
  port: u16,
  debug: bool,
  tag_li: Vec<String>,
}

fn main() -> serde_nt::Result<()> {
  let text = "host: example.com\nport: 8080\ndebug: no\ntag_li:\n  - alpha\n  - beta\n";
  let conf: Conf = serde_nt::from_str(text)?;
  assert_eq!(conf.port, 8080);

  let out = serde_nt::to_string(&conf)?;
  assert_eq!(serde_nt::from_str::<Conf>(&out)?, conf);
  Ok(())
}
```

## Antara muka

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Deserikan teks NestedText ke `T` secara strim satu laluan tanpa membina pohon intermediat; boleh terus meminjam `&str` atau `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserikan dari pohon nilai `nt_syntax::Value` yang telah di analisis kepada `T`.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Sirikan ke teks NestedText secara strim satu laluan tanpa mengalokasikan pohon `Value` intermediat; output diakhiri dengan tanda baris baru.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Sirikan `T` kepada `nt_syntax::Value<'static>` yang memiliki pemilikan penuh.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Tulis semula pohon nilai `nt_syntax::Value` kepada teks; peraturan susun atur sama dengan `to_string`.

### Error dan Result

`Error` mengandungi `Syntax(nt_syntax::SyntaxError)` dan `Msg(String)`, menyediakan `Error::msg` untuk membina ralat semantik.

`Result<T>` ialah alias bagi `Result<T, Error>`.

## Pemetaan jenis

- Ayat dipetakan apa adanya; nombor, bulean (`true`/`yes` dan `false`/`no`, tidak peka huruf besar/kecil), `char` dan jenis `FromStr` di analisis sebagai ayat
- `Option<T>`: nilai kosong dipetakan ke `None`, nilai bukan kosong dipetakan ke `Some`
- Senarai, tuple, pemetaan dan struktur sepadan dengan senarai dan kamus NestedText
- Enum sepadan dengan ayat atau kamus satu kunci, menyokong varian unit dan varian berdata
- Menyokong `#[serde(untagged)]` dan `#[serde(borrow)]`; deserialisasi pinjaman bebas salinan

## Peraturan penulisan balik

- Penjajaran tetap 2 ruang; ayat yang mengandungi baris baru atau ruang hujung ditulis sebagai blok berbilang baris `>`
- Kunci yang tidak boleh ditulis dalam satu baris (mengandungi `: `, ruang hujung, baris baru, atau bermula dengan penanda awal sintaks) ditukar menjadi kunci berbilang baris `: `
- Senarai kosong ditulis `[]`, kamus kosong ditulis `{}`, ayat kosong ditulis `key:`
- `\r\n` dan `\r` telanjang diseragamkan kepada `\n`

## Ralat

NestedText tidak mempunyai kekangan skema; ralat sintaks dilaporkan mengikut baris.

Perkataan ralat sepadan secara tepat dengan implementasi rasmi, contohnya `invalid indentation.`, `duplicate key: name.`, `expected ':', found '}'.`.

Ketidakpadanan jenis dalam `from_str` dan `from_value` diklasifikasikan sebagai `Error::Msg`, tanpa nombor baris.

## Prestasi

Ujian sebenar [`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench): 200 kamus bersarang, `aarch64`, `--profile bench`, masa setiap operasi dan bilangan peruntukan timbunan.

| Operasi                       | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Bilangan pengagihan |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Pengesahan sintaks            | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849         |
| Analisis ke pokok nilai       | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849       |
| Pendedekan semula (pemilikan) | 130 µs                   | 379 µs                                       | 2,438 vs 17,682     |
| Pendedekan semula (pinjaman)  | 101 µs                   | 379 µs                                       | 638 vs 17,682       |
| Penyasakan                    | 40 µs                    | 289 µs                                       | 2 vs 10,415         |

## Had

- Tidak menyokong susunan bait; NestedText tiada jenis binari
- Kunci kamus mesti disarikan sebagai ayat; menggunakan senarai atau kamus sebagai kunci akan menyebabkan ralat

Uji konsistensi meliputi 148 kes daripada set ujian rasmi; dokumen sah kekal dengan pohon nilai tidak berubah selepas ditulis semula dan di analisis semula.

Perbandingan perkataan ralat dan nombor baris secara tepat terdapat dalam ujian `nt_syntax`.
