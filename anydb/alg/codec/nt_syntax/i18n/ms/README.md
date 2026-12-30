# nt_syntax

Apabila memparse [NestedText](https://nestedtext.org), pemisahan tokenisasi leksikal, pengesahan indentasi dan pembinaan pepenjuru nilai menjadi beberapa laluan imbasan akan menyebabkan penugasan tumpukan dan salinan berbilang kali.

`nt_syntax` melengkapkan pengesahan sintaks, penapisan pepenjuru nilai salinan sifar, pengimbasan aliran pada peringkat baris dan pengekstrakan subset antarabangsa dalam satu laluan imbasan.

Kunci dan nilai baris tunggal secara langsung meminjam kepingan input.

Lapisan atas [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt), [`i18n_nt_parse`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_nt_parse) dan [`i18n_fmt_nt`](https://atomgit.com/i18n-site/i18n.site/tree/main/i18n_fmt_nt) semuanya berasaskan lapisan sintaks ini.

## Penggunaan

Kod demonstrasi boleh dilihat dalam [`parse.rs`](https://atomgit.com/anydb/alg-codec/blob/main/nt_syntax/examples/parse.rs).

Perintah laksanakan: `cargo run -p nt_syntax --example parse`

```rust
//! Sahkan dan tapis NestedText, ekstrak pepenjuru subset i18n dengan nombor baris

use nt_syntax::{Value, check, parse, parse_tree};

fn main() -> Result<(), nt_syntax::SyntaxError> {
  let src = "host: example.com\nport: 8080\ntag_li:\n  - alpha\n  - beta\n";

  check(src)?;
  let value = parse(src)?.expect("dokumen tidak kosong");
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

## Antara muka

### check

`pub fn check(src: &str) -> Result<()>`

Pengesahan sintaks dalam laluan tunggal, tambahan pula menolak CR telanjang dalam baris untuk mengelak ketidakselarasan penulisan semula berorientasikan baris.

Ralat sintaks diberi keutamaan berbanding ralat sekatan subset; input yang tidak mematuhi spesifikasi tidak akan disalah laporkan sebagai sekatan CR telanjang.

### validate

`pub fn validate(src: &str) -> Result<()>`

Hanya mengesahkan sintaks dokumen, tidak membina pemegang, dan tidak menggabungkan rentauan berbilang baris.

### parse

`pub fn parse(src: &str) -> Result<Option<Value<'_>>>`

Tapis dokumen menjadi `Value`; input dokumen kosong atau hanya mengandungi nota dan baris kosong akan mengembalikan `None`.

### parse_tree

`pub fn parse_tree(src: &str) -> Result<Vec<Entry<'_>>>`

Tapis pepenjuru subset antarabangsa, mengembalikan senarai `Entry` dengan nombor baris bermula dari 1.

Menyokong kamus akar, kamus bersarang, rentauan satu baris atau berbilang baris serta senarai rentauan tulen.

Penulisan yang melangkaui subset (non-kamus tahap teratas, koleksi dalaman baris, kunci berbilang baris, penyarang senarai, CR telanjang dalam baris) akan terlebih dahulu menamatkan pengesahan sintaks.

Kemudian melaporkan `SyntaxError::Unsupported`.

### scan

`pub fn scan(src: &str) -> Result<Vec<Item<'_>>>`

Laksanakan `check` terlebih dahulu, kemudian imbas segmen nilai yang boleh diterjemahkan, mengembalikan julat bait, indentasi, struktur baris dan teks; nilai kosong tidak menghasilkan entri.

### parse_inline

`pub fn parse_inline(input: &str, line_no: u32) -> Result<Value<'_>>`

Tapis koleksi dalaman baris `[...]` atau `{...}` satu baris secara salinan sifar menjadi `Value`.

### line_iter dan Line

`pub fn line_iter(src: &str) -> impl Iterator<Item = Line<'_>>`

Menghasilkan `Line` yang tidak kosong dan bukan nota secara aliran:

- `line_no`: nombor baris
- `start` / `end` / `after`: pepat awal dan akhir baris semasa serta pepat bait permulaan baris seterusnya
- `depth` / `rest`: bilangan ruang indentasi dan kandungan tanpa indentasi

### Value

```rust
pub enum Value<'a> {
  Str(Cow<'a, str>),
  List(Vec<Value<'a>>),
  Dict(Vec<(Cow<'a, str>, Value<'a>)>),
}
```

Menyediakan kaedah `empty_str`, `as_str`, `as_list`, `as_dict` dan `into_owned`.

### Entry dan Node

`Entry<'a>` merekodkan kunci kamus `key`, nombor baris `line_no` dan nod nilai `node`.

`Node<'a>` membezakan `Str(Cow<'a, str>)`, `List(Vec<(u32, Cow<'a, str>)>)` dan `Dict(Vec<Entry<'a>>)`.

### Item dan Kind

`Item<'a>` menyimpan julat bait `span`, bilangan ruang indentasi `indent`, struktur baris `kind` dan teks `text`.

`Kind<'a>` membezakan `Block` (blok berbilang baris `>`), `List` (item senarai `-`) dan `Dict(&'a str)` (label kamus dengan tanda dua noktah).

### render_inline, render_block dan push_indent

Primitive penulisan semula:

- `render_inline(out, indent, tag, text)`: menulis label dan nilai satu baris; jika `text` mengandungi tukar baris atau item senarai berbentuk `key: val`, tukar kepada blok `>`
- `render_block(out, indent, text)`: menulis sebagai blok berbilang baris `>`, menyelaraskan `\r\n` dan `\r` kepada `\n`
- `push_indent(out, indent)`: menulis ruang indentasi pendahuluan secara pukal

### SyntaxError dan Result

`SyntaxError` dibahagikan kepada ralat sintaks `Line { line_no, msg }` dan sekatan subset `Unsupported { line_no, msg }`.

Menyediakan kaedah `line`, `unsupported`, `is_unsupported` dan `dup_key`.

`Result<T>` ialah alias bagi `Result<T, SyntaxError>`.

## Semantik

- Mesin keadaan melengkapkan pengelasan baris, pengesahan indentasi, pemeriksaan kunci berulang dan pembinaan pepenjuru dalam satu laluan; `validate` menggunakan mesin keadaan yang sama tetapi tidak menugaskan pemegang
- Kunci dan nilai satu baris meminjam kepingan input; penugasan rentauan hanya berlaku apabila menggabungkan blok berbilang baris `>`
- Kesemua 148 kes dalam set ujian rasmi NestedText lulus; 66 kes UTF-8 dibanding berbanding item demi item untuk teks dan nombor baris, manakala 2 kes bukan UTF-8 ditolak pada lapisan penyahkodan
- Had kedalaman penyarang ialah 256; jika dilangkaui akan mengembalikan ralat dan tidak akan melimpahi tumpukan benang pemanggil
- Selepas membuang baris kosong dan nota, baris `>` bersebelahan dengan indentasi yang sama digabungkan menjadi satu nilai; `span` bagi `scan` meliputi keseluruhan blok berbilang baris
- Sokongan kembang untuk pemetaan dalaman senarai `- <key>: <value>` (kunci had pada huruf ASCII, angka dan `_`/`-`/`.`); `parse_tree` dan `scan` menolak penulisan ini
