# Deployment Kontainerisasi dan Penerbitan Citra AnyDB

Menyediakan citra kontainer multi-arsitektur untuk AnyDB, cluster orkestrasi demo lokal, serta alat penerbitan ke repositori publik.

Citra ini dikemas di atas runtime dinamis minimal, menyeimbangkan ukuran ringkas dengan kemampuan ekstensi eksternal; siap langsung diintegrasikan dengan cluster TiKV untuk layanan protokol PostgreSQL, MariaDB, dan Valkey.

## Penjelasan Direktori

- `.dockerignore`: whitelist konteks build, hanya membiarkan artefak kompilasi dan direktori konfigurasi default
- `.env`: variabel lingkungan tag citra default dan port pemetaan host untuk orkestrasi demo
- `Dockerfile`: definisi citra runtime ringan untuk pengemasan artefak multi-arsitektur
- `Dockerfile.source`: definisi build multi-tahap independen dari sumber untuk lingkungan tanpa cross-compiler
- `dist.js`: skrip kompilasi multi-arsitektur dan push ke repositori publik berbasis Bun
- `docker-compose.yml`: file orkestrasi cluster demo single-node, dengan mount eksplisit direktori data persisten
- `conf/anydb.nt`: template konfigurasi layanan utama di dalam kontainer, secara default terhubung ke node PD dalam jaringan yang sama
- `conf/pd.toml`: konfigurasi layanan PD single-replica
- `conf/tikv.toml`: konfigurasi penyimpanan TiKV dengan antarmuka generasi kedua dan TTL diaktifkan

## Pemilihan Citra dan Strategi Build

- Dasar runtime menggunakan varian non-privileged [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), hanya menyimpan pustaka dinamis runtime minimal dan sertifikat, menghilangkan interpreter perintah dan package manager, sehingga mengurangi ukuran sekaligus mempertahankan kemampuan memuat ekstensi PostgreSQL eksternal secara dinamis
- Saat kompilasi, diaktifkan optimasi link-time penuh, unit kompilasi tunggal, strategi abort langsung, dan pemangkasan simbol; setelah menghasilkan file eksekutabel dual-arsitektur melalui cross-compilation di host, langsung dimasukkan ke dalam citra dasar
- Untuk baseline instruksi prosesor, platform desktop dan server memerlukan dukungan set instruksi AVX2 dan AES, sedangkan platform embedded dan server berdensitas tinggi memerlukan dukungan set instruksi kriptografi ekstensif dan vektor

## Menjalankan Cluster Demo

Orkestrasi berikut akan sekaligus menjalankan node scheduler metadata, node penyimpanan kunci-nilai terdistribusi, serta layanan utama, dan memetakan direktori data persisten langsung ke direktori kerja host, memudahkan observasi penulisan disk dan mempertahankan status setelah kontainer dibangun ulang.

1. Buat direktori mount persisten host dan jalankan cluster di latar belakang:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Pemetaan volume data antara host dan kontainer adalah sebagai berikut:

- `./data/pd` dipetakan ke `/pd-data` di node scheduler, untuk menyimpan secara persisten topologi cluster dan status alokasi timestamp
- `./data/tikv` dipetakan ke `/tikv-data` di node storage, untuk menyimpan secara persisten data kunci-nilai lapisan bawah dan log

3. Periksa status kesehatan cluster dan probe deteksi bawaan:

```bash
# Periksa status runtime kontainer dan hasil health check
docker compose ps

# Jalankan alat diagnostik bawaan, validasi konektivitas node metadata, mesin penyimpanan, dan listener protokol
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Akses probe health dan liveness pada endpoint manajemen
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Koneksi ke port listener masing-masing protokol untuk mencoba operasi baca-tulis:

```bash
# Koneksi ke port protokol PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Koneksi ke port protokol MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Koneksi ke port protokol Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Periksa direktori persisten, hentikan, dan reset data:

```bash
# Periksa file data persisten di bawah direktori mount host
ls -lh data/tikv data/pd

# Hentikan dan unmount kontainer saja, pertahankan data disk host untuk pemulihan berikutnya
docker compose down

# Bersihkan direktori data lokal saat diperlukan inisialisasi cluster baru
rm -rf data/pd data/tikv
```

Jika host menggunakan konteks daemon dengan nama terpisah, tambahkan parameter `--context` atau ekspor variabel lingkungan yang sesuai sebelum menjalankan perintah orkestrasi.

## Kompilasi dan Penerbitan ke Repositori Publik

### Prasyarat Lingkungan

- Runtime Bun yang diperlukan untuk menjalankan skrip penerbitan
- Konfigurasi toolchain dengan kompilator Rust nightly versi tertentu beserta komponen sumber pustaka standar
- Zig dan pembungkus builder untuk cross-compilation multi-arsitektur
- Lingkungan engine kontainer yang telah autentikasi login ke repositori citra publik target

### Alur Penerbitan Sekali Klik

Setelah masuk ke direktori kontainer, Anda dapat menjalankan pratinjau, push resmi ke repositori publik, atau verifikasi single-arsitektur lokal sesuai kebutuhan:

```bash
cd anydb/docker/anydb

# Pratinjau konteks yang terdeteksi, nama repositori, versi, dan urutan perintah yang akan dieksekusi
./dist.js --dry-run

# Cross-compile artefak dual-arsitektur, buat citra manifest campuran, dan push ke repositori publik
./dist.js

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
- `--dry-run`: hanya mencetak hasil parsing dan rencana perintah, tanpa memicu kompilasi atau push citra sebenarnya

### Build Multi-Tahap Sumber Independen

Di lingkungan CI tanpa cross-compiler bawaan, jalankan file deskripsi multi-tahap standar dari root workspace kode untuk menyelesaikan pengemasan dan push:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
