# serde_nt

[NestedText](https://nestedtext.org) ditujukan untuk berkas konfigurasi dan teks yang diedit secara manual.

Saat terhubung dengan ekosistem [serde](https://serde.rs), membangun pohon perantara terlebih dahulu lalu mengonversi akan menambah overhead alokasi heap dan penyalinan.

`serde_nt` menyediakan deserialisasi dan serialisasi berbasis aliran berdasarkan [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax).

Deserialisasi mendukung peminjaman zero-copy `&str` dan `Cow<str>`, nilai daun dipetakan sebagai string ke angka, boolean, karakter, dan enum.

## Penggunaan

Kode contoh dapat dilihat di [`conf.rs`](https://atomgit.com/anydb/alg-codec/blob/main/serde_nt/examples/conf.rs).

Perintah menjalankan: `cargo run -p serde_nt --example conf`

```rust
//! Deserialisasi NestedText menjadi struct, lalu serialisasi kembali ke teks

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

## Antarmuka

### from_str

`pub fn from_str<'de, T: Deserialize<'de>>(text: &'de str) -> Result<T>`

Deserialisasi teks NestedText secara streaming satu lintasan menjadi `T`, tanpa membangun pohon perantara, dapat langsung meminjam `&str` atau `Cow<'_, str>`.

### from_value

`pub fn from_value<'de, T: Deserialize<'de>>(value: &'de Value<'de>) -> Result<T>`

Deserialisasi menjadi `T` dari pohon nilai `nt_syntax::Value` yang telah diurai.

### to_string

`pub fn to_string<T: Serialize + ?Sized>(value: &T) -> Result<String>`

Serialisasi streaming satu lintasan menjadi teks NestedText, tanpa mengalokasikan pohon `Value` perantara, keluaran diakhiri dengan baris baru.

### to_value

`pub fn to_value<T: Serialize + ?Sized>(value: &T) -> Result<Value<'static>>`

Serialisasi `T` menjadi `nt_syntax::Value<'static>` yang memiliki kepemilikan.

### dumps

`pub fn dumps(value: &Value<'_>) -> String`

Menuliskan kembali pohon nilai `nt_syntax::Value` ke teks, aturan tata letak sama dengan `to_string`.

### Error dan Result

`Error` berisi `Syntax(nt_syntax::SyntaxError)` dan `Msg(String)`, menyediakan `Error::msg` untuk membangun kesalahan semantik.

`Result<T>` adalah alias dari `Result<T, Error>`.

## Pemetaan tipe

- String dipetakan apa adanya; angka, boolean (`true`/`yes` dan `false`/`no`, tidak peka huruf besar-kecil), `char` serta tipe `FromStr` diurai sebagai string
- `Option<T>`: nilai kosong dipetakan ke `None`, nilai tidak kosong dipetakan ke `Some`
- Daftar, tuple, peta, dan struct dipetakan ke daftar dan kamus NestedText
- Enum dipetakan ke string atau kamus satu kunci, mendukung varian unit dan varian dengan data
- Mendukung `#[serde(untagged)]` dan `#[serde(borrow)]`; deserialisasi peminjaman zero-copy

## Aturan penulisan balik

- Indentasi tetap 2 spasi; string yang mengandung baris baru atau spasi di awal/akhir ditulis sebagai blok multi-baris `>`
- Kunci yang tidak dapat ditulis dalam satu baris (mengandung `: `, spasi di awal/akhir, baris baru, atau diawali pemandu sintaks) ditulis ulang sebagai kunci multi-baris `: `
- Daftar kosong ditulis `[]`, kamus kosong ditulis `{}`, string kosong ditulis sebagai `key:`
- `\r\n` dan `\r` tunggal secara seragam ditulis sebagai `\n`

## Kesalahan

NestedText tidak memiliki batasan skema, kesalahan sintaksis dilaporkan per baris.

Teks pesan identik kata per kata dengan implementasi resmi, seperti `invalid indentation.`, `duplicate key: name.`, `expected ‘:’, found ‘}’.`.

Ketidakcocokan tipe pada `from_str` dan `from_value` dikategorikan sebagai `Error::Msg`, tanpa nomor baris.

## Performa

[`nt_bench`](https://atomgit.com/anydb/alg-codec/tree/main/nt_bench) pengujian langsung: 200 kamus bersarang, `aarch64`, `--profile bench`, waktu per operasi dan jumlah alokasi heap.

| Operasi                   | `serde_nt` / `nt_syntax` | [`nested-text`](https://docs.rs/nested-text) | Jumlah alokasi  |
| ---------------- | ------------------------ | -------------------------------------------- | --------------- |
| Validasi sintaks          | 78 µs（`validate`）      | 317 µs（`loads`）                            | 5 vs 13,849     |
| Parse ke pohon nilai      | 92 µs（`parse`）         | 317 µs（`loads`）                            | 812 vs 13,849   |
| Deserialisasi（bermilik） | 130 µs                   | 379 µs                                       | 2,438 vs 17,682 |
| Deserialisasi（dipinjam） | 101 µs                   | 379 µs                                       | 638 vs 17,682   |
| Serialisasi               | 40 µs                    | 289 µs                                       | 2 vs 10,415     |

## Batasan

- Tidak mendukung larik byte, NestedText tidak memiliki tipe biner
- Kunci kamus harus diserialisasi menjadi string, menggunakan daftar atau kamus sebagai kunci akan menghasilkan kesalahan

Uji konsistensi mencakup 148 kasus uji dari kumpulan uji resmi, dokumen yang valid tetap mempertahankan pohon nilai yang sama setelah ditulis kembali lalu diurai ulang.

Perbandingan kata per kata teks pesan kesalahan dan nomor baris lihat pengujian `nt_syntax`.
