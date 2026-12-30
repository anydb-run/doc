# nt_bench

Saat mengevaluasi parser dan pustaka serialisasi, hanya mengukur waktu eksekusi tidak dapat merefleksikan tekanan memori akibat alokasi heap.

`nt_bench` menyediakan acuan perbandingan untuk [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) dan [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Menggunakan [`nested-text`](https://docs.rs/nested-text) sebagai baseline, secara bersamaan mengukur rata-rata waktu eksekusi dan jumlah alokasi heap per operasi.

Sebelum benchmark selesai, memvalidasi silang hasil deserialisasi dan serialisasi round-trip untuk memastikan konsistensi semantik antara kedua pihak yang dibandingkan.

## Penggunaan

```bash
cargo run --profile bench -p nt_bench
```

Sampel dibuat di memori: 200 kamus bersarang, masing-masing berisi dua string, satu list tiga elemen, dan satu kamus sub dua kunci (dengan `desc` sebagai nilai multi-baris tiga baris).

Setiap operasi terlebih dahulu di-warm-up 10 kali, lalu diukur selama 200 putaran, menampilkan rata-rata waktu eksekusi dan jumlah alokasi per operasi.

## Perbandingan Kinerja

Uji aktual pada `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operasi                        | Implementasi saat ini          | [`nested-text`](https://docs.rs/nested-text) | Jumlah alokasi  |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Validasi sintaksis             | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849     |
| Penguraian menjadi pohon nilai | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849   |
| Deserialisasi (data dimiliki)  | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682 |
| Deserialisasi (data dipinjam)  | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682   |
| Serialisasi                    | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415     |

Waktu absolut bervariasi tergantung hardware dan parameter kompilasi; perbandingan perkalian relatif lebih informatif.

## Penjelasan

- Baseline menggunakan `loads`, `from_str`, dan `to_string` dari `nested-text`, dengan konfigurasi build optimasi yang sama dengan repository ini.
- Jumlah alokasi dihitung melalui pembungkus `GlobalAlloc`, di mana `alloc` dan `realloc` masing-masing dihitung sekali.
- Sampel dibuat di memori tanpa melakukan baca/tulis disk, sehingga mengeliminasi interferensi I/O file.
- Sebelum selesai, memvalidasi bahwa hasil deserialisasi dari kedua implementasi konsisten, versi borrowed dan owned identik per field, serta output serialisasi dapat di-parse ulang secara round-trip.
