# Pencocokan Wildcard Byte

Mencocokkan secara langsung sebarang rangkaian byte, termasuk byte nol dan UTF-8 yang tidak valid, tanpa perlu mendekode karakter. Cocok untuk penyaringan kunci, aturan host, dan pengecekan `LIKE` pada SQL. Pencocokan mencakup seluruh input dan tidak mengalokasikan memori sama sekali.

## Wildcard Byte

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` peka terhadap huruf besar-kecil. `*` mencocokkan panjang berapa pun, `?` mencocokkan satu byte. `[a-z]` dan `[z-a]` menyatakan rentang yang sama, `^` di awal menyangkal himpunan. Backslash meng-escape byte berikutnya; kurung siku kiri yang tidak tertutup dicocokkan sebagai literal.

## LIKE pada SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % mencocokkan sejumlah karakter berapa pun, _ mencocokkan satu karakter, bukan satu byte.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Hanya melakukan folding huruf besar-kecil untuk huruf Latin.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // ESCAPE '%' mengubah tanda persen yang mengikutinya menjadi literal.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Pola tidak boleh diakhiri karakter escape.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: peka terhadap huruf besar-kecil, secara default menggunakan backslash untuk escape.
- `like_match_ci`: tidak peka terhadap huruf besar-kecil untuk huruf Latin, secara default menggunakan backslash untuk escape.
- `like_match_with`: karakter escape dapat disesuaikan, berikan `None` untuk menonaktifkan escape, gunakan `Fold::Ascii` untuk folding huruf Latin.

`_` dihitung berdasarkan kode titik Unicode; satu karakter Mandarin atau satu emoji masing-masing dihitung sebagai satu `_`. Escape diperiksa sebelum wildcard, sehingga `ESCAPE '%'` dapat mencocokkan tanda persen literal. Jika memerlukan folding huruf besar-kecil Unicode secara lengkap, ubah kedua sisi menjadi huruf kecil terlebih dahulu, lalu gunakan `like_match`.

## Pertimbangan

`LIKE` hanya menyimpan posisi mundur untuk `%` terakhir, proses mundur hanya bergerak ke belakang. Saat pola tetap, waktu yang dibutuhkan meningkat secara linear seiring panjang teks, batas terburuk tidak melebihi panjang teks dikali panjang pola. Literal di awal dibandingkan sekali menggunakan slice, literal berurutan yang peka terhadap huruf besar-kecil setelah `%` dicari posisinya sekali menggunakan pencarian karakter.

Wildcard byte juga hanya mencatat posisi wildcard berpanjang variabel yang terakhir, tetapi proses mundur dapat menyebabkan perbandingan ulang pada akhir pola; pola yang panjang dan input berulang akan menambah waktu pemrosesan.

Keduanya ditujukan untuk pola dan teks pendek. Jika pola yang sama perlu dicocokkan berulang kali pada teks yang sangat panjang, sebaiknya gunakan indeks terbalik atau ekspresi reguler yang telah dikompilasi sebelumnya.
