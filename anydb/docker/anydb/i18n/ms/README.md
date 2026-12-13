# Pembinaan Imej Kontena AnyDB dan Penerbitan Awam

Menyediakan definisi imej kontena berbilang seni bina, konfigurasi perkhidmatan asas, serta alat kompilasi dan tolakan automatik untuk AnyDB.

Imej ini dibungkus berasaskan sandaran masa jalan dinamik yang sangat ringkas, mengurangkan saiz sambil mengekalkan keupayaan untuk memuatkan modul sambungan luaran secara dinamik, dan boleh terus disambungkan ke kluster storan kunci-nilai teragih serta menyediakan perkhidmatan protokol serasi.

## Penjelasan Direktori

- `.dockerignore`: Senarai putih konteks pembinaan, hanya membenarkan hasil kompilan silang dan direktori konfigurasi lalai
- `Dockerfile`: Takrifan imej masa larian ringan untuk pembungkusan hasil lintas-arkitékture
- `Dockerfile.source`: Takrifan pembinaan kod sumber berbilang peringkat berdikari untuk persekitaran tanpa kompilasi silang
- `dist.js`: Skrip berasaskan Bun untuk kompilan merentas seni bina, tolakan ke repositori awam, dan penyegerakan halaman ringkasan
- `conf/anydb.nt`: Templat konfigurasi pelayan lalai yang dibungkus ke dalam imej

## Memulakan Kluster Kontena Dengan Pantas

Persekitaran pengalaman harian, orkestrasi demonstrasi, serta persekitaran pembangunan setempat sekali klik dengan konsol pengurusan telah diasingkan ke repositori sub yang berasingan. Sila klon terus repositori penggunaan ini untuk memulakannya:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Mulakan kluster demonstrasi ringan (memuatkan ./data/pd dan ./data/tikv secara automatik)
mkdir -p data/pd data/tikv
docker compose up -d

# Atau gunakan skrip pembangunan dan nyahpepijat sekali klik untuk memulakan persekitaran setempat lengkap dengan konsol terbina dalam
cd dev && ./up.js
```

Jika GitHub tidak dapat diakses, anda boleh menggunakan alamat AtomGit untuk mengklon: `https://atomgit.com/anydb/docker.git`. Untuk keterangan lanjut tentang direktori dan pilihan, rujuk [Repositori Penggunaan Kontena](https://github.com/anydb-run/docker).

## Pemilihan Imej & Strategi Pembinaan

- Sandaran masa jalan yang digunakan ialah varian tanpa keistimewaan [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), yang hanya mengekalkan pustaka masa jalan dinamik dan sijil paling minimum, membuang pentafsir arahan dan pengurus pakej, namun masih mengekalkan keupayaan untuk memuatkan sambungan luaran secara dinamik
- Semasa kompilasi, pengoptimuman masa pautan penuh, unit kompilasi tunggal, dasar penghentian pengecualian langsung, dan pemotongan simbol didayakan; fail boleh laksana dwi-arkitékture dihasilkan di hos melalui kompilasi silang kemudian dimuatkan terus ke imej asas
- Dari segi garisan asas arahan pemproses, platform desktop dan pelayan memerlukan sokongan set arahan AVX2 dan AES, manakala platform terbenam dan pelayan ketumpatan tinggi memerlukan sokongan set arahan penenkuran dan vektor lanjutan

## Mengkompil dan Menerbitkan ke Awaran

### Keperluan Persekitaran

- Masa larian Bun yang diperlukan untuk menjalankan skrip penerbitan
- Rantai alatan yang dikonfigurasi dengan pengompil Rust malam versi tertentu dan komponen sumber pustaka standard
- Zig dan pembungkusan pembina untuk kompilasi silang lintas-arkitékture
- Persekitaran enjin kontena yang telah selesai pengesahan log masuk ke stor imej awam sasaran secara terlebih dahulu

### Aliran Penerbitan Sekali Klik

Selepas masuk ke direktori pembungkusan imej, anda boleh melaksanakan pratonton, tolakan awam rasmi, kemas kini halaman ringkasan sahaja, atau pengesahan seni bina tunggal setempat mengikut keperluan:

```bash
cd anydb/docker/anydb

# Pratonton konteks yang dikenal pasti, nama stor, nombor versi dan siri arahan yang akan dilaksanakan
./dist.js --dry-run

# Kompil silang hasil dwi-seni bina, cipta imej senarai campuran, tolak ke repositori awam dan segerakkan halaman ringkasan bahasa Inggeris
./dist.js

# Hanya segerakkan halaman ringkasan repositori bahasa Inggeris ke Docker Hub, tanpa mencetuskan kompilasi atau tolakan imej
./dist.js --readme-only

# Hanya bina imej arkitékture semasa secara tempatan untuk pengesahan, tanpa pesanan ke awam
./dist.js --no-push --platforms linux/arm64
```

Penjelasan pilihan skrip biasa:

- `--image`: Menindih nama stor imej sasaran; jika tiada yang diberi, utamakan pembacaan pemboleh ubah persekitaran atau stor lalai akaun log masuk semasa
- `--tag`: Tambah label imej penerbitan tertentu; secara lalai, terbitkan label versi, label versi tambah ringkasan commits dan label terkini secara serentak
- `--platforms`: Menindih senarai platform pembinaan sasaran; secara lalai meliputi arkitékture pemproses PC dan pelayan awam biasa
- `--glibc`: Menindih sufiks versi serasi minimum pustaka asas sasaran
- `--context`: Nyatakan nama konteks enjin kontena secara eksplisit; jika tiada yang diberi, teroka nod hidup satu demi satu secara automatik
- `--builder`: Menindih nama instans pembina berbilang arkitékture
- `--skip-build`: Langkau langkah pembinaan pengompil, terus guna semula hasil penerbitan sedia ada dalam direktori sasaran tempatan untuk pembungkusan semula
- `--no-push`: Matikan tindakan pesanan awam; pembinaan platform tunggal terus muatkan ke pustaka imej tempatan
- `--readme`: Menentukan secara eksplisit laluan dokumen yang digunakan untuk mengemas kini halaman ringkasan repositori Docker Hub (lalainya memberi keutamaan pada dokumen akar repositori penggunaan; jika melebihi had, beralih kepada dokumen sumber bahasa Inggeris tulen yang terbina dalam)
- `--readme-only`: Hanya segerakkan dan kemas kini halaman ringkasan repositori Docker Hub, dengan melangkau kompilasi dan tolakan imej
- `--no-readme`: Selepas menolak imej, langkau penyegerakan halaman ringkasan repositori Docker Hub
- `--dry-run`: Hanya papar hasil penguraian dan pelan arahan, tanpa mencetuskan kompilan sebenar atau pesanan imej

### Pembinaan Kod Sumber Berbilang Peringkat Berdikari

Dalam persekitaran integrasi berterusan yang tidak mempunyai pengkompil silang terpasang, anda boleh menjalankan fail deskripsi berbilang peringkat standard di direktori akar ruang kerja kod utama untuk melengkapkan pembungkusan dan tolakan:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
