# nt_bench

Semasa menilai pustaka penghurai dan pensirian, hanya mengira masa yang diambil tidak dapat mencerminkan tekanan memori yang disebabkan oleh peruntukan timbunan.

`nt_bench` menyediakan penanda aras perbandingan untuk [`nt_syntax`](https://atomgit.com/anydb/alg-codec/tree/main/nt_syntax) dan [`serde_nt`](https://atomgit.com/anydb/alg-codec/tree/main/serde_nt).

Dengan [`nested-text`](https://docs.rs/nested-text) sebagai garis dasar, mengukur secara serentak purata masa yang diambil dan bilangan peruntukan timbunan bagi setiap operasi.

Sebelum penanda aras tamat, sahkan secara silang hasil gelung balik nyahsirian dan pensirian, bagi memastikan kedua-dua pihak yang dibandingkan konsisten dari segi semantik.

## Penggunaan

```bash
cargo run --profile bench -p nt_bench
```

Sampel dijana dalam memori: 200 kamus bersarang, setiap item mengandungi dua rentetan, satu senarai tiga elemen dan satu subkamus dua kunci (di mana `desc` ialah nilai berbilang baris tiga baris).

Setiap operasi dipanaskan dahulu 10 kali, kemudian dimasa 200 pusingan, mencetak purata masa yang diambil dan bilangan peruntukan bagi setiap operasi.

## Perbandingan Prestasi

Diukur pada `aarch64`, `--profile bench` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`):

| Operasi                       | Implementasi ini               | [`nested-text`](https://docs.rs/nested-text) | Bilangan alokasi |
| ---------------- | ------------------------------ | -------------------------------------------- | --------------- |
| Pengesahan sintaks            | 78 µs（`nt_syntax::validate`） | 317 µs（`loads`）                            | 5 vs 13,849      |
| Diuraikan menjadi pokok nilai | 92 µs（`nt_syntax::parse`）    | 317 µs（`loads`）                            | 812 vs 13,849    |
| Deserialisasi (pemilikan)     | 130 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 2,438 vs 17,682  |
| Deserialisasi (peminjaman)    | 101 µs（`serde_nt::from_str`） | 379 µs（`from_str`）                         | 638 vs 17,682    |
| Serialisasi                   | 40 µs（`serde_nt::to_string`） | 289 µs（`to_string`）                        | 2 vs 10,415      |

Masa mutlak berbeza mengikut perkakasan dan parameter kompilasi, perbandingan gandaan secara mendatar lebih bernilai sebagai rujukan.

## Penerangan

- Garis dasar menggunakan `loads`, `from_str` dan `to_string` daripada `nested-text`, dalam konfigurasi binaan pengoptimuman yang sama seperti repositori ini.
- Bilangan peruntukan dikira melalui pembalut `GlobalAlloc`, `alloc` dan `realloc` masing-masing dikira sekali.
- Sampel dijana dalam memori, tidak membaca atau menulis cakera, menghapuskan gangguan baca-tulis fail.
- Sebelum tamat, sahkan hasil nyahsirian kedua-dua implementasi adalah sama, versi pinjam dan versi milik adalah sama medan demi medan, dan output pensirian boleh dihurai semula secara gelung balik.
