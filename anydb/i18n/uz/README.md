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

  Istalgan vaqtda yaratiladigan, uzoq muddat uxlaydigan cheksiz mikrobazalar oldida na qurilma, na hisob-kitob yurmadi.

- Texnik xizmat ko'rsatish murakkabligi yuqori:

  Rivojlantirish sarflashlari tobora kamayib borayotgani bilan «bir gap bilan saytm qilish» odatga aylandi.

  Aqlli agentlar uchun muhit qurish, kalitlarni sozlash – yangi texnik xizmat sarflashiga aylanmoqda.

  Ma'lumotlar bazasi, obyekt saqlash, domen, sertifikat, email va tayinlangan vazifalar – va hamma narsa, va hamma narsa.

  Ko'plab xizmatlar bir-biridan mustaqil ishlaydi, nazorat qilish sarflashi yuqori.

- Kengaytirish imkoniyatlari cheklangan:

  [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) kabi yechimlar SQLite va obyekt saqlash asosida qurilgan – yengil boshlasa-da, yagona baza hajm chegi faqat 10 GB, yozish esa yagona nuqta orqali ketma-ket amalga oshiriladi.

  Birorta tashlab-yaratilgan ilovaning trafikida yoki ma'lumotlarida portlash bo'lsa, tez orada hajm va unumdorlik arxitektura to'sig'iga to'qnaydi.

Yangi davr – yangi arxitektura talab etadi.

AnyDB shu uchun yaratilgan, Rust asosida nol dan boshlab qurilgan.

## Texnik arxitektura

AnyDB = obyekt saqlash + ma'lumotlar bazasi + serverless funksiyalar runtime + tayinlangan vazifalar + email serveri + sertifikatlar avtomatlashtirilgan so'rov + domen tahlili + …

### Obyekt saqlash qatlami

Obyekt saqlash qatlami butun tizimning doimiy saqlash asosi bo'lib, peer-to-peer tugunlar dizaynidan foydalanadi, tashqi xizmatlarga tayanmasdan konsensusni o'rnata oladi, erasure coding va qatlamli shaffof siqish asosida ma'lumotlarni saqlaydi, xizmatni to'xtatishsiz onlayn issiq kengaytishni qo'llab-quvvatlaydi.

#### S3 protokolga moslik

- Standart interfeyslar kutubkadan chiqqanday tayyor:

  Tashqariga to'g'ridan-to'g'ri S3 protokolga mos, imzo asosidagi tasdiqlash, bo'laklab yuklash, versiya nazorati, server tomonda shifrlash, kirish siyosati, cross-origin sozlamalari va hayot sikli bo'yicha avtomatik muddati tugashi tozalashni qo'llab-quvvatlaydi.

  Mavjud barcha tillardagi S3 mijozlari va asboblari hech qanday o'zgartirishsiz to'g'ridan-to'g'ri ulanadi.

- Kichik va katta obyektlar uchun birikma optimallashtirish:

  Kichik obyektlar yozishdan oldin avtomatik pakatlantirilib birlashtiriladi – massaviy kichik fayllar indeksni yorib yubormasligi uchun; katta obyektlar uchun oqim o'qish-yozishdan foydalaniladi – butun fayl xotirada saqlanmaydi.

  Saqlash kovagi va obyekt metama'lumotlari taqsimotli kalit-qimmat qatlamini qayta ishlatadi, haqiqiy ma'lumot bloklari to'g'ridan-to'g'ri obyekt saqlash qatlamiga tushadi.

#### Erasure Coding saqlash

- Klaster o'lchamiga qarab moslashuvchan sozlash:

  Erasure Coding bir ma'lumotni `K` ta ma'lumot blokiga bo'ladi, keyin `M` ta tekshiruv blokini hisoblaydi – jami `K+M` ta bo'lak, ular turli tugunlarga yoki qattiq disklarga tarqatib saqlanadi.

  Ma'lumot bloki bo'lmasin, tekshiruv bloki bo'lmasin – bir vaqtda `M` tadan ortiq bo'lak buzilmagani qolgani ma'lum, qolgan istalgan `K` ta bo'lakdan asl ma'lumot to'liq qayta hisoblanadi.

  Masalan, `2+1` jami 3 ta bo'lak – istalgan 1 tasi buzilsa, qolgan 2 tasidan tiklanadi; `4+2` jami 6 ta bo'lak – bir vaqtda istalgan 2 tasi buzilsa ham to'liq tiklanadi.

  Yagona serverda standart to'g'ridan-to'g'ri yozish (`1+0`), qo'shimcha zaxira yo'q.

  Klaster tugunlari qancha ko'p bo'lsa, tekshiruv bloklari shuncha ko'p ma'lumot bloklariga tarqaladi va birlik foydali saqlash sarflashi pastlaydi.

  3 tugunli kichik klaster uchun `2+1` sozlash mumkin – faqat 1.5 barobar joy yetarli, uch karra nusxadan 50% kamroq disk; 6 disk yoki undan ko'p uchun `4+2` – xuddi shu 1.5 barobar joyni band qilib 2 ta disk bir vaqtda ishdan chiqqanini ham qabul qila oladi; 10 disk yoki undan ko'p bo'lgan katta klasterlar uchun `8+2` yoki `16+4` – faqat 1.25 barobar joy, uch karra nusxadan 58% va undan ko'p kamroq disk.

- Sehrak diskni o'tkazib yuborish va parallel o'qish:

  Tizim har bir qattiq diskning salomatligini haqiqiy vaqtda kuzatadi – sekin yoki ishdan chiqqan diskni avtomatik o'tkazib yuboradi.

  O'qishda ko'p disk parallel tortiladi – faqat `K` ta bo'lak to'plangani bilanoq ma'lumot to'liq qayta tuziladi, bitta sekin disk umumiy javobni sekinlatmaydi.

- Fon rejimida o'z-o'zini tiklash va avtomatik yo'l berish:

  Fon rejimida muntazam tekshiruv o'tkazib, buzilgan yoki yo'qolgan ma'lumot bo'laklari tuzatiladi.

  Onlayn o'qish-yozish band bo'lsa, tiklash vazifasi avtomatik sekinlab, biznes trafigiga yo'l beradi – tizim bandligini raqobatga chiqmaydi.

#### Qatlamli shaffof siqish

- Issiq-sovuq darajali siqish:

  Pastki qatlamda to'liq Rust asosida yozilgan `mzstd` (Zstandard) va LZ4 integratsiya qilingan.

  Issiq ma'lumotlar uchun yuqori tezlikda siqish – kechikishni minimallashtirish; iliq va sovuq ma'lumotlar uchun yuqori siqish darajali `mzstd` – umumiy lug'atni qo'llab-quvvatlaydi; ma'lumotlar bazasi yozuvlari, JSON, loglar va matn kabi odatiy ma'lumotlar uchun odatda yana 50% dan 75% gacha joy tejash mumkin.

- Siqib bo'lmaydigan ma'lumotlarni avtomatik o'tkazib yuborish:

  JPEG, PNG, WebP, MP4, GZIP kabi allaqachon siqilgan formatlar va shifrlangan yuqori entropiyali ma'lumotlar avtomatik aniqlanadi – siqib bo'lmasa, aynan shu holida diska tushadi, CPU isrofga kiritilmaydi; siqish samarasi juda kichik bo'lsa, asl ma'lumot avtomatik saqlanadi.

- Qo'shimcha tejalish:

  Erasure Coding shaffof siqish bilan birgalikda an'anaviy siqilmagan uch karra nusxa yechimiga nisbatan, odatiy matn va strukturallashgan ma'lumotlar uchun disk bandi odatda dastlabkining choragini yoki sakkizdan bir qismiga tushadi.

#### Onlayn issiq kengaytish va yumshoq chiqarish

- Yangi havuz onlayn yangilanishi (masalan, `2+1` dan `8+2` ga):

  Mavjud saqlash havuzining `K+M` konfiguratsiyasi disklarga qotirilgan – kengaytirishda eski disklarni yo'qotib qayta hisoblash talab etilmaydi.

  Klaster kichik o'lchamdan kattalashtirilgach, yangi mashinalarni kamroq joy band qiladigan kengroq nisbatda (masalan, `8+2`) yangi havuz sifatida tizimga qo'shish kifoya – tizim barcha yangi tugunlarning onlayn ekanligini, disklar sonining mosligini va manzillar zidagi yo'qligini oldindan tekshirib, atomar onlayn o'tishni amalga oshiradi, butun jarayonda xizmat to'xtatilmaydi.

  Har bir tugun klaster topologiyasidagi o'zgarishlarni fon rejimida doimiy kuzatadi – tugun qo'shilishi, olib tashlanishi yoki manzil o'zgarishi paytida ulanishlar avtomatik issiq yangilanadi, xizmatni qayta ishga tushirish shart emas.

- Og'irlik asosida yangi ma'lumotlarni yo'naltirish:

  Har bir havuz uchun yozish og'irligini mustaqil sozlash mumkin. Yangi havuz onlayn chiqqach og'irlik oshirilsa, yangi ma'lumotlar avtomatik kamroq joy band qiladigan yangi havuzga oqadi, eski ma'lumotlar o'z havuzida qolib odatdagidek o'qiladi.

- Tezlik cheklovi bilan bo'shatish va eski havuzni xavfsiz chiqarish:

  Eski `2+1` havuzni yoki eski mashinalarni chiqarish kerak bo'lsa, eski havuz og'irligini 0 ga olib bo'shatish holatiga o'tkaziladi.

  Fon rejimida tezlik cheklovi ostida eski ma'lumotlar yangi havuzga ko'chiriladi – nuqtadan davom ettirish va kontent tekshirish qo'llab-quvvatlanadi, indeks almashtirilgach eski ma'lumotlar o'chiriladi; parallel yozuvlar bilan to'qnashganda avtomatik yo'l beradi, bo'shatilgach eski havuzni xavfsiz chiqarish yoki eski mashinalarni qaytarish mumkin.

#### Konsensus protokoli va moslikli yo'nalish

- QuePaxa guvoh konsensusi:

  O'zimiz yozgan [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) asosida klaster a'zolari, bo'laklar tegishliligi va asosiy-zaxira almashinuvi boshqariladi – alohida metama'lumot klasteriga tayanilmasdan.

  Normal holatda bir tarmoq ketma-ket almashtirishi bilan tasdiqlash aniqlanadi; tarmoq tebranishi yoki tugun ishdan chiqishi paytida avtomatik konvergensiya o'tkaziladi, miya bo'linishini oldini oladi.

- MementoHash moslikli yo'nalish:

  [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) asosida bo'laklar tugunlar bo'yicha birdekarta joylashtiriladi – og'ir virtual tugunlar halqasini saqlash shart emas.

  Yangi tugun qo'shilishi yoki o'chirilishi faqat ta'sirlangan kichik qism ma'lumotlarni ko'chiradi – kengaytirish tarmoq bo'ylab katta miqdorda ma'lumot ko'chirishiga olib bormaydi.

#### Mahalliy katalog va Linux qattiq disk to'g'ridan-to'g'ri yozish

Rivojlantirish va yengil deploy uchun mahalliy katalogga to'g'ridan-to'g'ri o'qish-yozish – kutubkadan chiqqanday tayyor.

Linux ishlab chiqarish klasteri to'g'ridan-to'g'ri qattiq disklarni boshqarib, fayl tizimidan o'tish orqali qo'shimcha xarajatlarni kamaytiradi.

### Relatsion ma'lumotlar bazasi qatlami

Ob'yektlar saqlash qatlami ustida PostgreSQL bilan tabiiy moslashuvchan taqsimlangan relatsion ma'lumotlar bazasi quriladi — bu yakka tizim yengilligi va gorizontal kengaytirish imkoniyatini bitta tizimga uyg'ulaydi.

#### PostgreSQL bilan moslik

- Tabiiy protokol va ekotizim mosligi:

  PostgreSQL simm protokoliga to'g'ridan-to'g'ri mos: `psql` va turli tildagi mavjud driverlar orqali uzluksiz ulanish mumkin, biznes kodini qayta yozish talab qilinmaydi.

  To'liq tranzaksiyalar, so'rov optimizatsiyasi, onlayn jadval o'zgartirish va logik replikatsiya qo'llab-quvvatlanadi; mustaqil asosiy baza sifatida ishlashdan tashqari, mavjud PostgreSQL logik replikatsiya oqimiga obuna bo'lib, zaxira nusxa olish, faqat o'qish uchun oqim yo'naltirish yoki silliq migratsiya amalga oshirilishi mumkin.

- Tayyor holatdagi ichki qo'shimchalar:

  Quyidagi keng ishlatiladigan PostgreSQL qo'shimchalari Rust orqali qayta yozilgan va dvigatelga to'g'ridan-to'g'ri ichki qilib joylangan — tashqi dinamik kutubxonalarni o'rnatish talab qilinmaydi, `CREATE EXTENSION` ni bajarsangiz kifoya:

  - [pgvector](https://github.com/pgvector/pgvector): vektor saqlash va o'xshashlik qidiruv, aqlli agentlar xotirasi va semantik qidiruv uchun.
  - [pg_cron](https://github.com/citusdata/pg_cron): ma'lumotlar bazasiga ichki jadalashgan vazifalar, standart Cron sintaksisi orqali muntazam SQL bajarish.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): uch grammatikaga asoslangan matn taqribiy moslash va o'xshashlik qidiruv.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): hash, shifrlash va kriptografik xulosa kabi odatiy shifrlash/dekodlash funksiyalari.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): turli standart formatdagi global noyob identifikator (UUID) larni generatsiya qilish.
  - [citext](https://www.postgresql.org/docs/current/citext.html): kichik/katta harflarni farqlamaydigan simvol qatori turi, ko'pincha elektron pochta va foydalanuvchi nomlari uchun ishlatiladi.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): ko'p tilli belgilardan urg'um belgilarini olib tashlash, birlashtirilgan qidiruv uchun qulay.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): simvol qatorlari tahrir masofasi va talaffuz yaqinligini hisoblash.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): bitta ustunda yengil kalit-qiymat juftliklar to'plamini saqlash.

  Shuningdek, dvigatel xitoy tili va ko'p tilli to'liq matn qidiruvni tabiiy qo'llab-quvvatlaydi, bir vaqtda tabiiy C kengaytirish moslik qatlamini taqdim etadi — talabga ko'ra tashqi PostgreSQL qo'shimchalari yuklanishi mumkin.

#### Ob'yektlar saqlash ustiga qurilgan kalit-qiymat dvigateli

- Ob'yektlar saqlashga yo'naltirilgan taqsimlangan dvigatel ([SlateDB](https://github.com/slatedb/slatedb) asosida):

  An'anaviy ma'lumotlar bazalari jadval va indekslarni to'g'ridan-to'g'ri mahalliy fayllar to'plami sifatida yozadi, yakka tizim sig'imi va fayl desektori soni cheklovlariga duch keladi.

  AnyDB [SlateDB](https://github.com/slatedb/slatedb) yondashuviga asoslanib, taqsimlangan LSM dvigatelini ob'yektlar saqlash qatlami ustiga to'g'ridan-to'g'ri quradi: yozish avval oldinga yoziladigan jurnaldan o'tadi, ma'lumotlar diskga tushirilgach o'zgarmas tartiblangan ma'lumot fayllari va versiya ro'yxati hosil bo'ladi, ularning barchasi ob'yektlar saqlash qatlamiga joylashtiriladi.

  An'anaviy uch nusxali taqsimlangan ma'lumotlar bazasiga (ma'lumotlar uch nusxada saqlanadi, uchala nusxa har biri alohida qayta birlashtiriladi) nisbatan, to'g'ridan-to'g'ri ob'yektlar saqlash qatlamiga tushirish tabiiy ravishda xato tuzatish kodlashi va shaffof siqish afzalliklarini meros qilib oladi — disk bandida yarmidan ortiq tejash mumkin bo'ladi, shuningdek ko'p nusxali qayta birlashtirish ortidan keladigan qo'shimcha yozish va hisoblash resurslari bekor qilinadi.

  Fon rejimda ma'lumot fayllarini birlashtirish va axrot tozalash bir marta bajariladi hamda mustaqil `anydb-compactd` jarayonga ajratilib, arzon qurilmalarga asnosiy rejimda joylashtirilib bajarilishi mumkin — onlayn so'rovlarning CPU va disk kengligini bosib olmaydi.

- Ob'yektlar saqlash va ma'lumotlar bazasi dvigateli uyg'uni, uzoq masofali qo'ng'iroq xarajatlarini olib tashlaydi:

  Bozorda keng tarqalgan «ma'lumotlar bazasi + bulut ob'yektlar saqlash» yechimlarida har bir jurnal diskga tushishi yoki sovuq ma'lumotlarga qaytish HTTPS orqali tashqi S3 xizmatiga qo'ng'iroq qilishni talab qiladi: domen yechish, shifrlash qo'li berish, imzo autentifikatsiyasi va shlyuz yo'naltirish orqali o'tiladi — bir marta qo'ng'iroq odatda 10 dan 50 millisekundgacha davom etadi, uzoq dumi ko'pincha 50 dan 150 millisekunddan yuqoricha bo'ladi, yuqori chastotali yozish esa sezilarli API qo'ng'iroq hisoblarini keltirib chiqaradi.

  AnyDB ob'yektlar saqlashni va ma'lumotlar bazasi dvigatelini bitta tizimga joylashtirdi, tashqi S3 shlyuz zanjirini to'liq atfildan o'tkazadi:

  Yakka tizim yoki saqlash-hisob aralashlashuvli turlarda ma'lumotlar bazasi dvigateli bir xil jarayon ichida to'g'ridan-to'g'ri ob'yektlar saqlash qatlamini chaqiradi — tarmoq serializatsiya xarajatsiz, to'g'ridan-to'g'ri mahalliy NVMe o'qish-yozish orqali, bir marta borib-kelish 0.1 dan 0.5 millisekund darajasida.

  Ko'p turli klasterlarda hatto turli ma'lumotlar orasida o'qish-yozishda turlar o'rtasida yengil QUIC ikkilik uzoq aloqa kanali orqali to'g'ridan-to'g'ri muloqot olib boriladi (ichki tarmoqda standart ravishda shifrsiz to'g'ridan-to'g'ri uzatish CRC32C tekshiruv bilan, tashqi tarmoqqa o'tishda talabga ko'ra ikki tomonlama TLS shifrlash va autentifikatsiya yoqiladi) — lokal tarmoqda borib-kelish odatda 0.5 dan 2 millisekund atrofida.

  Umumiy hisob-kitobga ko'ra, tashqi bulut ob'yektlar saqlash arxitekturasiga nisbatan AnyDB tranzaksiya jurnali sinxron diskga tushirish va sovuq so'rovlar uchun qaytish shu ikkita asosiy yo'l bo'yicha kechikishni odatda 10 dan 50 barobar kamaytiradi (bir necha o'n millisekunddan sub-millisekund yoki 1-2 millisekundgacha), shu bilan birga tashqi ob'yektlar saqlashning har qo'ng'iroq uchun to'lovlarini to'liq bekor qiladi.

  8 yadroli YCSB benchmark'da amaliy o'lchovda boshidan oxirigacha SQL nuqta qidiruv median kechikishi taxminan 0.13 millisekund, o'qish-yozish aralash yukda median kechikishi taxminan 0.86 millisekund — umumiy javob mahalliy ma'lumotlar bazasi darajasiga yaqin.

#### Ikkilamli aralash kesh va talabga ko'ra sovuq o'qish

- Hafiza va mahalliy disk ikkilamli aralash kesh ([foyer](https://github.com/foyer-rs/foyer) asosida):

  Ob'yektlar saqlashning past xarajati va cheksiz sig'imi hamda mahalliy ma'lumotlar bazasidagidek past kechikishga birga erishish uchun dvigatel [foyer](https://github.com/foyer-rs/foyer) asosida yadro har biri uchun bloksiz ikkilamli aralash keshni amalga oshirdi.

  Birinchi daraja hafizadagi `S3-FIFO` kesh, ikkinchi daraja mahalliy NVMe zonal disk keshdan foydalanadi, shuningdek chastota filtri orqali faqat takroran kiriladigan issiq ma'lumot bloklari diska tushiriladi — tasodifiy katta jadval skanlashi issiq keshni bo'shatib yubormasligi uchun.

  Bir xil ma'lumot blokiga bir vaqtda bo'lgan qaytish so'rovlari avtomatik birlashtirilib takrorlanishdan himoyalanadi, bu issiq nuqta xarob bo'lishi keshni buzishining oldini oladi.

- Mayda darajadagi talabga ko'ra sovuq o'qish:

  Sovuq so'rov keshga tushmasa, butun ma'lumot faylini yuklab olish talab qilinmaydi.

  Nuqta qidiruv standart 16 KB ma'lumot bloki (4 KB dan 64 KB gacha sozlanadigan) aniq diapazon bo'yicha olinadi, sovuq fayl oxiridagi birinchi o'qishda indeks va filtrlar 64 KB birlashtirilgan ko'rinishda qaytariladi.

  Kenglik skanerlash qo'shni bloklarni avtomatik ravishda 1 MB gacha bo'lgan uzluksiz o'qishlarga birlashtiradi, bu sovuq yo'lga tashlash kechikishi va ketma-ket o'tkazish qobiliyatini muvofiqlashtiradi.

#### Holisiz hisoblash va doimiylik kafolatlari

- Hisoblash qatlam holisiz, istalgan vaqtda kengaytirish yoki kamaytirish mumkin, nosozlik yuk bo'lmaydi:

  Ulanish va so'rovlarni bajaroqchi SQL shlyuz to'liq holisiz, mahalliy muhitda hech qanday doimiy ma'lumot saqlamaydi, trafikka qarab tugunlar istalgan vaqtda ko'paytirilishi yoki kamaytirilishi mumkin.

  Shard o'qish-yozishni ta'minlovchi kalit-qiymat hisoblash tugunlari ham mahalliy diskda hokimiy ma'lumotlarni saqlashga tayanmaydi: xotiradagi yozish buferi va ikki bosqichli kesh faqat istalgan vaqtda tashlab yuboriladigan tezlashtirish qatlamlari bo'lib, tugunlar faqat ijara asosidagi eksklyuziv huquq orqali shardlarni xizmat qiladi.

  Har qanday hisoblash tuguni kutilmagan quvvatsizlanish, to'xtatilish yoki to'g'ridan-to'g'ri o'chirilganda ham, qo'lda qutqarish yoki mahalliy diskni nusxalash talab qilinmaydi.

  Eski tugun ijarasining muddati tugaganda (standart 15 soniya, kerak bo'lsa sozlash mumkin) yoki faol to'xtatish va o'tkazib berishdan so'ng, klasterdagi boshqa tugunlar shardni avtomatik ravishda o'z zimmasiga oladi: avval ob'ektlarni saqlash qatlamida epoxa raqamini atomar ravishda oshirib to'siq o'rnatadi, bu orqali eski tugundan qolgan kechikishli yozishlarni to'g'ridan-to'g'ri rad etib, split-brain holatini oldini oladi; so'ng ob'ektlarni saqlashdan eng so'nggi manifestni o'qib, diskka yozilmagan jurnallarni qayta ijro etadi va xizmatni tezda tiklaydi.

- Doimiylik kafolati (tasdiqlangan tranzaksiyalardan nol yo'qotish):

  Relyatsion ma'lumotlar bazasidagi barcha tranzaksiya commitlari — bir shard yoki ko'p shard bo'lsa ham — majburiy ravishda sinxron guruh commit yo'li orqali amalga oshiriladi: ko'plab parallel tranzaksiyalarning oldindan yozilgan jurnallari partiya shaklida birlashtiriladi, ob'ektlarni saqlash qatlamiga doimiy yozish va tasdiq olingunicha mijozga commit muvaffaqiyati qaytarilmaydi.

  Ko'p tugunli klasterda jurnallar pastki ko'p maishina yechimiga doimiy yoziladi; mijoz `COMMIT` muvaffaqiyatini olgan holda, hisoblash tuguni keyingi millisekundda quvvatsizlangan bo'lsa ham, tasdiqlangan ma'lumotlar hech qachon yo'qolmaydi (nol ma'lumot yo'qotish), tasdiqlanmagan tranzaksiyalar esa nosozlik tiklanishidan keyin avtomatik ravishda orqaga qaytadi.

  Pastki kalit-qiymat dvigateli ham tanlovli asinxron partiya yechim rejimini saqlab qoladi, bu juda qisqa vaqt oralig'idagi ma'lumot yo'qotishga tahamul qilib, chekregacha o'tkazish qobiliyatini qo'ydigan kesh turli senariyolar uchun talab bo'yicha tanlash imkonini beradi, standart SQL tranzaksiyalar esa doimiy ravishda sinxron yechimni qat'iy kafolatlaydi.

#### Taqsimlangan tranzaksiya amalga oshirilishi

- Markazlashgan vaqt manbai yo'q va ko'p versiyali snaphotlar:

  AnyDB mustaqil markaziy vaqt manbai serveriga tayanmaydi, bu markaziy yagona nuqta chekanish va tugunlararo vaqt damgasi olish uchun qo'shimcha tashriflarni oldini oladi.

  Har bir tugun gibrid mantiqiy soat (HLC) orqali global monoton o'suvchi versiya vaqt damgasini yaratadi, barcha ma'lumotlar kalit va vaqt damgasi bo'yicha ko'p versiyali saqlanadi, o'qish so'rovlari to'g'ridan-to'g'ri mos snaphot versiyasini o'qiydi, o'qish va yozish o'zaro to'smasdan ishlaysdi.

- Mahalliy yozish buferi va yengil saqlash nuqtalari:

  Tranzaksiya bajarilish davridagi o'zgarishlar avval mahalliy qoplamada buferlanadi, commit'gacha pastki saqlash qatlamiga ifloslanmaydi.

  Ichki `SAVEPOINT` va mahalliy orqaga qaytarish faqat mos qo'sh tranzaksiya o'z o'zgarishlarini bekor qiladi, sarflov qo'sh tranzaksiya o'zgarish hajmiga proporsional bo'lib, murakkab biznes logikasi va istisno boshqaruvi uchun mos.

- Bir shard nol koordinatsiya tez yo'li:

  Katta ko'pchilik yagona baza yoki yagona shard tranzaksiyalari murakkab ikki bosqichli commit boshlashni talab qilmaydi.

  Commit paytida barcha o'zgarishlar yagona shardga to'g'ri kelganda, dvigatel shard ichida yozish to'qnashuvlari va oldingi shartlarni ketma-ket tekshiradi, yagona sinxron guruh commit jurnal yozuvi orqali atomar ravishda amalga oshiriladi, qo'shimcha tranzaksiya holati yozuvlari va tugunlararo koordinatsiya sarflovlar bo'lmaydi.

- Ko'p shard talab bo'yicha ikki bosqichli commit:

  Bitta tranzaksiya bir vaqtda bir nechta shardni o'zgartirganda, asosiy kalit yagona atomar commit nuqtasi sifatidagi ikki bosqichli commit'ga avtomatik ravishda ko'tariladi:

  Birinchi bosqich (tayyorlash): barcha ishtirokchi shardlarga doimiy niyat qulflari (asosiy kalit joylashuvi va muddati o'tish vaqtini saqlaydigan) va kutilayotgan yozuvlar parallel yoziladi va sinxron ravishda diskga yoziladi; istalgan shard to'qnashuvni aniqlasiganda darhol to'xtatiladi va niyat qulflari tozalanadi.

  Ikkinchi bosqich (asosiy kalit atomar commit): asosiy kalit joylashgan shardga tasdiqlangan holat va commit vaqt damgasi yoziladi va sinxron ravishda diskga yoziladi. Bu bosqich bir marta muvaffaqiyatli bo'lganda, butun taqsimlangan tranzaksiya atomar ravishda amalga oshirilgan deb e'lon qilinadi; koordinatsiya tuguni shu paytda qulaganda ham, keyingi qolgan niyat qulflarini o'qigan so'rovlar asosiy kalit holatini avtomatik so'raydi, commit'ni oldinga suradi yoki muddati o'tgan qulflarni tozalaydi.

  Uchinchi bosqich (qo'shni shardlarda amalga kirish): boshqa ishtirokchi shardlardagi niyat qulflari rasmiy ma'lumot versiyalariga aylantiriladi va qulf yozuvlari tozalanadi.

- To'liq ajratish darajalari va pessimistik qator qulflari:

  PostgreSQL standartidagi `READ COMMITTED` (standart, har bir operatoriyasida eng so'nggi tasdiqlangan snaphot o'qiladi), `REPEATABLE READ` (tranzaksiya darajadagi snaphot ajratishi) va taqsimlangan `SERIALIZABLE` (commit paytida o'qish to'plami va predikat epoxasini tekshiradi, yozish burilishini oldini oladi) ajratish darajalari qo'llab-quvvatlanadi.

  Shuningdek, `SELECT ... FOR UPDATE` va `FOR SHARE` pessimistik qator qulflari qo'llab-quvvatlanadi, yuqori raqobatli issiq qatorlarni yangilash to'g'ridan-to'g'ri navbatda qulf olish uchun kutadi, optimistik qayta urinishlar bo'sh aylanishini oldini oladi.

#### Cheksiz ma'lumotlar bazalari va jadvallari

Qo'shilgan PostgreSQL'da har bir baza yoki jadval yaratilganda, fayl tizimida yangi papka va bir nechta fizik fayl yaratiladi, tizim kataloglari nusxalanadi, bu bir necha MB disk hajmi va sezilarli doimiy xotira hamda fayl qo'llab-quvvatlashlari bilan band bo'ladi; o'n minglab baza yaratilsa tugun yulib yuboradi.

AnyDB'da har bir tashkilot, baza va jadval yagona tartiblangan kalit fazosidagi yengil raqamli oldin qiymat bo'lib, barcha qator ma'lumotlari, indekslar va tizim kataloglari yagona kalit-qiymat kodlashda saqlanadi.

Baza va jadval yaratish fizik fayl yaratmaydi, mustaqil jarayon yoki doimiy xotira havuzini ajratmaydi: yangi bo'sh tashkilot yoki baza yaratilganda diskda faqat taxminan 1 KB metama'lumot qo'shiladi; yangi bo'sh jadval yaratilganda faqat bir necha yuz bayt jadval tuzilishi metama'lumoti qo'shiladi.

Ishlash davridagi metama'lumotlar va ma'lumot bloklari talab bo'yicha yuklanadi, bo'sh turganda avtomatik ravishda chiqarib tashlanadi. Klasterda millionlab agent tomonidan yaratilgancha uzoq vaqt uxlaganda ham, so'rov bo'lmaganda xotira bandi deyarli nol, so'rov bo'lganda darhol javob beradi, biznes haddan tashqari o'sganda yagona pastki shard mexanizmi avtomatik ravishda gorizontal kengaytiradi.

#### Uzoq muddatli rejalashtirish

Keyingi bosqichda yagona poydevor asosida Valkey, MariaDB va Oracle protokollari qo'llab-quvvatlashi kengaytiriladi.

Bu bir nechta ma'lumotlar bazasini bir jarayonga solish emas, balki pastki yechim dizaynidan kelib chiqadi:

- Protokol va saqlash boshqaruvi yechim:

  Ob'ektlarni saqlash, taqsimlangan tranzaksiya kalit-qiymati, indekslar, to'liq matn qidiruv hamda universal SQL so'rov rejasi va ijrochi, barchasi aniq ma'lumotlar bazasi sim protokollaridan yechilgan.

  Yangi ma'lumotlar bazasi protokolini ulash uchun faqat mos tarmoq protokoli va sintaksis dialekti moslashuvini amalga oshirish kifoya, isbotlangan saqlash va ijro yadrosi to'g'ridan-to'g'ri qayta ishlatiladi.

- Yagona ko'p ijarachi va kalit fazosi ajratilishi:

  Tarmoq dinamoasi, tashkilotlar ajratilishi, ruxsat tekshiruvi va real vaqtda ishlatish o'lchovi dasturidan boshlab dvigatel turi bo'yicha abstraktlashtirilgan, har xil protokollar mustaqil kalit fazosi oldin qiymatida ma'lumot saqlaydi, o'zaro aralashmaydi.

  Kelajakda bir nechta ma'lumotlar bazasi protokollari yoqilganda ham faqat yagona saqlash klasteri va texnik xizmat tizimini boshqarish kifoya, har bir ma'lumotlar bazasi uchun alohida joylashtirish va zaxira yaratish shart emas.

### Serversiz funksiya ijro qatlami

Cloudflare ochiq dvigateli [workerd](https://github.com/cloudflare/workerd) serversiz funksiya runtimei sifatida integratsiya qilingan, JavaScript va WebAssembly kodini to'g'ridan-to'g'ri ishlashni qo'llab-quvvatlaydi, agentlar va dasturchilar biznes logikasini to'g'ridan-to'g'ri ma'lumot yoniga joylashtirish imkonini beradi.

- Yagona jarayon to'g'ridan-to'g'ri ma'lumotlar bazasi, ob'ektlarni saqlash va pochtaga ulanish:

  Funksiyalar AnyDB yagona xizmat tizimi ichida ishlaydi, ichki bog'lanishlar orqali o'z tashkiloti bazasiga (faqat o'qish yoki o'qish-yozish), ob'ektlarni saqlash idishlariga va pochta yuborish imkoniyatlariga to'g'ridan-to'g'ri murojaat qiladi.

  Biznes kodi tashqi ulanish zanjirlarini va bir qator uchinchi tomon API kalitlarini yig'ishdan xalos bo'ladi, tashqi tarmoq shlyuzlaridan o'tish kechikishlari ham yo'qoladi.

  Shuningdek, shifrlash kalitlarini boshqarish, standart `fetch` so'rovlari va chiqarish tarmoq siyosati nazorati ta'minlanadi.

- Atomar nashr va tranzaksiya hodisa tashlagichi:

  Kod paketlari versiya ro'yxati asosida atomar nashr qilinadi va almashtiriladi, joylashtirishda bog'liq muntazam vazifa sozlamalari avtomatik sinxronlashtiriladi.

  Ma'lumotlar bazasi tranzaksiya outbox asosidagi kirilgan hodisa tashlagich mexanizmi: biznes ma'lumot yozish bir vaqtda bir xil tranzaksiya ichida tashlagich hodisani ro'yxatga oladi, ma'lumot commit va funksiya tashlash qat'iy mosligi ta'minlanadi, yetkazish muvaffaqiyatsiz bo'lsa eksponensial orqaga qaytish bilan avtomatik qayta urinish amalga oshiriladi.

- Ko'p ijarachi ajratilishi va resurs himoya devorlari:

  V8 izolyatsiya sandboxi asosida ishlaydi, har bir yadro uchun parallel ekzemplarlar soni nazorat qilinadi, alohida ekzemplar xotirasi (standart 64 MB) va bitta bajarilish vaqt chegarasi (standart 30 soniya) o'rnaladi, bu orqali nosog'lom skriptlarning tugunni ishdan chiqarishiga yo'l qo'ymaydi.

### Rejalashtirilgan vazifalar qatlami

Taqsimlangan kalit-qimmat bazasi asosida qurilgan yagona ishga tushirish qatlami: bitta mexanizm ma'lumotlar omborining davriy vazifalari va serversiz funksiyalarni rejalashtirilgan faollashtirishini bir vaqtda qamrab oladi, tashqi ishga tushirish tizimini alohida joylashtirish shart emas.

- `pg_cron` va xizmatlararo ishga tushirish bilan mos:

  Ma'lumotlar ombori ichida `pg_cron` 1.6 bilan mahalliy moslik mavjud; standart SQL orqali davriy vazifalar va bir martalik rejalashtirilgan vazifalarni boshqarish hamda ularning bajarilish tarixini ko'rish mumkin.

  Ayni ishga tushirish mexanizmi shuningdek, reja asosida serversiz funksiyalar yoki voqealar oqimlarini bevosita ishga tushira oladi; bu ma'lumotlarni muntazam tozalash, hisobotlarni belgilangan vaqtda umumlashtirish va agentlarni rejalashtirilgan tarzda faollashtirish uchun mos.

- Taqsimlangan takroriy bajarilishdan himoya va nosozliklardan o'z-o'zini tiklash:

  Ishga tushirish holati taqsimlangan kalit-qimmat fragmentlarida doimiy saqlanadi; fragmentlar davri to'sig'i va vazifa ijarasi (standart 30 soniya) bilan birgalikda bajarishni qabul qilish amalga oshiriladi.

  Har bir muddati kelgan vazifa bir vaqt nuqtasida faqat qonuniy asosiy tugun tomonidan bir marta qabul qilinadi; agar bajarish tuguni jarayonda ishdan chiqsa, ijarasi muddati tugagach boshqa tugun uni avtomatik ravishda o'z zimmasiga oladi, shu tariqa na o'tkazib yuborish, na takroran bajarish mumkin emas.

- Voqealarga asoslangan faollashtirish va parallel boshqaruv:

  Ishga tushirish sikli eng erta muddati kelgan vaqtga muvofiq aniq uyqu va uyg'onishni ta'minlaydi; yangi vazifa yozilganda yoki fragmentlar almashtirilganda darhol javob beradi, bu yuqori chastotali bekorchi so'rovlar tufayli CPU sarfini kamaytiradi; shu bilan birga bitta mashinadagi maksimal parallel soni cheklanib, markazlashgan ishga tushirishning quyi tarmoqlarni ishdan chiqarishiga yo'l qo'ymaydi.

### Elektron pochta, sertifikatlar va domen nomlarini aniqlash

"Bitta jumla bilan to'liq veb-saytni ishga tushirish" ssenariysi uchun, kerak bo'lganda yoqish orqali veb-sayt backendi uchun odatiy tarmoq va aloqa infratuzilmasi to'ldiriladi; yagona saqlash tizimi va ko'p iyjorachi ruxsatlar tizimi umumiy foydalaniladi:

- Elektron pochta xizmati: kiruvchi xatlarni qabul qilish va chiquvchi xatlarni yuborish imkoniyatlari kerak bo'lganda yoqiladi, shuningdek serversiz funksiyalar bilan birgalikda elektron pochtani qayta ishlash qo'llab-quvvatlanadi.
- Sertifikatlarni avtomatik olish: domen nomlari uchun TLS sertifikatlarini markazlashgan holda tekshirish, saqlash va tarqatish orqali ko'p domenli HTTPS tizimlarini yuritish soddalashtiriladi.
- Autoritetli domen nomlarini aniqlash: ichki UDP/TCP autoritetli domen nomlarini aniqlash xizmati ma'lumotlar ombori va obyekt saqlash bilan birgalikda sayt hostingini bir joyda amalga oshiradi.

### Ko'p iyjorachili boshqaruv qatlami

Yagona ko'p iyjorachili mexanizm barcha protokollar bo'ylab cho'ziladi va son-sanoqsiz tashkilotlarning bir xil klasterdan xavfsiz foydalanishiga imkon beradi.

- Yengil izolyatsiya:

  Ma'lumotlar makoni va ruxsatlar tashkilot hamda ma'lumotlar ombori bo'yicha ajratiladi; bo'sh tashkilotlar doimiy treddlar va xotirani deyarli egallamaydi.

- Vaqt chegarasi va kvotalar:

  Tashkilot, ma'lumotlar ombori, rol va sessiya darajasida to'rt bosqichli vaqt chegarasi qo'llab-quvvatlanadi, PostgreSQL va S3 resurs kvotalari yagona tarzda nazorat qilinadi.

- Haqiqiy vaqt rejimida o'lchash:

  Tashkilotlar bo'yicha hisoblash, o'qish-yozish va saqlash iste'moli uzluksiz hisoblanadi, bu to'lov tizimi va xarajatlarni taqsimlash bilan bevosita integratsiyalashishni osonlashtiradi.

### Qatlamlar qanday birlashtiriladi

Qatlamli tuzilma ko'plab mikroxizmatlar o'rtasida ma'lumotlarni qayta-qayta uzatishni anglatmaydi. AnyDB ikki mexanizm orqali barcha imkoniyatlarni yagona tizimga birlashtiradi.

- Bir jarayon ichida bevosita ulanish va tugunlararo shaffof almashtirish:

  Bitta mashinada joylashtirilganda, qatlamlar bir jarayon ichida bevosita o'zaro chaqiriladi, tarmoq serializatsiyasi xarajatlari bo'lmaydi.

  Bir nechta mashinaga ajratilganda, ayni interfeys avtomatik ravishda tugunlararo QUIC tarmoq chaqiruviga o'tadi (ichki tarmoqda standart bo'yicha shifrlanmasdan + CRC32C tekshiruvi xarajatlarni kamaytiradi, ochiq internetda ikki tomonlama TLS shifrlanishi va autentifikatsiyasi yoqiladi), yuqori qatlamdagi mantiq o'zgarmaydi.

- Kerak bo'lganda kesish va katalog asosidagi rollarni tashkil etish:

  Server kompilyatsiya paytida modullarni kerak bo'lganda kesishni qo'llab-quvvatlaydi; ish vaqtida konfiguratsiya katalogiga mos `.nt` faylini joylash orqali shu mashinadagi rolni belgilash kifoya.

  Bir xil imajdan to'liq funksiyali bitta tugunni ishga tushirish ham, uni sof saqlash tuguni, konsensus guvoh tuguni, fonli birlashtirish tuguni yoki holatsiz protokol shlyuziga ajratish ham mumkin.

## Arxitektura afzalliklari

### Yuqori zichlikdagi mikroomborlar va juda past bo'sh turish xarajatlari

- Bitta yadroda juda past fon darajasi:

  Quyi qatlam o'z ishlab chiqqan har yadro uchun bitta treddli ish vaqtiga [hio](https://atomgit.com/anydb/hio) asoslangan; bitta yadroda doimiy xotira 64 KB dan kam bo'lib, yadro ichida kilitsiz ishga tushirish qo'llanadi.

  11 ta turli platformadagi haqiqiy mashina va 103 ta mezonli test ssenariysi taqqoslashida, asosiy Rust asinxron ish vaqtlariga nisbatan o'rtacha tezlik ×1.4 ga oshgan.

- Son-sanoqsiz bo'sh ulanishlar xotirani deyarli egallamaydi:

  Linux'da amaliy sinovda 20,000 ta bo'sh TCP ulanishi atigi 311.2 KiB dastgoh xotirasini egallagan, bu har bir ulanishga 15 bayt to'g'ri keladi ([hio_bench_mem](https://atomgit.com/anydb/hio/tree/main/bench/mem) ga qarang).

  Uzoq vaqt bo'sh turgan sessiyalar avtomatik ravishda suvsizlanib uyquga o'tadi va bo'sh turib turgan jismoniy xotirani operatsion tizimga qaytaradi.

- Bo'sh mikroomborlarda doimiy jarayon yo'q:

  Tashkilotlar va ma'lumotlar omborlari yagona kalitlar makonida yengil tarzda ajratiladi; bo'sh omborlar uchun alohida jarayonlar yoki doimiy xotira massivlari ajratilmaydi, bitta mashina son-sanoqsiz uyqu holatidagi omborlarni qabul qila oladi.

### Saqlash xarajatlari sezilarli darajada kamayadi

- O'chirish kodiga shaffof siqish qo'shilishi:

  O'chirish kodi avval an'anaviy uch nusxali saqlashga nisbatan qattiq disk makonining 50% dan 58% gacha yuqoriroq qismini tejaydi, keyin `mzstd` va LZ4 qatlamli shaffof siqishi qo'shiladi; tuzilishli va matnli ma'lumotlarning haqiqiy qattiq disk egallash maydoni an'anaviy siqilmagan uch nusxali saqlashning to'rtdan biridan sakkizdan birigacha kamayishi mumkin.

- Tashqi obyekt saqlash hisobvariqalaridan xalos bo'lish:

  Ma'lumotlar bevosita o'z qattiq disklarida saqlanadi, tashqi bulut obyekt saqlash xizmatlari uchun so'rov to'lovlari va tarmoqdan tashqariga trafik to'lovlari bekor qilinadi.

### Bitta ombor chegarasidan oshib, silliq gorizontal kengaytirish

- Boshlanishi juda yengil, hajm keskin oshganda omborni ko'chirish shart emas:

  Bitta ombor 10 GB bilan cheklangan va yozish bitta nuqtada jamlangan yechimlardan farqli ravishda, AnyDB quyi qatlami tabiiy ravishda taqsimlangan fragmentli saqlashga asoslangan.

  Osonlikcha yaratilgan mikroomborlar trafik keskin oshganda avtomatik ravishda fragmentlar va tugunlar bo'ylab kengayadi; to'xtatib ajratish yoki boshqa mexanizmga ko'chirish shart emas.

- Fonli birlashtirish va onlayn so'rovlarni ajratish:

  Qattiq diskda ko'p joy egallaydigan ma'lumotlarni birlashtirish va qayta ishlash mustaqil, arzon mashinalarga ajratib qo'yilishi mumkin, bu yuqori parallel sharoitda so'rov kechikishining barqarorligini ta'minlaydi.

### Bitta asos butun yig'ilmani qamrab olib, yuritish xarajatlarini kamaytiradi

- Ko'plab tashqi xizmatlarni yig'ishdan voz kechish:

  Bitta imaj ma'lumotlar omborini (vektorli va to'liq matnli qidiruv bilan), S3 obyekt saqlashni, shuningdek kerak bo'lganda yoqiladigan domen nomlarini aniqlash, sertifikatlarni avtomatik olish, elektron pochta, rejalashtirilgan vazifalar va serversiz funksiyalar ish vaqtini birgalikda qo'llab-quvvatlaydi.

  O'nlab tashqi bulut xizmatlari o'rtasida kalitlarni qayta-qayta sozlash shart emas; bitta tashkilot atrofida ruxsatlar, cheklovlar va bir tugma bilan qaytarib olishni yagona tarzda boshqarish mumkin.

- Mahalliy himoya va iste'mol bo'yicha o'lchash:

  To'rt bosqichli vaqt cheklovlari, resurs kvotalari va haqiqiy vaqt rejimida iste'mol o'lchashi barcha protokollarni qamrab oladi; nazoratsiz vazifalarni to'xtatish bilan birga, haqiqiy iste'mol asosida to'lov olishni ham osonlashtiradi.

## Bitta mashinada ishlab chiqish bo'yicha qo'llanma

Rasmiy imaj [Docker Hub](https://hub.docker.com/r/anydb/anydb) da (`anydb/anydb`) e'lon qilingan; u Linux AMD64 va ARM64 arxitekturalarini qo'llab-quvvatlaydi hamda imtiyozsiz `distroless` asosida qurilgan.

Imaj tarkibida server `anydbd`, mijoz `anydb` va standart bitta tugun konfiguratsiyasi joylashtirilgan; ishga tushirilganda obyekt saqlash, PostgreSQL, S3 shlyuzi hamda boshqaruv va monitoring interfeyslari avtomatik yoqiladi.

### Bitta buyruq bilan ishga tushirish

Imajni yuklab oling va doimiy hajm bilan bitta tugunli ekzemplarni ishga tushiring; parolni o'z parolingiz bilan almashtiring:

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

Standart ravishda ochilgan mahalliy portlar quyidagicha:

- `127.0.0.1:5432`: PostgreSQL protokoli kirish nuqtasi; standart foydalanuvchi nomi va ombor nomi `anydb`.
- `127.0.0.1:9000`: S3 obyekt saqlash kirish nuqtasi; standart bo'yicha SigV4 imzosi tekshiruvi yoqilgan.
- `127.0.0.1:9187`: Yuritish va boshqaruv kirish nuqtasi; `/livez` mavjudlik tekshiruvi, `/healthz` tayyorlik tekshiruvi va `/metrics` monitoring ko'rsatkichlarini taqdim etadi.

Ma'lumotlarni bevosita mezbon mashinadagi katalogga ulashni istasangiz, imtiyozsiz konteyner (standart UID `65532`) yozish huquqining yetishmasligini oldini olish uchun joriy foydalanuvchiga mos `--user` parametridan foydalanish tavsiya etiladi:

```sh
mkdir -p ./anydb-data
docker run -d \
  --name anydb \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v "$PWD/anydb-data:/var/lib/anydb" \
  anydb/anydb:latest
```

### Tugunning sog'lomligini tekshirish

Tugun tayyorligini tasdiqlang va ko'rsatkichlar chiqarishini ko'ring:

```sh
curl -i http://127.0.0.1:9187/healthz
curl -s http://127.0.0.1:9187/metrics | head -n 20
```

Tavsirga joylashtirilgan diagnostika buyrug'ini ham to'g'ridan-to'g'ri ishga tushirib, PostgreSQL protokoli stekini tekshirish mumkin:

```sh
docker exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor --engine pg
```

### Ma'lumotlar bazasiga ulanish va doimiy saqlanishni tasdiqlash

Tavsir o'z ichida `anydb` mijozini olib keladi; hatto mezon kompyuterda `psql` o'rnatilmagan bo'lsa ham, to'g'ridan-to'g'ri jadval yaratish va so'rov berish mumkin:

```sh
docker exec -it -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  shell -c "CREATE TABLE note (id int PRIMARY KEY, body text); INSERT INTO note VALUES (1, 'hello anydb'); SELECT * FROM note;"
```

Mahalliy kompyuterda `psql` yoki istalgan tildagi PostgreSQL haydovchisi o'rnatilgan bo'lsa, standart usulda to'g'ridan-to'g'ri ulanish mumkin:

```sh
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"
```

Konteynerni qayta ishga tushiring va ma'lumotlar pastki qavatdagi obyekt segmentlari saqlash tizimida doimiy saqlangani tasdiqlanishini tekshiring:

```sh
docker restart anydb
PGPASSWORD=change-me-now psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT * FROM note;"
```

### Ko'p tashkilotli boshqaruv va S3 shlyuzini sinab ko'rish

Ichki mijoz orqali tashkilot yaratish va tashkilotlar ro'yxatini ko'rish:

```sh
docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org create acme --if-not-exists

docker exec -e PGPASSWORD=change-me-now anydb \
  /usr/local/bin/anydb --host 127.0.0.1 --port 5432 --no-tls --user anydb --database anydb \
  org list
```

Bir xil tugun ichidagi S3 shlyuzi portini tekshiring. Anonim ravishda ildiz yo'lna murojaat qilganda S3 normativiga muvofiq `403 AccessDenied` qaytariladi, bu esa autifikatsiya zanjiri ishlayotganini ko'rsatadi:

```sh
curl -i http://127.0.0.1:9000/
```

Tashkilot uchun kirish kaliti berilgandan so'ng, istalgan S3 mos SDK yoki qator buyruq vositasining tugun nuqtasini `http://127.0.0.1:9000` ga yo'naltirib, bir xil instans ichida obyektlarni o'qish va yozish mumkin.

### Compose yordamida mahalliy ishlab chiqish muhitini tartiblash

Mahalliy uzoq muddatli ishlab chiqishda parollar, ma'lumotlar hajmlari va sog'limlik tekshiruvlarini boshqarish uchun `compose.yaml` dan foydalanish tavsiya etiladi:

```yaml
services:
  anydb:
    image: anydb/anydb:latest
    restart: unless-stopped
    environment:
      ANYDB_POSTGRESQL_PASSWORD: change-me-now
    ports:
      - "127.0.0.1:5432:5432"
      - "127.0.0.1:9000:9000"
      - "127.0.0.1:9187:9187"
    volumes:
      - anydb_data:/var/lib/anydb
    healthcheck:
      test: ["CMD", "/usr/local/bin/anydb", "--host", "127.0.0.1", "--port", "5432", "doctor", "--engine", "pg"]
      interval: 3s
      timeout: 5s
      retries: 40

volumes:
  anydb_data:
```

Ishga tushiring va sog'limlik tekshiruvi muvaffaqiyatli yakunlanishini kuting:

```sh
docker compose up -d --wait
docker compose ps
```

Parolsiz veb-konsol (pgAdmin 4, DbGate va h.k.) yoki asl PostgreSQL solishtirish muhitini bir bosishda tartiblash talab qilinganda, mustaqil [konteyner joylashtirish repozitoriyasidan](https://github.com/anydb-run/docker) to'g'ridan-to'g'ri foydalanish mumkin (Xitoy ichki tavsiri: [AtomGit](https://atomgit.com/anydb/docker)):

```sh
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
./up.js anydb
```

## Klaster joylashtirish bo'yicha qo'llanma

Bitta tugundan klasterga o'tishda tavsirni almashtirish yoki tashqi muvofiqlashtiruvchi komponentlarni jalb qilish shart emas.

Har bir mezon kompyuter uchun bitta [NestedText](https://nestedtext.org/) sozlamalar katalogini tayyorlab, uni `/etc/anydb` ga ulash yetarli: shundan so'ng uch tugunli yuqori mavjudlik klasterini ishga tushirish yoki keyingi bosqichda saqlash va hisoblashni ajratgan arxitekturaga bo'lish mumkin.

### Portlar va tarmoq rejasi

Tashqi portlardan (`5432`, `9000`, `9187`) tashqari, tugunlar orasidagi QUIC aloqasi `peer_listen` dan boshlanuvchi uzluksiz uchta UDP portni egallaydi (standart holatda `9200` dan `9202` gacha).

Joylashtirishdan oldin klaster ichki tarmoq firevo'lining ushbu UDP portlar to'plamini o'tkazib yuboriladigan holga keltirishni so'raymiz.

### 1-scenariy: uch tugunli simmetrik yuqori mavjudlik klasteri

Ichki tarmoqdagi uchta mezon kompyuter mos ravishda `10.0.0.1` (1-tugun), `10.0.0.2` (2-tugun) va `10.0.0.3` (3-tugun) bo'lsin. Ular uch nusxali guvoh konsensusi hamda `2+1` to'g'rilash kodli obyektlar havuzini tashkil etadi; bitta tugun ishdan chiqsa ham ma'lumotlar yo'qolmasligi va xizmat uzilmaganligi ta'minlanadi.

1-tugunda `./conf` sozlamalar katalogini yarating va quyidagi to'rtta faylni yozing:

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 0.0.0.0:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

2- va 3-tugunlarda xuddi shu katalogdan foydalanib, `node.nt` dagi `node_id` va `peer_listen` qiymatlarini mos ravishda `2` / `10.0.0.2:9200` va `3` / `10.0.0.3:9200` ga o'zgartiring.

Uchta mezon kompyuter mahalliy sozlamalar va ma'lumotlar kataloglarini alohida ulab, mezon kompyuter tarmoq rejimida konteynerlarni ishga tushirsin:

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -e ANYDB_ADMIN_TOKEN=your-admin-token \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Uch tugun ham to'liq ishga tushgandan so'ng, tugunlar tayyorligi va guvoh konsensusi a'zolarini tasdiqlang:

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/witness/status
curl -H "Authorization: Bearer your-admin-token" http://10.0.0.1:9187/api/v1/cluster/members
```

Bu holda istalgan tugunning `5432` yoki `9000` portiga ma'lumot yozilganda, u fragmentatsiya marshruti va obyekt qatlami orqali avtomatik ravishda tugunlar orasida doimiy saqlanadi; biznes tomoni old qismga odatdagi to'rtinchi qavat yuklamani taqsimlovchi vositani ulab, tashqi foydalanuvchilar uchun birlashgan kirish nuqtasini ta'minlashi mumkin.

### 2-scenariy: rollar bo'yicha saqlash va hisoblashni ajratgan klaster

Biznes o'tkazish qobiliyati ortib borishda, holat saqlaydigan saqlash tizimi va holatsiz hisoblash kirish nuqtalarini alohida joylashtirib, har bir qavatni mustaqil kengaytirish yoki qisqartirish mumkin.

- Mustaqil holatsiz protokol shlyuzi (masalan, 4-tugun `10.0.0.4`):

  `node.nt` da mahalliy saqlash va konsensusni o'chirib, faqat orqa klasterga yo'naltiruvchi marshrutlar ro'yxatini saqlab qoling va sozlamalar katalogiga faqat `pg.nt` yoki `s3.nt` faylini joylashtiring.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 0.0.0.0:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Mustaqil asinxron siqib jamlash tuguni:

  Arzon kompyutorda `compact.nt` ni sozlang va `anydbd --roles compact` yoki mustaqil demon jarayoni `anydb-compactd` ni ishga tushiring.

  LSM birlashtirish va chiqindi yig'ishni onlayn so'rov tugunlaridan chiqarib tashlang.

- Ma'lumot markazlari orasida ikki tomonlama TLS bilan mustahkamlash:

  Tugunlar ochiq internet orqali aloqa qilganda, `node.nt` dagi `tls` bo'limida to'liq `peer_ca_cert`, `peer_cert` va `peer_key` sozlanishi shart; bu tugunlar orasidagi QUIC ikki tomonlama autifikatsiyasi va shifrlashini faollashtiradi.

- Linux'da NVMe disklarga to'g'ridan-to'g'ri yozish:

  Ishlab chiqarish saqlash tugunlari `obj.nt` dagi `nvme_li` da yalpo'k blok qurilmasi yo'lini deklaratsiya qila oladi.

  Birinchi marta bo'sh yalpo'k disklarni boshlashda, tizim diskiga tasodifan yozilishning oldini olish uchun `--roles obj --init-raw-cluster <32-bitli on oltilik klaster identifikatori> --init-raw-device <asosiy qurilma raqami:ikkinchi qurilma raqami:bayt soni>` orqali qurilma identifikatsiyasini aniq tasdiqlash kerak.

### Sozlamalar bo'yicha tezkor qo'llanma

`node.nt` da ko'p qo'llanadigan maydonlar izohi:

- `node_id`: klaster ichidagi noyob tugun raqami.
- `worker_core_cnt`: ishchi yadro soni. Tizim har bir ishchi yadrog'a mustaqil voqealar siklini bog'laydi va fonda qayta tiklash hamda o'zgarishlar oqimlarini qayta ishlash uchun qo'shimcha infratuzilma yadrolarini ajratib saqlaydi.
- `pin_cpu_li`: ixtiyoriy CPU yadrolarini bog'lash ro'yxati (masalan, `1,2,3,4`); ishlab chiqarish muhitida yadro orasidagi alohidalash uchun ishlatiladi.
- `keyspace_prefix`: barcha dvigatellar uchun umumiy kalitlar makoni mantiqiy prefiksi.
- `data_dir`: mahalliy obyekt segmentlari va katalog metadatalari diskka yoziladigan yo'l.
- `admin_listen`: sog'limlik tekshiruvi, monitoring ko'rsatkichlari va boshqaruv interfeysi tinglanadigan manzil.
- `peer_listen`: tugunlar orasidagi QUIC ichki kanali tinglanadigan manzil.
- `consensus`: klaster identifikatori `cluster_id`, konsensus a'zolari `consensus_peer_li`, urug' manzillari `seed_li`, guvohlar ro'yxati `witness_li` va dastlabki fragmentlar soni `shard_count`.
- `tls`: mijozlar va tugunlar orasidagi uzatish xavfsizligi sozlamalari; u `mode` (`disabled`, `allow`, `require`), `cert`, `key` hamda tugunlar orasidagi ikki tomonlama autifikatsiya uchun `peer_ca_cert`, `peer_cert` va `peer_key` ni o'z ichiga oladi.
- Ixtiyoriy rol fayllari: bir xil katalogda `obj.nt`, `pg.nt`, `s3.nt`, `compact.nt`, `cron.nt`, `worker.nt`, `dns.nt` va `mail.nt` fayllarini ehtiyojga ko'ra qo'shish yoki olib tashlash mumkin.

## Manba kodi asosida qurish

Binar fayl hajmini rollar bo'yicha qisqartirish yoki yadro ishlab chiqishda ishtirok etish kerak bo'lsa, asosiy repozitoriya ildiz katalogida boshlab kompilyatsiya qilish mumkin:

```sh
./init.sh
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Rollar kombinatsiyasi bo'yicha mustaqil qurish misollari:

```sh
# Faqat saqlash poydevorini (obyektlar, kalit-qiymat, konsensus va siqib jamlash) qurish
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-storage -p anydb_srv

# Faqat PostgreSQL va S3 shlyuzini qurish
cargo build --manifest-path app/Cargo.toml --no-default-features --features role-sql,role-s3,builtin_all -p anydb_srv
```

Monorepo ish joyini tekshirish, modullar boʻyicha testlarni ishga tushirish va oflayn qurilish yoʻriqnomasi — [Monorepo qurilish va testlari](https://atomgit.com/anydb/anydb/blob/main/BUILD.md) hujjatiga qarang.

## Bogʻliq depolar va qoʻshimcha materiallar

- [Docker Hub rasmiy obraz](https://hub.docker.com/r/anydb/anydb): Linux AMD64 va ARM64 ikki arxitektura uchun oldindan tayyorlangan obrazlar.
- [Konteyner orkestratsiyasi va bitta bosishda rivojlantirish muhiti](https://github.com/anydb-run/docker): yagona tugun va ikki maʼlumotlar bazali rivojlantirish orkestratsiyasi, native PostgreSQL taqqoslash muhiti va veb konsol.
- [Moslik test toʻplami](https://atomgit.com/anydb/compat): haqiqiy drayverlar va ochiq manbali ilovalar uchun uchdan uchga moslikni tasdiqlash.
- [Performansiya baholash ish joyi](https://atomgit.com/anydb/bench): YCSB, TPC-H va obyektli saqlash aralash yuk mezon testlari.
