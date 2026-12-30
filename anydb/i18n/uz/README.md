<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="AnyDB taqsimotli ma'lumotlar bazasini sinab ko'rish uchun bosing" />
    </picture>
  </a>
</p>

# AnyDB

Sun'iy intellekt davrida ma'lumotlar bazasining asosiy foydalanuvchilari insonlardan aqlli agentlarga o'zarmoqda.

Bir suhbat, bir topshiriq, bir ilova yaratish – ma'lumotlar bazasi istalgan vaqtda, istalgan joyda yaratiladi va doimiy o'sib boradi.

Cheksiz ma'lumotlar bazalarining shu yangi modeli an'anaviy ma'lumotlar bazasi arxitekturasini to'g'ridan-to'g'ri buzib o'tadi:

- Chiday olmaydigan massaviy mikrobazalar:

  An'anaviy ma'lumotlar bazalari har bir instanssiya uchun jarayon, umumiy xotira va ulashlar pufigini ajratadi – bo'sh ishlasa ham katta miqdorda xotirani band qiladi.

  Har qanday paytda yaratiladigan va uzoq vaqt uxlash holatida turadigan cheksiz mikrod bazoqlar oldida qattiqlar kuchdan qoladi.

- Texnik xizmat ko'rsatish murakkabligi yuqori:

  Rivojlantirish sarflashlari tobora kamayib borayotgani bilan «bir gap bilan saytm qilish» odatga aylandi.

  Aqlli agentlar uchun muhit qurish, kalitlarni sozlash – yangi texnik xizmat sarflashiga aylanmoqda.

  Ma'lumotlar bazasi, obyekt saqlash, domen, sertifikat, email va tayinlangan vazifalar – va hamma narsa, va hamma narsa.

  Ko'plab xizmatlar bir-biridan mustaqil ishlaydi, nazorat qilish sarflashi yuqori.

- Kengaytirish imkoniyatlari cheklangan:

  [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) kabi yechimlar SQLite va obyekt saqlash asosida qurilgan – yengil boshlasa-da, yagona baza hajm chegi faqat 10 GB, yozish esa yagona nuqta orqali ketma-ket amalga oshiriladi.

  Birorta tashlab-yaratilgan ilovaning trafikida yoki ma'lumotlarida portlash bo'lsa, tez orada hajm va unumdorlik arxitektura to'sig'iga to'qnaydi.

Yangi davr – yangi arxitektura talab etadi.

AnyDB aynan shu maqsad uchun yaratilgan: Rust asosida noldan qurilgan, sunʼiy intellekt davri uchun cheksiz maʼlumotlar bazalarini qoʻllab-quvvatlaydigan toʻliq stek poydevori.

AnyDB = obyekt saqlash + ma'lumotlar bazasi + serverless funksiyalar runtime + tayinlangan vazifalar + email serveri + sertifikatlar avtomatlashtirilgan so'rov + domen tahlili + …

## Arxitektura afzalliklari

### Cheksiz maʼlumotlar bazalari va cheksiz jadvalarni qoʻllab-quvvatlash

Anʼanaviy maʼlumotlar bazalarida har bir baza yoki jadval yaratilganda fayl tizimida yangi katalog va bir nechta fizik fayl qurish, tizim kataloglarini nusxalash talab qilinadi; bu bir nechta MB disk, aniq miqdordagi xotira va fayl tutqichlarini band qiladi, oʻn mingtaga yetganda tugun qulashi bilan tugaydi.

AnyDB da har bir tashkilot, maʼlumotlar bazasi va jadval birlashtirilgan kalit fazosidagi yengil raqamli prefiks boʻlib, fizik fayl yaratilmaydi, alohida jarayon yoki doimiy xotira havuzi ajratilmaydi.

Boʻsh tashkilot yoki boʻsh maʼlumotlar bazasi yaratilganda diskda faqat ~1 KB metadani qoʻshiladi; boʻsh jadval yaratilganda faqat bir necha yuz bayt metadani qoʻshiladi.

Maʼlumotlar va metadanlar talabga qarab yuklanadi, boʻsh turganda avtomatik chiqariladi: klasterda millionlab aqlli agentlar yaratib uzoq vaqt uxlash holatida qoldirgan maʼlumotlar bazalari va jadvalar boʻlsa ham, soʻrov boʻlmaganda xotira sarfi deyarli nolga teng, soʻrov boʻlganda darhol javob beradi.

### Bitta asos butun yig'ilmani qamrab olib, yuritish xarajatlarini kamaytiradi

Bitta obraz toʻliq veb-sayt backend uchun kerakli barcha imkoniyatlarni birlashtiradi, talabga qarab yoqish kifoya:

- Taqsimlangan munosabatlar bazasi (PostgreSQL bilan mos, ichki vektor va toʻliq matn qidiruv)
- Valkey kalit-qimmat o‘qish-yozish, Lua skriptlari va faqat o‘qish nusxalari (zarur bo‘lganda yoqiladi)
- S3 bilan mos obekt saqlash
- Serverless funksiyalar runtime
- Taqsimlangan rejalashtirilgan vazifalar
- Pochta serveri
- Sertifikatlar uchun avtomatik soʻrov
- Avtoritetli domen yechim

O'nlab tashqi bulut xizmatlari o'rtasida kalitlarni qayta-qayta sozlash shart emas; bitta tashkilot atrofida ruxsatlar, cheklovlar va bir tugma bilan qaytarib olishni yagona tarzda boshqarish mumkin.

Serverless funksiyalar runtime, maʼlumotlar bazasi dvigateli va obekt saqlashni bitta jarayonga jamlash xizmlararo aloqa sarfini toʻgʻridan-toʻgʻri yoʻqotadi va sezilarli performance oshishini taʼminlaydi:

- Koʻp tarmoqli tarmoq va shaxob (gateway) sarfini yoʻqotish:

  Anʼanaviy bulut arxitekturasida funksiya maʼlumotlar bazasiga soʻrov yuborish uchun tarmoq, TLS qoʻl berish va ulanish havuzi shaxobidan oʻtishi kerak (bir xil maydonda odatda 1–5 millisekund, mintaqa oraligʻida yoki HTTP shaxobi orqali 10–30 millisekund); funksiya yoki maʼlumotlar bazasi bulut obekt saqlashga oʻqish-yozish esa HTTPS, imzo autentifikatsiyasi va shaxob yoʻnaltirish orqali oʻtadi (bir marta 10–50 millisekund, uzun qora 50–150 millisekundgacha).

  Bitta biznes soʻrovi bir nechta baza soʻrovini va bir-ikki fayl oʻqish-yozuvini oʻz ichiga olganda, faqat xizmlararo tarmoq yuq-qa tashriflari oʻnlab yoki yuzlab millisekundi yechmaydi.

- Jarayon ichida toʻgʻridan-toʻgʻri ulanish, uchdan uchga sezilarli tezlashtirish:

  AnyDB ichki `workerd` funksiyalar runtime, maʼlumotlar bazasi dvigateli va obekt saqlashni bir xil jarayonga jamlab, bitta `hio` voqealar siklini ulashadi; funksiya ushbu tugundagi maʼlumotlar bazasiga, obekt saqlashga va voqea triggerlariga jarayon ichidagi kanal orqali toʻgʻridan-toʻgʻri ulanadi — nol HTTP, nol qoʻshimcha shifrlash qoʻl berish, nol tashqi shaxob yoʻnaltirish.

  Ushbu tugun ichida bitta baza soʻrovi va obekt oʻqish-yozuvi 0,1–0,5 millisekund darajasigacha tushadi (klasterda tugunlar oraligʻida ichki tarmoq orqali QUIC toʻgʻridan-toʻgʻri ulanish ham faqat 0,5–2 millisekund).

  Anʼanaviy koʻp xizmatli yigʻindili arxitektura bilan solishtirganda, bitta saqlash va baza soʻrovi aloqasi kechikishi 10–50 barobar kamayadi; bitta soʻrovdagi ketma-ket baza soʻrovlar, fayl oʻqish-yozuv va callback triggerlari kabi odatiy API va aqlli agent vazifalarida uchdan uchga javob tezligi odatda 5–20 barobar oshadi, yuqori parallelizm ostida uzun qora kechikishlar ham sezilarli toraytiriladi.

### Saqlash xarajatlari sezilarli darajada kamayadi

- Obekt saqlash: xato tuzatish kodlashi va qatlamli shaffof siqish

  Anʼanaviy uch nusxali usul 3 barobar disk hajmini talab qilsa, xato tuzatish kodlashi faqat 1,5 barobar (kichik klaster `2+1`, `4+2`) yoki hatto 1,25 barobar (katta klaster `8+2`, `16+4`) kifoya — faqat zaxira usuli orqali 50%–58% dan ortiq joy tejalanadi.

  Buning ustiga sof Rustda ishlangan `mzstd` va LZ4 qatlamli shaffof siqish qoʻshilganda, jurnallar, JSON va matn obektlari uchun odatda yana 50%–75% tejalanadi (allaqachon siqilgan audio/video va rasm avtomatik oʻtka uziladi, hisoblash imkoniyati harajotlanmaydi).

- Munosabatlar bazasi: anʼanaviy PostgreSQL uch nusxaliga nisbatan sezilarli xarajat kamayishi

  Anʼanaviy yuqori ishonchlilikdagi PostgreSQL odatda bitta asosiy + ikkita nusxa (uch nusxa) konfiguratsiyasida joylashtiriladi, jadval maʼlumotlari, indekslar va jurnallar uch nusxada saqlanadi.

  Shuningdek, PostgreSQL standart sozlamada faqat 2 KB dan katta maydonlar uchun yakka qiymat siqishni (TOAST, `pglz` yoki `lz4` ishlata olish) yoqadi; odatiy biznes jadvallaridagi koʻplab kichik qatorlar, qisqa matnlar va indeks sahifalari deyarli siqilmaydi.

  AnyDB jadvallar va indekslarni maʼlumot bloklari sifatida butunlay qatlamli siqadi (issiq qatlamda LZ4, iliq-sovuq qatlamda yuqori siqish nisbatiga ega `mzstd` va ulashilgan lugʻatni qoʻllab-quvvatlaydi), soʻngra xato tuzatish kodlashi (1,5 barobar yoki 1,25 barobar) bilan diskka yoziladi, fon rejimida faqat birta marta birlashtirish talab qilinadi.

  Siqish nisbati va xato tuzatish kodlashi ustunligini hisobga olinganda: hatto biznes asosan katta matn boʻlsa (PostgreSQL allaqachon TOAST siqishini yoqtirgan boʻlsa ham), umumiy disk band qilingan hajmi odatda anʼanaviy uch nusxaning uchdan biridan beshdan birigacha boʻladi; agar asosan kichik qatorlar va koʻplab indekslar boʻlsa, disk band qilingan hajmi hatto beshdan biridan oʻndan birigacha tushadi.

### Bitta ombor chegarasidan oshib, silliq gorizontal kengaytirish

- Boshlanishi juda yengil, hajm keskin oshganda omborni ko'chirish shart emas:

  AnyDB poydevori tabiiy ravishda taqsimlangan boʻlingan (shard) saqlashga asoslangan.

  Osonlikcha yaratilgan mikroomborlar trafik keskin oshganda avtomatik ravishda fragmentlar va tugunlar bo'ylab kengayadi; to'xtatib ajratish yoki boshqa mexanizmga ko'chirish shart emas.

- Holatsiz hisoblash qatlami:

  Barcha doimiy maʼlumotlar obekt saqlash qatlamida konsentratsiya qilinadi, hisoblash tugunlarida faqat istalgan vaqtda tashlanadigan tezlashtiruvchi kesh qoladi.

  Hisoblash tugunlari trafikga qarab istalgan vaqtda oshirib-kamaytiriladi; kutilmagan ishlamaslikda ham mahalliy diskni qutqarish shart emas, ijarasi muddati (standart 15 soniya, sozlash mumkin) tugagach boshqa tugunlar avtomatik olib qoʻyadi, xatolangan tranzaksiyalar yoʻqotilmaydi.

- Iliq kengaytirishni qoʻllab-quvvatlaydi:

  Saqlash tugunlari va saqlash havuzlari toʻliq onlayn, xizmatni toʻxtatmasdan kengaytiriladi, toʻxtatish yoki eski maʼlumotlarni qayta yigʻish talab qilinmaydi.

  Masalan, boshlanish bosqichida 3 ta mashina bilan `2+1` saqlash havuzi qurilgan boʻlsa, maʼlumotlar oʻsishi bilan yangi mashinalar qoʻshilganda, toʻgʻridan-toʻgʻri joy tejovchiroq `8+2` nisbatida yangi havuz oʻrnatiladi, yangi havuz ogʻirligi oshirilganda yangi maʼlumotlar avtomatik yangi havuzga yoʻnaltiriladi.

  Eski mashinalarni chiqarish kerak boʻlganda, eski havuz ogʻirligi 0 ga tushiriladi, fon rejimida avtomatik tezlik chegaralash bilan eski maʼlumotlar yangi havuzga koʻchiriladi va onlayn oʻqish-yozuvlarga yoʻl beradi; boʻshatilgach eski havuz xavfsiz chiqariladi.

- Fonli birlashtirish va onlayn so'rovlarni ajratish:

  Ogʻir disk operatsiyalari (maʼlumotlarni birlashtirish va axrot yigʻish) mustaqil arzon mashinalarga ajratib asinxron ishlatiladi, onlayn soʻrovlarga hisoblash imkoniyati va disk kengligini qoplamaydi, yuqori parallelizm ostida kechikishlar barqarorligini taʼminlaydi.

### Oʻz poydevori runtime va ulanish uxlash

- Oʻz asinxron runtime va tarmoq kutubxonasi:

  Poydevor oʻz [hio](https://atomgit.com/anydb/hio) asosida qurilgan: toʻliq asinxron rejalashtirish, fayl KIR/CHIQ, TCP, UDP, TLS, HTTP va QUIC tarmoq stackini oʻz ichiga oladi, Linuxda standart `io_uring` yoqilgan va avtomatik `epoll` bilan moslashadi.

  Har yadro uchun bitta thread arxitekturasini qoʻllaydi: ish threadlari CPU yadrovlari bilan bittadan-bittaga bogʻlangan, har yadro mustaqil voqealar sikli va xotira havuziga ega, issiq yoʻllardagi yadro orasidagi qulflash musoboqati va kontekst almashtirish yoʻq.

  11 ta turli platformadagi haqiqiy mashina va 103 ta mezonli test ssenariysi taqqoslashida, asosiy Rust asinxron ish vaqtlariga nisbatan o'rtacha tezlik ×1.4 ga oshgan.

- Son-sanoqsiz bo'sh ulanishlar xotirani deyarli egallamaydi:

  Linuxda oʻlchangan: 20,000 ta boʻsh TCP ulanish faqat 311,2 KiB yagona xotirani band qiladi, har bir ulanish 15 baytga teng.

  Ulanish boʻsh turganda tizim uning oʻqish-yozuv keshlarini va ijro kontekstini chiqaradi, faqat kichik belgini portda tinglash holida qoldiradi, xotira sarfini davom ettirmaydi.

  Uzoq vaqt harakatsiz ulanishlarda sessiya holati qoʻshimcha birlashtirib qutiladi; boʻshalgan fizik xotira muntazam tartibga solinib operatsion tizimga qaytariladi.

  Mijoz yangi soʻrov yuborganda, tizim zahoti uygʻonib holatni tiklaydi, biznes uchun sezilmas.

## Tez tanishuv

Docker orqali bitta buyruk bilan doimiy hajmli (persistent volume) bitta tugunli instantsni ishga tushirish (parolni oʻz parolingizga almashtiring):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Qoʻshimcha mahalliy ishlab chiqish, salomatlik tekshiruvi va Compose orkestratsiyasi — [Ishlab chiqish muhiti](./deploy/dev.md); ishlab chiqarishda hamyonli binary oʻrnatish va yuqori ishonchlilik klasteri — [Ishlab chiqarish klasteri](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` faqat standart PostgreSQL parolini belgilash uchun ishlatiladi; agar S3 obyekt saqlash tizimiga kirish kalitlarini ham dastlabki sozlash kerak boʻlsa, [Dastlabki sozlash va maʼlumotnomalarni boshqarish](./deploy/init.md) boʻlimini koʻring.

## Hujjatlar navigatsiyasi

- [Arxitektura umumiy koʻrinishi](./arch/overview.md): butun stek qatlamlari boʻyicha joylashuv, koʻp tenantli boshqaruv va har bir qatlamdagi bir jarayon ichida integratsiya mexanizmlari.
- [Obyekt saqlash qatlami](./arch/storage.md): S3 protokoliga moslik, erasur kodlash, qatlamli siqish, issiqlik kengaytirish, konsensusli yoʻnalish va yana diskka bevosita yozish.
- [Munosabatli maʼlumotlar bazasi qatlami](./arch/db.md): PostgreSQLʼga moslik, obʼyektlarga yoʻnaltirilgan saqlash uchun kalit-qimmatli dvigatel, ikki bosqichli kesh, holatsiz hisoblash va taqsimlangan tranzaksiyalar.
- [Funksiya ish vaqti va qoʻshimcha xizmatlar](./arch/runtime.md): ichki `workerd` funksiya ish vaqti, taqsimlangan rejalashtirilgan vazifalar, elektron pochta, sertifikatlar va domen nomlarini aniqlash.
- [Ishlab chiqish muhiti](./deploy/dev.md): Docker yordamida bir tugunli tezkor ishga tushirish, doimiy saqlashni tekshirish, koʻp tashkilotli boshqaruv va Compose orkestratsiyasi.
- [Onlayn klaster](./deploy/cluster.md): Linux ikkilik oʻrnatish paketi va systemd orqali joylashtirish, uch tugunli yuqori mavjudlik va saqlash–hisoblash ajratilgan klaster.
- [Dastlabki sozlash va maʼlumotnomalarni boshqarish](./deploy/init.md): bir tugunli parol, barcha dvigatellarni dastlabki sozlash (PostgreSQL va S3 kalitlari) hamda ildiz administratorni tiklash.
- [Boshqaruv qatlami vazifalar bo‘linishi va tokenlar](./deploy/control.md): ma’lumotlar bazasi va HTTP interfeysi vazifalar bo‘linishi, mahalliy rollar asosida ruxsat berish va yagona token modeli.
- [PostgreSQLʼni yoqish va huquqlar](./pg/provision.md): koʻp tashkilot va koʻp maʼlumotlar bazasi boshqaruvi, rollarga huquqlar berish hamda ichki kengaytmalar.
- [Valkey’ni ishga tushirish va ruxsat berish](./valkey/provision.md), jumladan [ulashish va o‘qish-yozish](./valkey/usage.md), [Lua skriptlarini bajarish](./valkey/lua.md), [faqat o‘qish nusxalari](./valkey/replica.md) va [foydalanish hajmini tekshirish](./valkey/metering.md).
- [Obyekt saqlashni yoqish va joylashtirish](./storage/provision.md): saqlash havzalari, kirish kalitlari, mijozlarni ulash va onlayn kengaytirish.
- [Funksiya ish vaqtini yoqish va joylashtirish](./fn/provision.md): funksiyalarni eʼlon qilish, triggerlar orqali chaqirish va jarayon ichidagi bogʻlanish.
- [Konfiguratsiya fayllari boʻyicha maʼlumotnoma](./deploy/config.md): `node.nt` va har bir tanlanadigan rolning `.nt` fayllari hamda atrof-muhit oʻzgaruvchilari toʻliq tushuntirishlari.
- [Domen nomlarini aniqlash](./dns/provision.md): avtoritetli zonalar va yozuvlar, elektron pochta uchun dinamik sintezlangan yozuvlar.
- [Sertifikatlarni avtomatlashtirish](./cert/provision.md): ACME orqali avtomatik berish va yangilash, issiq yuklash hamda koʻp tomonlama push.
- [Elektron pochta xizmati](./mail/provision.md): elektron pochta domenini yoqish, DKIM, routing orqali yoʻnalish va xabar yuboruvchi hisoblar.

## Manba kodi asosida qurish

Agar rollar asosida ikkilik hajmini qisqartirish yoki yadro ishlanishida ishtirok etish kerak boʻlsa, `anydb` ochiq manbali repozitoriyani bevosita klonlab qurishingiz mumkin (oldindan Rust asboblar zanjiri va [Bun](https://bun.sh) ni oʻrnatish):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Qulflangan versiyadagi mustaqil workerdʼni olish (ilova ish maydoni bogʻliqliklarini tahlil qilish uchun zarur)
./sync.js

# Server qismini (anydbd) va komanda satri vositasini (anydb) qurish
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Standart qurilish tarkibiga PostgreSQL, S3, obyekt saqlash, taqsimlangan kalit-qimmat, konsensus, rejalashtirilgan vazifalar, domen nomlarini aniqlash va elektron pochta imkoniyatlari kiradi, Bazel oʻrnatish shart emas. Agar serverless funksiya ish vaqtini (`workerd`) ham qoʻshib kompilyatsiya qilish kerak boʻlsa, Bazel oʻrnatilgach, `worker_workerd` xususiyatini yoqish kifoya.

Rollar kombinatsiyasi bo'yicha mustaqil qurish misollari:

```sh
# Faqat saqlash poydevorini (obyektlar, kalit-qiymat, konsensus va siqib jamlash) qurish
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Faqat PostgreSQL va S3 shlyuzini qurish
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Agar ishlab chiqishda ishtirok etish va test toʻplamini ishga tushirish kerak boʻlsa, `./init.sh` orqali umumiy ishlab chiqish skriptlarini oʻrnating, soʻngra `./test.sh` ni ishga tushiring; qurishdan oldin `./sync.js --dry-run` yordamida ish maydoni katalogini oldindan tekshirish ham mumkin. Ish maydonini tekshirish, modullar boʻyicha testlar va oflayn qurish haqida qoʻshimcha maʼlumotni [Yagona repozitoriyda qurish va testlash](https://atomgit.com/anydb/anydb/blob/main/BUILD.md) boʻlimida topasiz.

## Bogʻliq depolar va qoʻshimcha materiallar

- [Docker Hub rasmiy obraz](https://hub.docker.com/r/anydb/anydb): Linux AMD64 va ARM64 ikki arxitektura uchun oldindan tayyorlangan obrazlar.
- [Konteyner orkestratsiyasi va bitta bosishda rivojlantirish muhiti](https://github.com/anydb-run/docker): yagona tugun va ikki maʼlumotlar bazali rivojlantirish orkestratsiyasi, native PostgreSQL taqqoslash muhiti va veb konsol.
- [Moslik test toʻplami](https://atomgit.com/anydb/compat): haqiqiy drayverlar va ochiq manbali ilovalar uchun uchdan uchga moslikni tasdiqlash.
- [Performansiya baholash ish joyi](https://atomgit.com/anydb/bench): YCSB, TPC-H va obyektli saqlash aralash yuk mezon testlari.
