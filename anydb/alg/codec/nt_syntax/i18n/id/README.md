# nt_syntax

Saat memparse [NestedText](https://nestedtext.org), pemisahan pemotongan leksikal, validasi indentasi, dan pembangunan pohon nilai menjadi beberapa lintasan pemindaian akan menyebabkan banyak alokasi dan penyalinan di heap.

`nt_syntax` menyelesaikan validasi sintaks, parsing pohon nilai zero-copy, pemindaian streaming per baris, dan ekstraksi subset internasionalisasi dalam satu lintasan pemindaian.

Kunci dan nilai satu baris langsung meminjam potongan input.

Lapisan atas [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse), dan [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) semuanya berbasis lapisan sintaks ini.

## Penggunaan

Kode demonstrasi dapat dilihat di [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Perintah eksekusi: `cargo run -p nt_syntax --example parse`

```rust
//! Validasi dan parse NestedText, ekstrak pohon subset i18n dengan nomor baris

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("dokumen non-kosong");
  assert!(matches!(value, Value::Dict(_)));
  let dict = value.as_dict().unwrap();
  assert_eq!(dict[0].1.as_str(), Some("example.com"));
  assert_eq!(dict[2].1.as_list().unwrap().len(), 2);

  let entry_li = parse_tree(src)?;
  assert_eq!(entry_li[0].key, "host");
  assert_eq!(entry_li[2].key, "tag_li");
  Ok(())
}
```

## Antarmuka

### check

`pub fn check(src: &str) -> Result<()>`

Memvalidasi sintaks dalam satu lintasan, dan secara eksplisit menolak CR telanjang di dalam baris untuk mencegah pergeseran saat menulis kembali per baris.

Kesalahan sintaks diprioritaskan di atas pelaporan batasan subset; saat input tidak sesuai, tidak akan dilaporkan secara keliru sebagai batasan CR telanjang.

### validate

`pub fn validate(src: &str) -> Result<()>`

Hanya memvalidasi sintaks dokumen, tidak membangun kontainer, dan tidak menggabungkan string multi-baris.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Menganalisis dokumen menjadi `Value`; input berupa dokumen kosong atau hanya berisi komentar dan baris kosong mengembalikan `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Menganalisis pohon subset internasionalisasi, mengembalikan daftar `Entry` dengan nomor baris yang dimulai dari 1.

Mendukung kamus akar, kamus bersarang, string satu baris atau multi-baris, serta daftar string polos.

Penulisan yang melampaui subset (kamus non-akar di tingkat atas, koleksi inline, kunci multi-baris, nesting daftar, CR telanjang di dalam baris) akan menyelesaikan validasi sintaks terlebih dahulu.

Setelah itu, melaporkan `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Eksekusi `check` terlebih dahulu, kemudian memindai segmen nilai yang dapat diterjemahkan, mengembalikan rentang byte, indentasi, struktur baris, dan teks; nilai kosong tidak menghasilkan entri.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Menganalisis kumpulan inline satu baris `[...]` atau `{...}` menjadi `Value` dengan zero-copy.

### line_iter dan Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Menghasilkan `Line` secara streaming yang bukan kosong dan bukan komentar:

- `line_no`: nomor baris
- `start` / `end` / `after`: offset awal dan akhir baris saat ini serta offset byte awal baris berikutnya
- `depth` / `rest`: jumlah spasi indentasi dan teks setelah penghapusan indentasi

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Menyediakan metode `empty_str`, `as_str`, `as_list`, `as_dict`, dan `into_owned`.

### Entry dan Node

`Entry<'a>` merekam kunci kamus `key`, nomor baris `line_no`, dan node nilai `node`.

`Node<'a>` membedakan `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)`, dan `Dict(Vec<Entry<'a>>)`.

### Item dan Kind

`Item<'a>` menyimpan rentang byte `span`, jumlah spasi indentasi `indent`, struktur baris `kind`, dan teks `text`.

`Kind<'a>` membedakan `Block` (blok multi-baris `>`), `List` (item daftar `-`), dan `Dict(&'a str)` (label kamus dengan titik dua).

### render_inline, render_block dan push_indent

Primitif penulisan kembali:

- `render_inline(out, indent, tag, text)`: menulis label dan nilai satu baris; jika `text` mengandung perpindahan baris atau item daftar berbentuk `key: val`, dikonversi menjadi blok `>`
- `render_block(out, indent, text)`: menulis sebagai blok multi-baris `>`, menyatukan `\r\n` dan `\r` menjadi `\n`
- `push_indent(out, indent)`: menulis spasi indentasi awal secara massal

### SyntaxError dan Result

`SyntaxError` terbagi menjadi kesalahan sintaks `Line { line_no, msg }` dan batasan subset `Unsupported { line_no, msg }`.

Menyediakan metode `line`, `unsupported`, `is_unsupported`, dan `dup_key`.

`Result<T>` adalah alias dari `Result<T, SyntaxError>`.

## Semantik

- Mesin keadaan menyelesaikan klasifikasi baris, validasi indentasi, pemeriksaan kunci duplikat, dan pembangunan pohon dalam satu lintasan iterasi; `validate` menggunakan mesin keadaan yang sama tetapi tidak mengalokasikan kontainer
- Kunci dan nilai satu baris meminjam potongan input; string hanya dialokasikan saat menggabungkan blok `>` multi-baris
- Seluruh 148 kasus pada set pengujian resmi NestedText lulus; 66 kasus UTF-8 dibandingkan item demi item untuk teks dan nomor baris, sedangkan 2 kasus non-UTF-8 ditolak pada lapisan dekoding
- Batas kedalaman nesting maksimum 256; jika terlampaui, mengembalikan kesalahan tanpa menyebabkan stack overflow thread pemanggil
- Setelah baris kosong dan komentar dihapus, baris `>` bertetangga dengan indentasi yang sama digabungkan menjadi satu nilai; `span` dari `scan` mencakup seluruh blok multi-baris
- Dukungan diperluas untuk mapping inline daftar `- <key>: <value>` (kunci terbatas pada huruf ASCII, angka, dan `_`/`-`/`.`); `parse_tree` dan `scan` menolak penulisan ini
