# Penyebaran Kontena & Penerbitan Imej AnyDB

Menyediakan imej kontena multi-arkitékture untuk AnyDB, klatrer susun atur demonstrasi tempatan, serta alatan penerbitan awam.

Imej dibalut pada masa larian dinamik minimum, seimbangkan saiz ringkas dengan keupayaan pengembangan luaran, dan siap pakai untuk menyambung ke klatrer TiKV bagi pengalaman perkhidmatan protokol PostgreSQL, MariaDB dan Valkey.

## Penjelasan Direktori

- `.dockerignore`: Senarai putih konteks pembinaan, hanya membenarkan hasil kompilan dan direktori konfigurasi lalai
- `.env`: Label imej lalai dan pemboleh ubah persekitaran port pemetaan hos yang digunakan untuk susun atur demonstrasi
- `Dockerfile`: Takrifan imej masa larian ringan untuk pembungkusan hasil lintas-arkitékture
- `Dockerfile.source`: Takrifan pembinaan kod sumber berbilang peringkat berdikari untuk persekitaran tanpa kompilasi silang
- `dist.js`: Skrip kompilan lintas-arkitékture dan pesanan ke stor awam berasaskan Bun
- `docker-compose.yml`: Fail susun atur klatrer demonstrasi nod tunggal, dengan papat direktori data kekal secara eksplisit
- `conf/anydb.nt`: Templat konfigurasi perkhidmatan utama dalam kontena, secara lalai menyambung ke nod PD dalam rangkaian yang sama
- `conf/pd.toml`: Konfigurasi perkhidmatan PD salinan tunggal
- `conf/tikv.toml`: Konfigurasi storan TiKV dengan antara muka generasi kedua dan TTL yang didayakan

## Pemilihan Imej & Strategi Pembinaan

- Asas masa larian menggunakan varians bukan istimewa [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), hanya mengekalkan pustaka dinamik masa larian minimum dan sijil, membuang penafsir arahan dan pengurus pakej, mengecilkan saiz sambil mengekalkan keupayaan pemuatan dinamik sambungan PostgreSQL luaran
- Semasa kompilasi, pengoptimuman masa pautan penuh, unit kompilasi tunggal, dasar penghentian pengecualian langsung, dan pemotongan simbol didayakan; fail boleh laksana dwi-arkitékture dihasilkan di hos melalui kompilasi silang kemudian dimuatkan terus ke imej asas
- Dari segi garisan asas arahan pemproses, platform desktop dan pelayan memerlukan sokongan set arahan AVX2 dan AES, manakala platform terbenam dan pelayan ketumpatan tinggi memerlukan sokongan set arahan penenkuran dan vektor lanjutan

## Melancarkan Klatrer Demonstrasi

Susun atur berikut akan melancarkan nod pelancongan meta, nod storan kunci-nilai teragregasi, dan perkhidmatan utama serentak, serta memapit direktori data kekal terus ke direktori kerja hos, memudahkan pemerhatian penulisan cakera dan pemeliharaan keadaan selepas pembinaan semula kontena.

1. Cipta direktori papat kekal hos dan lancarkan klatrer di latar belakang:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Pemetaan volumen data antara hos dan kontena adalah seperti berikut:

- `./data/pd` dipapit ke nod pelancar `/pd-data` untuk penyimpanan kekal topologi klatrer dan keadaan peruntukan timbangan
- `./data/tikv` dipapit ke nod storan `/tikv-data` untuk penyimpanan kekal data kunci-nilai dan log peringkat bawah

3. Semak keadaan sihat klatrer dan probe terimbasan terbina:

```bash
# Menonton Status Pelayaran & Pemeriksaan Kesihatan Kontena
docker compose ps

# Jalankan alatan diagnosis terbina, sahkan konektivit nod meta, enjin storan dan pendengaran protokol
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Lawat probe kesihatan dan hayat hujung pengurusan
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Sambung ke port pendengaran protokol masing-masing untuk pengalaman baca-tulis:

```bash
# Sambung ke port protokol PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Sambung ke port protokol MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Sambung ke port protokol Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Tinjau direktori kekal, hentikan dan set semula data:

```bash
# Semak fail data kekal di bawah direktori papatan hos
ls -lh data/tikv data/pd

# Hanya hentikan dan nyahmuat kontena, simpan data cakera hos untuk pemulihan akan datang
docker compose down

# Bersihkan direktori data tempatan apabila perlukan penginisian klatrer baharu
rm -rf data/pd data/tikv
```

Jika hos mengaktifkan konteks penunggu bernama bebas, tambahkan parameter `--context` atau eksport pemboleh ubah persekitaran sepadan sebelum menjalankan arahan susun atur.

## Mengkompil dan Menerbitkan ke Awaran

### Keperluan Persekitaran

- Masa larian Bun yang diperlukan untuk menjalankan skrip penerbitan
- Rantai alatan yang dikonfigurasi dengan pengompil Rust malam versi tertentu dan komponen sumber pustaka standard
- Zig dan pembungkusan pembina untuk kompilasi silang lintas-arkitékture
- Persekitaran enjin kontena yang telah selesai pengesahan log masuk ke stor imej awam sasaran secara terlebih dahulu

### Aliran Penerbitan Sekali Klik

Selepas masuk ke direktori kontena, laksanakan pratonton, pesanan awam rasmi, atau pengesahan arkitékture tunggal tempatan mengikut keperluan:

```bash
cd anydb/docker/anydb

# Pratonton konteks yang dikenal pasti, nama stor, nombor versi dan siri arahan yang akan dilaksanakan
./dist.js --dry-run

# Kompil silang hasil dwi-arkitékture, bina imej senarai campuran dan pesanan ke stor awam
./dist.js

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
- `--dry-run`: Hanya papar hasil penguraian dan pelan arahan, tanpa mencetuskan kompilan sebenar atau pesanan imej

### Pembinaan Kod Sumber Berbilang Peringkat Berdikari

Dalam persekitaran integrasi berterusan tanpa pengompil silang pramuat, jalankan fail takrif berbilang peringkat piawai di direktori akar ruang kerja kod untuk melengkapkan pembungkusan dan pesanan:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
