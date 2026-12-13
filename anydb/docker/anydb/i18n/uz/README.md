# AnyDB konteyner tasvirini qurish va ommaviy tarmoqqa joylash

AnyDB uchun ko'p arxitekturali konteyner tasvir ta'riflari, asosiy xizmatlar konfiguratsiyasi hamda avtomatlashtirilgan kompilyatsiya va yuborish vositalarini taqdim etadi.

Tasvir minimal dinamik ish vaqti bazasiga asosan qadoqlanadi: hajmini qisqartirish bilan birga tashqi kengaytma modullarini dinamik yuklash imkoniyatini saqlab qoladi; tayyor holatda taqsimlangan kalit-qimmatli saqlash klasteriga ulanib, mos protokollar xizmatini taqdim etadi.

## Katalog tavsifi

- `.dockerignore`: qurilish konteksti oq ro'yxati; faqat kesishma kompilyatsiya mahsulotlari va standart konfiguratsiya kataloglari ruxsat etiladi
- `Dockerfile`: ko'p me'moriy mahsulotlarni qadoqlash uchun mo'ljallangan yengil ish vaqti tasviri ta'rifi
- `Dockerfile.source`: ko'chma kompilyatsiya muhiti bo'lmagan sharoitda mustaqil ko'p bosqichli manba kodini qurish ta'rifi
- `dist.js`: Bun asosidagi ko'p arxitekturali kompilyatsiya, ommaviy omborga yuborish va qisqacha tavsif sahifasini sinxronlashtirish skripti
- `conf/anydb.nt`: tasvir tarkibiga kiritiladigan standart server konfiguratsiyasi shabloni

## Konteyner klasterini tez ishga tushirish

Kundalik sinov, demonstratsiya orkestratsiyasi hamda boshqaruv konsolini o'z ichiga olgan mahalliy bir bosma ishlab chiqish muhiti alohida quyi omborga ajratilgan. Ishga tushirish uchun ushbu joylashtirish omborini to'g'ridan-to'g'ri klonlang:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Yengil demonstratsiya klasterini ishga tushirish (avtomatik ravishda ./data/pd va ./data/tikv ulanadi)
mkdir -p data/pd data/tikv
docker compose up -d

# Yoki bir bosma ishlab chiqish va diagnostika skripti orqali ichki konsolga ega to'liq mahalliy muhitni ishga tushirish
cd dev && ./up.js
```

GitHub'ga kirish imkoni bo'lmasa, AtomGit manzilidan foydalanib klonlash mumkin: `https://atomgit.com/anydb/docker.git`. Kataloglar va variantlar haqida batafsil ma'lumotni [Konteynerlarni joylashtirish ombori](https://github.com/anydb-run/docker) sahifasidan ko'ring.

## Konteyner tasvirini tanlash va qurish strategiyasi

- Ish vaqti bazasi sifatida [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) imtiyozsiz variantidan foydalaniladi. Unda faqat eng minimal dinamik kutubxonalar va sertifikatlari saqlanib qoladi; komandalarni talqin qiluvchi hamda paket boshqaruvchisi olib tashlangan, biroq tashqi kengaytmalarni dinamik yuklash imkoniyati saqlangan
- Kompilyatsiya paytida to'liq bog'lash vaqtidagi optimallashtirish, yagona kompilyatsiya birligi, istisnolarni bevosita to'xtatish strategiyasi va belgilarni kesib tashlash yoqiladi. Mezbon mashinada ko'chma kompilyatsiya orqali ikki me'moriy bajariladigan fayl tayyorlangach, ular bevosita poydevor tasviriga joylashtiriladi
- Protsessor ko'rsatmalari asosiy talablari bo'yicha stol va server platformalari AVX2 hamda AES ko'rsatma to'plamlarini qo'llab-quvvatlashi, embedlangan va yuqori zichlikdagi server platformalari esa kengaytirilgan shifrlash hamda vektor ko'rsatma to'plamlarini qo'llab-quvvatlashi kerak

## Kompilyatsiya qilish va ommaviy tarmoqqa chiqarish

### Atrof-muhit talablari

- Chiqarish skriptini ishga tushirish uchun zarur Bun ish vaqti muhiti
- Asboblar zanjiri uchun belgilangan versiyadagi Rust kompilyatorining tungi versiyasi va standart kutubxona manba komponentlari
- Ko'p me'moriy ko'chma kompilyatsiya uchun Zig va qadoqlash qurilmasi
- Nishon ommaviy konteyner tasvirlari omboriga avvaldan tasdiqlangan holda kirish imkonini beruvchi konteyner mexanizmi muhiti

### Bir bosqichli chiqarish jarayoni

Tasvir qadoqlash katalogiga kirgach, ehtiyojga ko'ra oldindan ko'rib chiqish, ommaviy omborga rasmiy yuborish, faqat qisqacha tavsif sahifasini yangilash yoki mahalliy yagona arxitekturali tekshiruvni bajarish mumkin:

```bash
cd anydb/docker/anydb

# Aniqlangan kontekst, ombor nomi, versiya raqami va bajariladigan komandalar ketma-ketligini oldindan ko'ring
./dist.js --dry-run

# Kesishma kompilyatsiya orqali ikki arxitekturali mahsulotlarni tayyorlash, aralash ro'yxatli tasvir yaratish, uni ommaviy omborga yuborish va inglizcha qisqacha tavsif sahifasini sinxronlashtirish
./dist.js

# Faqat omborning inglizcha qisqacha tavsif sahifasini Docker Hub'ga sinxronlashtirish; tasvir kompilyatsiyasi va yuborilishi boshlanmaydi
./dist.js --readme-only

# Faqat mahalliy ravishda joriy me'moriy konteyner tasvirini quring; ommaviy tarmoqqa yuborilmaydi
./dist.js --no-push --platforms linux/arm64
```

Skriptning ko'p ishlatiladigan parametrlari tavsifi:

- `--image`: nishon konteyner tasviri ombori nomini almashtiradi; ko'rsatilmaganda avval atrof-muhit o'zgaruvchisi, keyin esa hozir kirilgan akkauntning standart ombori olinadi
- `--tag`: chiqariladigan konteyner tasviriga qo'shiladigan tegni belgilaydi; ko'rsatilmaganda versiya tegi, versiya va kommit xulosasi tegi hamda standart eng yangi teg bir vaqtning o'zida chiqariladi
- `--platforms`: nishon qurilish platformalari ro'yxatini almashtiradi; standart holatda keng tarqalgan shaxsiy kompyuter va bulut serverlari protsessor me'moriyalarini qamrab oladi
- `--glibc`: nishon asosiy kutubxonasining minimal mos versiya qo'shimchasini almashtiradi
- `--context`: konteyner mexanizmi konteksti nomini aniq belgilaydi; ko'rsatilmaganda ishlayotgan tugunlar avtomatik ravishda birma-bir aniqlanadi
- `--builder`: ko'p me'moriy qurilish instansining nomini almashtiradi
- `--skip-build`: kompilyator qurish bosqichini o'tkazib yuboradi va mahalliy nishon katalogidagi mavjud chiqarish mahsulotlaridan qayta qadoqlashda foydalanadi
- `--no-push`: ommaviy tarmoqqa yuborishni o'chiradi; yagona me'moriy qurishda tasvir bevosita mahalliy konteyner tasvirlari kutubxonasiga joylashtiriladi
- `--readme`: Docker Hub omborining qisqacha tavsif sahifasini yangilash uchun ishlatiladigan hujjat yo'lini aniq belgilash (standart ravishda avval joylashtirish omborining ildiz hujjati ishlatiladi, cheklovi oshirilganda ichki faqat inglizcha manba hujjatiga o'tiladi)
- `--readme-only`: Faqat Docker Hub omborining qisqacha tavsif sahifasini sinxronlashtirish; kompilyatsiya va tasvirni yuborish bosqichlari o'tkazib yuboriladi
- `--no-readme`: Tasvirni yuborishdan keyin Docker Hub omborining qisqacha tavsif sahifasini sinxronlashtirishni o'tkazib yuborish
- `--dry-run`: faqat tahlil natijalari va buyruqlar rejasini chiqaradi; haqiqiy kompilyatsiya yoki konteyner tasvirini yuborishni boshlamaydi

### Mustaqil manba kodini ko'p bosqichli qurish

Oldindan o'rnatilgan kesishma kompilyatori bo'lmagan uzluksiz integratsiya muhitida asosiy kod ish maydonining ildiz katalogida standart ko'p bosqichli tavsif faylini ishga tushirib, qadoqlash va yuborishni yakunlash mumkin:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
