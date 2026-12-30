# Padanan wildcard bait

Padanan langsung bagi sebarang rentetan bait, termasuk bait sifar dan UTF-8 yang tidak sah, tanpa memerlukan penyahkodan aksara. Sesuai untuk penapisan kunci, peraturan hos dan penilaian `LIKE` dalam SQL. Padanan meliputi keseluruhan input tanpa memperuntukkan memori sepanjang proses.

## Wildcard bait

```rust
use byte_wild::glob_match;

fn main() {
  assert!(glob_match(b"user:[a-z]*", b"user:a\xff"));
}
```

`glob_match` adalah peka huruf besar/kecil. `*` memadankan sebarang panjang, manakala `?` memadankan satu bait. `[a-z]` dan `[z-a]` mewakili julat yang sama, manakala `^` di permulaan menafikan set tersebut. Tanda backslash mengasingkan bait berikutnya; kurungan siku kiri yang tidak ditutup akan dipadankan sebagai aksara literal.

## LIKE dalam SQL

```rust
use byte_wild::{Fold, LikeErr, like_match, like_match_ci, like_match_with};

fn main() {
  // % memadankan sebarang bilangan aksara, manakala `_` memadankan satu aksara, bukan satu bait.
  assert!(like_match("ab%cd", "ab--cd").unwrap());
  assert!(like_match("_", "中").unwrap());
  // Hanya melipat huruf besar/kecil untuk huruf Latin.
  assert!(like_match_ci("local%", "LOCALHOST").unwrap());
  // `ESCAPE '%'` menukar tanda peratusan yang mengikutinya kepada aksara literal.
  assert!(like_match_with("100%%x", "100%x", Some('%'), Fold::None).unwrap());
  // Corak tidak boleh berakhir dengan aksara pengasingan.
  assert_eq!(
    like_match("abc\\", "abc"),
    Err(LikeErr::DanglingEscape)
  );
}
```

- `like_match`: Peka huruf besar/kecil, dan menggunakan tanda backslash sebagai aksara pengasingan secara lalai.
- `like_match_ci`: Tidak peka huruf besar/kecil untuk huruf Latin, dan menggunakan tanda backslash sebagai aksara pengasingan secara lalai.
- `like_match_with`: Melambangkan aksara pengasingan secara sendiri; hantar `None` untuk mematikan pengasingan, atau gunakan `Fold::Ascii` untuk melipat huruf Latin.

`_` dikira berdasarkan kod titik Unicode; satu aksara Cina atau satu emoji masing-masing mengambil satu `_`. Pemeriksaan pengasingan dilakukan sebelum wildcard, jadi `ESCAPE '%'` boleh memadankan tanda peratusan literal. Untuk pelipatan huruf besar/kecil Unicode yang lengkap, tukar kedua-dua belah kepada huruf kecil dahulu, kemudian gunakan `like_match`.

## Pertimbangan

`LIKE` hanya menyimpan kedudukan undur untuk `%` yang terakhir, dan unduran hanya bergerak ke hadapan. Apabila corak tetap, masa yang diambil meningkat secara linear mengikut panjang teks, dan dalam kes terburuk tidak melebihi hasil darab panjang teks dengan panjang corak. Literal di permulaan dibandingkan sekali menggunakan hirisan, manakala literal berterusan yang peka huruf besar/kecil selepas `%` dicari kedudukannya sekali menggunakan carian aksara.

Wildcard bait juga hanya merekodkan kedudukan wildcard panjang berubah yang terakhir, tetapi unduran mungkin menyebabkan perbandingan berulang bagi akhiran corak; corak yang panjang dan input yang berulang akan meningkatkan masa yang diambil.

Kedua-dua kaedah ini sesuai untuk corak dan teks yang pendek. Apabila corak yang sama perlu dipadankan berulang kali pada teks yang sangat panjang, gunakan indeks terbalik atau ekspresi nalar yang telah dipra-kompil sebagai ganti.
