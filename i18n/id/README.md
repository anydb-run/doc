# Repo Dokumentasi AnyDB

Repo terpusat dokumentasi multibahasa AnyDB, menyimpan sumber dokumen `i18n/` mesin utama dan repo terkait beserta terjemahan multibahasanya, untuk menghindari pembengkakan ukuran repo kode akibat banyaknya file terjemahan.

## Pemetaan Direktori

Direktori `i18n` di akar setiap repo kode dan crate anak ditunjuk ke path yang sesuai di repo ini melalui symbolic link relatif:

- [anydb](https://atomgit.com/anydb/anydb): `anydb/i18n` dan `anydb/<layer>/<crate>/i18n`
- [compat](https://atomgit.com/anydb/compat): `compat/i18n`
- [bench](https://atomgit.com/anydb/bench): `bench/i18n`
- [ref](https://atomgit.com/anydb/ref): `ref/i18n`

## Terjemahan dan Generasi

Jalankan `i18n-site` di direktori akar repo (membaca `i18n.nt` di direktori akar, memindai `./**/i18n` dengan `zh` sebagai bahasa sumber), lalu jalankan `bun x mdt .` di setiap repo kode untuk menghasilkan `README.md` terbaru dari `README.mdt`.
