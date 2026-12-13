# Konstruksi dan Publikasi Publik Citra Kontainer AnyDB

Menyediakan definisi citra kontainer multiarsitektur, konfigurasi layanan dasar, serta alat kompilasi dan pengiriman otomatis untuk AnyDB.

Citra ini dikemas berdasarkan runtime dinamis yang sangat minimalis, yang mengurangi ukuran sekaligus mempertahankan kemampuan memuat modul ekstensi eksternal secara dinamis. Setelah siap pakai, citra ini dapat langsung terhubung ke klaster penyimpanan kunci-nilai terdistribusi dan menyediakan layanan dengan protokol yang kompatibel.

## Penjelasan Direktori

- `.dockerignore`: daftar putih konteks konstruksi, hanya mengizinkan produk kompilasi silang dan direktori konfigurasi default
- `Dockerfile`: definisi citra runtime ringan untuk pengemasan artefak multi-arsitektur
- `Dockerfile.source`: definisi build multi-tahap independen dari sumber untuk lingkungan tanpa cross-compiler
- `dist.js`: skrip kompilasi lintas arsitektur, pengiriman ke repositori publik, dan sinkronisasi halaman ringkasan berbasis Bun
- `conf/anydb.nt`: templat konfigurasi server default yang dikemas ke dalam citra

## Menjalankan Klaster Kontainer dengan Cepat

Lingkungan pengalaman harian, orkestrasi demonstrasi, dan lingkungan pengembangan lokal sekali-klik yang menyertakan konsol manajemen telah dipisahkan menjadi repositori sub-berdiri. Silakan langsung klon repositori penerapan ini untuk memulai:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Jalankan klaster demonstrasi ringan (secara otomatis memuat ./data/pd dan ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# Atau gunakan skrip pengembangan dan penyesuaian sekali-klik untuk menjalankan lingkungan lokal lengkap yang menyertakan konsol terintegrasi
cd dev && ./up.js
```

Jika tidak dapat mengakses GitHub, Anda dapat menggunakan alamat AtomGit untuk mengklon: `https://atomgit.com/anydb/docker.git`. Untuk penjelasan lebih lanjut mengenai direktori dan opsi, lihat [Repositori Penerapan Kontainer](https://github.com/anydb-run/docker).

## Pemilihan Citra dan Strategi Build

- Runtime dasarnya menggunakan varian non-privilese [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), yang hanya mempertahankan pustaka dinamis runtime dan sertifikat minimal, serta menghilangkan interpreter perintah dan pengelola paket, tetapi tetap mempertahankan kemampuan memuat ekstensi eksternal secara dinamis.
- Saat kompilasi, diaktifkan optimasi link-time penuh, unit kompilasi tunggal, strategi abort langsung, dan pemangkasan simbol; setelah menghasilkan file eksekutabel dual-arsitektur melalui cross-compilation di host, langsung dimasukkan ke dalam citra dasar
- Untuk baseline instruksi prosesor, platform desktop dan server memerlukan dukungan set instruksi AVX2 dan AES, sedangkan platform embedded dan server berdensitas tinggi memerlukan dukungan set instruksi kriptografi ekstensif dan vektor

## Kompilasi dan Penerbitan ke Repositori Publik

### Prasyarat Lingkungan

- Runtime Bun yang diperlukan untuk menjalankan skrip penerbitan
- Konfigurasi toolchain dengan kompilator Rust nightly versi tertentu beserta komponen sumber pustaka standar
- Zig dan pembungkus builder untuk cross-compilation multi-arsitektur
- Lingkungan engine kontainer yang telah autentikasi login ke repositori citra publik target

### Alur Penerbitan Sekali Klik

Setelah masuk ke direktori pengemasan citra, Anda dapat menjalankan pratinjau, pengiriman publik resmi, pembaruan halaman ringkasan saja, atau verifikasi arsitektur tunggal secara lokal sesuai kebutuhan:

```bash
cd anydb/docker/anydb

# Pratinjau konteks yang terdeteksi, nama repositori, versi, dan urutan perintah yang akan dieksekusi
./dist.js --dry-run

# Kompilasi silang produk untuk dua arsitektur, buat citra dengan manifest campuran, kirim ke repositori publik, dan sinkronkan halaman ringkasan bahasa Inggris
./dist.js

# Hanya sinkronkan halaman ringkasan repositori bahasa Inggris ke Docker Hub, tanpa memicu kompilasi dan pengiriman citra
./dist.js --readme-only

# Hanya build citra arsitektur saat ini secara lokal untuk verifikasi, tanpa push ke repositori publik
./dist.js --no-push --platforms linux/arm64
```

Penjelasan opsi skrip umum:

- `--image`: overriding nama repositori citra target; jika tidak diberikan, membaca dari variabel lingkungan atau repositori default akun yang sedang login
- `--tag`: menambahkan tag citra penerbitan tertentu; default menerbitkan tag versi, tag versi + ringkasan commit, dan tag latest default
- `--platforms`: overriding daftar platform build target; default mencakup arsitektur prosesor PC umum dan cloud host
- `--glibc`: overriding suffix versi minimum kompatibilitas pustaka dasar target
- `--context`: eksplisit menentukan nama konteks engine kontainer; jika tidak diberikan, otomatis mendeteksi node yang hidup secara berurutan
- `--builder`: overriding nama instance builder multi-arsitektur
- `--skip-build`: melewati langkah build compiler, langsung memuat ulang artefak rilis yang ada di direktori target lokal untuk pengemasan ulang
- `--no-push`: menonaktifkan push ke repositori publik; untuk build single-platform, langsung masukkan ke repositori citra lokal
- `--readme`: secara eksplisit menentukan jalur dokumen yang akan digunakan untuk memperbarui halaman ringkasan repositori Docker Hub (secara default, dokumen root repositori penerapan diprioritaskan; jika melebihi batas, akan beralih ke dokumen sumber bahasa Inggris bawaan)
- `--readme-only`: hanya sinkronkan dan perbarui halaman ringkasan repositori Docker Hub, lewati kompilasi dan pengiriman citra
- `--no-readme`: setelah mengirimkan citra, lewati sinkronisasi halaman ringkasan repositori Docker Hub
- `--dry-run`: hanya mencetak hasil parsing dan rencana perintah, tanpa memicu kompilasi atau push citra sebenarnya

### Build Multi-Tahap Sumber Independen

Di lingkungan integrasi berkelanjutan yang tidak memiliki kompiler silang yang sudah terpasang, Anda dapat menjalankan file deskripsi multi-tahap standar di direktori root ruang kerja kode utama untuk menyelesaikan pengemasan dan pengiriman:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
