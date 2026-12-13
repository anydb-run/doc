# AnyDB'ni konteynerlashtirish va konteyner tasvirini ommaviy e'lon qilish

AnyDB uchun ko'p me'moriy konteyner tasvirlari, mahalliy namoyish orkestratsiya klasteri hamda ommaviy tarmoqqa chiqarish vositalarini taqdim etamiz.

Tasvir minimal dinamik ish vaqti muhiti asosida yig'ilgan bo'lib, ixcham hajm va tashqi kengaytirish imkoniyatlarini birgalikda ta'minlaydi. Uni ishga tushirish bilanoq TiKV klasteriga ulanib, PostgreSQL, MariaDB va Valkey protokollari xizmatlarini sinab ko'rish mumkin.

## Katalog tavsifi

- `.dockerignore`: qurish kontekstining oq ro'yxati; faqat kompilyatsiya mahsulotlari va standart konfiguratsiya kataloglariga ruxsat beriladi
- `.env`: namoyish orkestratsiyasida ishlatiladigan standart konteyner tasviri teglari va mezbon mashinadagi port akslantirishlari uchun atrof-muhit o'zgaruvchilari
- `Dockerfile`: ko'p me'moriy mahsulotlarni qadoqlash uchun mo'ljallangan yengil ish vaqti tasviri ta'rifi
- `Dockerfile.source`: ko'chma kompilyatsiya muhiti bo'lmagan sharoitda mustaqil ko'p bosqichli manba kodini qurish ta'rifi
- `dist.js`: Bun asosida ishlaydigan ko'p me'moriy kompilyatsiya va ommaviy omborga yuborish skripti
- `docker-compose.yml`: bitta tugundali namoyish klasteri orkestratsiya fayli; doimiy ma'lumotlar katalogi aniq ulanadi
- `conf/anydb.nt`: konteyner ichidagi asosiy xizmat konfiguratsiya shabloni; standart holatda shu tarmoqdagi PD tugunlariga ulanadi
- `conf/pd.toml`: bitta nusxali PD xizmati konfiguratsiyasi
- `conf/tikv.toml`: ikkinchi avlod interfeysi va TTLni yoqqan TiKV saqlash konfiguratsiyasi

## Konteyner tasvirini tanlash va qurish strategiyasi

- Ish vaqti poydevori sifatida [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless) ning imtiyozsiz variantidan foydalaniladi. Unda faqat eng minimal ish vaqti dinamik kutubxonalari va sertifikatlari saqlanib qoladi; komandalar talqin qiluvchisi hamda paket boshqaruvchisi olib tashlanadi. Bu hajmni kamaytirish bilan birga tashqi PostgreSQL kengaytmalarini dinamik yuklash imkonini saqlab qoladi
- Kompilyatsiya paytida to'liq bog'lash vaqtidagi optimallashtirish, yagona kompilyatsiya birligi, istisnolarni bevosita to'xtatish strategiyasi va belgilarni kesib tashlash yoqiladi. Mezbon mashinada ko'chma kompilyatsiya orqali ikki me'moriy bajariladigan fayl tayyorlangach, ular bevosita poydevor tasviriga joylashtiriladi
- Protsessor ko'rsatmalari asosiy talablari bo'yicha stol va server platformalari AVX2 hamda AES ko'rsatma to'plamlarini qo'llab-quvvatlashi, embedlangan va yuqori zichlikdagi server platformalari esa kengaytirilgan shifrlash hamda vektor ko'rsatma to'plamlarini qo'llab-quvvatlashi kerak

## Namoyish klasterini ishga tushirish

Quyidagi orkestratsiya metama'lumotlarni ishlab chiqaruvchi tugun, taqsimlangan kalit-qimmat saqlash tuguni va asosiy xizmatni bir vaqtning o'zida ishga tushiradi. Shuningdek, doimiy ma'lumotlar katalogi bevosita mezbon mashinaning ish katalogiga ulanadi; bu diskka yozilishni kuzatishni osonlashtiradi va konteyner qayta yaratilgandan keyin holatni saqlab qoladi.

1. Mezbon mashinada doimiy ulanish katalogini yarating va klaster fon rejimida ishga tushiring:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Mezbon mashina va konteyner ma'lumotlar hajvlari o'rtasidagi akslantirish munosabati quyidagicha:

- `./data/pd` tugun ishlab chiqaruvchi tugunining `/pd-data` katalogiga ulanadi va klaster topologiyasi hamda vaqt belgilari taqsimoti holatini doimiy saqlash uchun ishlatiladi
- `./data/tikv` saqlash tugunining `/tikv-data` katalogiga ulanadi va pastki darajadagi kalit-qimmatlar hamda log ma'lumotlarini doimiy saqlash uchun ishlatiladi

3. Klasterning sog'lomligi va o'rnatilgan tekshiruv zondlarini tekshiring:

```bash
# Konteynerlarning ish holati va sog'lomlik tekshiruvi natijalarini ko'ring
docker compose ps

# O'rnatilgan diagnostika vositasini ishga tushirib, metama'lumotlar tuguni, saqlash mexanizmi va protokollar tinglovchilari o'rtasidagi ulanishni tekshiring
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Boshqaruv interfeysidagi sog'lomlik va yashovchanlik zondlariga kirish
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Turli protokollar tinglovchi portlariga ulanib, o'qish va yozishni sinab ko'ring:

```bash
# PostgreSQL protokoli portiga ulaning
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# MariaDB protokoli portiga ulaning
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Valkey protokoli portiga ulaning
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Doimiy ma'lumotlar katalogini ko'ring, klasterni to'xtating va ma'lumotlarni qayta o'rnating:

```bash
# Mezbon mashinadagi ulangan katalog ostidagi doimiy ma'lumotlar fayllarini tekshiring
ls -lh data/tikv data/pd

# Faqat konteynerlarni to'xtatib, ulanishni uzib qo'ying; mezbon mashinadagi disk ma'lumotlari keyingi tiklash uchun saqlanib qoladi
docker compose down

# Yangi klasteri boshdan sozlash zarur bo'lsa, mahalliy ma'lumotlar katalogini tozalang
rm -rf data/pd data/tikv
```

Agar mezbon mashinada nomlangan mustaqil daemon konteksti yoqilgan bo'lsa, orkestratsiya komandasini ishga tushirishdan oldin `--context` parametrini qo'shing yoki tegishli atrof-muhit o'zgaruvchisini eksport qiling.

## Kompilyatsiya qilish va ommaviy tarmoqqa chiqarish

### Atrof-muhit talablari

- Chiqarish skriptini ishga tushirish uchun zarur Bun ish vaqti muhiti
- Asboblar zanjiri uchun belgilangan versiyadagi Rust kompilyatorining tungi versiyasi va standart kutubxona manba komponentlari
- Ko'p me'moriy ko'chma kompilyatsiya uchun Zig va qadoqlash qurilmasi
- Nishon ommaviy konteyner tasvirlari omboriga avvaldan tasdiqlangan holda kirish imkonini beruvchi konteyner mexanizmi muhiti

### Bir bosqichli chiqarish jarayoni

Konteyner katalogiga kirgach, ehtiyojga ko'ra oldindan ko'rib chiqish, ommaviy tarmoqqa rasmiy yuborish yoki mahalliy yagona me'moriy tekshiruvni bajarish mumkin:

```bash
cd anydb/docker/anydb

# Aniqlangan kontekst, ombor nomi, versiya raqami va bajariladigan komandalar ketma-ketligini oldindan ko'ring
./dist.js --dry-run

# Ikki me'moriy mahsulotni ko'chma kompilyatsiya qiling, aralash ro'yxatli konteyner tasvirini yarating va ommaviy omborga yuboring
./dist.js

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
- `--dry-run`: faqat tahlil natijalari va buyruqlar rejasini chiqaradi; haqiqiy kompilyatsiya yoki konteyner tasvirini yuborishni boshlamaydi

### Mustaqil manba kodini ko'p bosqichli qurish

Oldindan o'rnatilgan ko'chma kompilyator bo'lmagan uzluksiz integratsiya muhitida kod ish maydonining ildiz katalogida standart ko'p bosqichli ta'rif faylini ishga tushirib, qadoqlash va yuborishni yakunlash mumkin:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
