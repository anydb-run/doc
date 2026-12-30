# Муносабатли маълумотлар базаси қатлами

Объектлар сақлаш қатлами устида PostgreSQL билан аслдан мувофиқлашган тақсимланган муносабатли маълумотлар базасини қуриш; бир вақтнинг ўзида якка машинада енгиллик ва горизонтал кенгайтириш қобилиятини бирлаштириш.

## PostgreSQL билан мувофиқлик

- Асл протокол ва экотизим билан мувофиқлик:

  PostgreSQL wire протоколи билан бевосита мувофиқ; `psql` ва турли тиллардаги мавжуд драйверлар орқали бизнес-кодни ўзгартиришсиз носозликсиз уланиш мумкин.

  Тўлиқ транзакциялар, сўровларни оптималлаштириш, жадвалларни онлайн ўзгартириш ва логик репликацияни қўллаб-қувватлайди; мустақил асосий база сифатида ишлашдан ташқари, захира нусха олиш, фақат ўқиш учун юклама тақсимлаш ёки силлиқ кўчириш мақсадида мавжуд PostgreSQL логик репликация оқимига обуна бўлиш ҳам мумкин.

- Қутидан чиқарилиши билан тайёр ички плагинлар:

  Қуйидаги кенг қўлланадиган PostgreSQL плагинларини Rust тилида қайта ёздик ва уларни двигателга бевосита ичкарига жойлаштирдик; ташқи динамик кутубхоналарни ўрнатиш шарт эмас, `CREATE EXTENSION` буюрмасини бажариш билан ишга тушириш мумкин:

  - [pgvector](https://github.com/pgvector/pgvector): векторларни сақлаш ва ўхшашлик бўйича қидирув; агент хотираси ва семантик қидирув учун ишлатилади.
  - [pg_cron](https://github.com/citusdata/pg_cron): маълумотлар базасига ички жадвалланган вазифалар; стандарт Cron синтаксиси орқали SQL буюртмаларини мунтазам бажариш.
  - [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html): триграммаларга асосланган матнни хиралаштириб мослаштириш ва ўхшашлик бўйича қидирув.
  - [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html): хешлаш, шифрлаш ва парол хулосалари каби кенг қўлланадиган шифрлаш ва шифрни очиш функциялари.
  - [uuid-ossp](https://www.postgresql.org/docs/current/uuid-ossp.html): турли стандарт форматларда глобал ўзига хос идентификаторларни (UUID) яратиш.
  - [citext](https://www.postgresql.org/docs/current/citext.html): катта-кичик ҳарфларни эътиборга олмайдиган сатр тури; электрон почта манзиллари ва фойдаланувчи номлари учун кенг қўлланади.
  - [unaccent](https://www.postgresql.org/docs/current/unaccent.html): кўп тилли белгилардан акцент белгиларини олиб ташлаш, бунинг билан бирлаштирилган қидирувни осонлаштиради.
  - [fuzzystrmatch](https://www.postgresql.org/docs/current/fuzzystrmatch.html): сатрлар таҳрир масофаси ва талаффуз ўхшашлигини ҳисоблаш.
  - [hstore](https://www.postgresql.org/docs/current/hstore.html): битта устунида енгил калит-қиймат жамланмаларини сақлаш.

  Бундан ташқари, двигател хитой тили ва кўп тилли тўлиқ матнли қидирувни аслдан қўллаб-қувватлайди; шунингдек, асл C кенгайтириш мувофиқлик қатламини тақдим этиб, ташқи PostgreSQL плагинларини эҳтиёжга кўра юклаш имконини беради.

## Объектлар сақлаш устида қурилган калит-қиймат двигатели

- Объектлар сақлашга мўлжалланган тақсимланган двигател ([SlateDB](https://github.com/slatedb/slatedb)га қаранг):

  Анъанавий маълумотлар базалари жадваллар ва индексларни тўғридан-тўғри маҳаллий файллар тўплами сифатида ёзади; бу эса якка машина сиғими ва файл дескрипторлари сонига боғлиқ.

  AnyDB [SlateDB](https://github.com/slatedb/slatedb) ғоясига таяниб, тақсимланган LSM двигателини бевосита объектлар сақлаш қатлами устида қуради: ёзишлар аввал олдиндан ёзиладиган журналга туширилади, маълумотлар дискка чиқарилгач, ўзгармас тартибланган маълумот файллари ва версия рўйхатлари шаклланиб, барчаси объектлар сақлаш қатламига жамланади.

  Анъанавий уч нусхали тақсимланган маълумотлар базалари билан (маълумотлар учта нусхада сақланиб, ҳар бир нусха ўз қисмида такроран бирлаштирилади) таққослаганда, объектлар сақлаш қатламига бевосита жойлашиш тўғридан-тўғри оғиш-тузатиш кодлари ва шаффоф сиқиш афзалликларини мерос қилиб олади; диск жойи ярмидан кўпроқ тежалади, шунингдек, кўп нусхали такрорий бирлаштиришдан келиб чиқадиган қўшимча ёзиш ва ҳисоблаш сарфлари бартараф этилади.

  Фондаги маълумот файлларини бирлаштириш ва чиқиндиларни йиғиш фақат бир марта бажарилади; уни арзон машиналарда жойлаштирилган алоҳида `anydb-compactd` жараёнига тақсимлаб асинхрон бажариш ҳам мумкин, бу онлайн сўровларнинг CPU ва диск тасмаларини эгаллаб қолмайди.

- Объектлар сақлаш ва маълумотлар базаси двигателини бирлаштириш масофавий чақириш харажатларини бартараф этади:

  Бозорда кенг тарқалган «маълумотлар базаси плюс булут объектлар сақлаши» ечимларида журнални дискка ёзиш ёки совуқ маълумотларни қайта олиш ҳар сафар ташқи S3 хизматига HTTPS орқали чақиришни талаб қилади; домен номини ечиш, шифрланган қўл сиқиш, имзо билан аутентификация ва шлюз орқали йўналтириш туфайли битта сўров одатда 10 дан 50 миллисекундгача, узоқ охирий қийматлар эса 50 дан 150 миллисекунд ва ундан ортиққа етади; юқори частотали ёзишлар эса сезиларли API чақириш харажатларини ҳам юзага келтиради.

  AnyDB объектлар сақлаш ва маълумотлар базаси двигателини битта тизимга бирлаштириб, ташқи S3 шлюз занжирини бутунлай четлаб ўтади:

  Якка машина ёки ҳисоблаш ва сақлашни аралаш жойлаштирилган тугунда маълумотлар базаси двигатели битта жараён ичида объектлар сақлаш қатламини бевосита чақиради; тармоқдаги сериаллаштириш харажатлари йўқ, бевосита маҳаллий NVMe ўқиш-ёзиш ишлатилади ва битта бор-йўқ айланиш 0.1 дан 0.5 миллисекунд оралиғида бўлади.

  Кўп тугунли кластерда, ҳатто турли машиналар ўртасида ўқиш-ёзишда ҳам тугунлар ўртасида енгил QUIC икки томонлама бинар узоқ уланма орқали бевосита алоқа амалга оширилади (ички тармоқда шифрламасдан тўғридан-тўғри узатиш ва CRC32C текшируви стандарт, оммавий тармоққа эса икки томонлама TLS шифрлаш ва аутентификацияси эҳтиёжга кўра қўйилади); локал тармоқда битта бор-йўқ айланиш одатда 0.5 дан 2 миллисекунд атрофида давом этади.

  Умумлаштирилган баҳога кўра, ташқи булут объектлар сақлашига уланган архитектура билан таққослаганда, AnyDB транзакция журналларини синхрон равишда дискка ёзиш ва совуқ сўровларда маълумотларни қайта олиш каби икки асосий йўналишда кечикишни одатда 10 дан 50 бараваргача камайтиради (ўнлаб миллисекундлардан субмиллисекундлар ёки 1–2 миллисекундгача), шу билан бирга ташқи объектлар сақлаш учун ҳар бир чақиришга тўланадиган харажатларни тўлиқ бартараф этади.

  8 ядровли YCSB стандарт синовларида уч-учга SQL нуқтавий сўровларининг медиана кечикиши тахминан 0.13 миллисекунд, ўқиш-ёзиш аралаш юкламасидаги медиана кечикиш эса тахминан 0.86 миллисекунд бўлди; умумий жавоб маҳаллий маълумотлар базаси даражасига яқин.

## Икки поғонали аралаш кэш ва эҳтиёжга кўра совуқ ўқиш

- Хотира ва маҳаллий дискдан иборат икки поғонали аралаш кэш ([foyer](https://github.com/foyer-rs/foyer)га қаранг):

  Объектлар сақлашнинг паст нархи ва чексиз сиғимини, шунингдек, маҳаллий маълумотлар базасига хос паст кечикишни бирлаштириш учун двигател [foyer](https://github.com/foyer-rs/foyer) ғоясига таяниб, ҳар ядро учун қулфсиз икки поғонали аралаш кэшни амалга оширди.

  Биринчи поғонада хотира ичидаги `S3-FIFO` кэши, иккинчи поғонада эса маҳаллий NVMe ҳудудий диск кэши ишлатилади; частота фильтри орқали фақат такроран мурожаат қилинадиган иссиқ маълумот блокларини дискка киритиш ташкил қилинади, бунда баъзан содир бўладиган катта жадвал сканерлашлари иссиқ кэшни бўшатиб юборишига йўл қўйилмайди.

  Битта маълумот блоки учун бир вақтда келган қайта олиш сўровлари автоматик равишда бирлаштириб такрорланиши бартараф этилади; бунинг мақсади — иссиқ маълумотларнинг ўчишидан келиб чиқадиган кэшнинг тўлиқ бузилишига йўл қўймаслик.

- Нозик гранулли эҳтиёжга кўра совуқ ўқиш:

  Совуқ сўров кэшга тўғри келмаса, бутун маълумот файлини юклаб олиш шарт эмас.

  Нуқтавий сўровлар стандарт 16 KB маълумот блоки бўйича аниқ диапазонда юклаб олинади (4 KB дан 64 KB гача созланади); совуқ файлни биринчи марта ўқишда унинг охиридан индекс ва фильтрлар 64 KB ҳажмда бир мартада бирлаштириб юклаб олинади.

  Диапазонли сканерлаш эса қўшни блокларни автоматик равишда максимум 1 MB ҳажмдаги узлуксиз ўқишга бирлаштиради; бунинг билан совуқ ишга тушириш кечикиши ва узлуксиз ўқиш ўтказиш қобилияти ўртасида мувозанат сақланади.

## Давлатсиз ҳисоблаш ва доимийлик кафолати

- Hisoblash qatlami holatsiz: istalgan payt kengaytirish yoki qisqartirish mumkin, serverlar ishdan chiqishi esa yuk qo‘ymaydi:

  Ulanishlarni boshqarish va so‘rovlarni bajarish uchun javobgar bo‘lgan SQL-shlyuz to‘liq holatsiz: lokal ravishda hech qanday doimiy ma’lumot saqlanmaydi, shu sababli trafikga qarab tugunlar istalgan payt ko‘paytirilishi yoki kamaytirilishi mumkin.

  Fragmentlarni o‘qish va yozishni ta’minlaydigan kalit–qimmat hisoblash tugunlari ham vakolatli ma’lumotlarni lokal diskda saqlashga tayanmaydi: xotiradagi yozuv buferi va ikki darajali kesh faqat istalgan payt tashlab yuboriladigan tezlashtirish qatlamlaridir; tugun fragmentlarga faqat ijara asosidagi eksklyuziv huquq orqali xizmat ko‘rsatadi.

  Har qanday hisoblash tugunining kutilmagan quvvatsiz qolishi, jarayonining to‘xtatilishi yoki to‘g‘ridan-to‘g‘ri tarmoqdan olib tashlanishi lokal disklarni qutqarish yoki ko‘chirishni talab qilmaydi.

  Eski tugunning ijara muddati tugagach (standart 15 soniya, ehtiyojga ko‘ra sozlanishi mumkin) yoki u faol ishdan chiqarilib ishi topshirilgach, klasterdagi boshqa tugunlar fragmentni avtomatik ravishda o‘z zimmasiga oladi: avval obyekt saqlash qatlamida davr raqami atomik tarzda oshirilib to‘siq o‘rnatiladi, shu orqali eski tugundan qoldi bo‘lishi mumkin bo‘lgan kechiktirilgan yozuvlar bevosita rad etiladi va miya bo‘linishining oldi olinadi; keyin obyekt saqlashdan eng yangi ro‘yxat o‘qilib, diskka yuborilmagan jurnallar qayta ishlanadi va xizmat tezda tiklanadi.

- Doimiylik kafolati (tasdiqlangan tranzaksiyalardan bittasi ham yo‘qolmaydi):

  Munosabatli ma’lumotlar omborida barcha tranzaksiyalar tasdiqlanishi — ular bitta fragment ichidami yoki fragmentlar o‘rtasidami — majburiy ravishda sinxron guruhli tasdiqlash yo‘lidан o‘tadi: bir nechta bir vaqtda bajarilayotgan tranzaksiyalar oldindan yozilgan jurnallari guruhga birlashtiriladi va ular obyekt saqlash qatlamiga doimiy ravishda yozilgach hamda tasdiq olingachgina mijozga tasdiqlash muvaffaqiyatli ekanligi qaytariladi.

  Bir nechta tugunli klasterda jurnallar quyi qatlamda bir nechta mashinalar orqali redundant tarzda diskka yoziladi; mijoz `COMMIT` muvaffaqiyatligini olgan bo‘lsa, hisoblash tuguni keyingi millisoniyada quvvatsiz qolsa ham, tasdiqlangan ma’lumotlar mutlaqo yo‘qolmaydi (ma’lumot yo‘qotish nolga teng), tasdiqlanmagan tranzaksiyalar esa nosozlikdan keyingi tiklanishda avtomatik ravishda qaytariladi.

  Quyi qatlamdagi kalit–qimmat mexanizmi shuningdek, ma’lumotlarning juda qisqa vaqt oralig‘ida yo‘qolishiga chiday olishi va maksimal o‘tkazish qobiliyatiga intiladigan kesh skenariylari uchun ehtiyojga ko‘ra tanlanadigan opsionalsiz asinxron guruhlama diskka yozish rejimini ham saqlab qoladi; standart SQL tranzaksiyalari esa doimiy ravishda sinxron diskka yozilishni qat’iy kafolatlaydi.

## Taqsimlangan tranzaksiyalarni amalga oshirish

- Markazsiz vaqt berish va ko‘p versiyali snayplar:

  AnyDB mustaqil markaziy vaqt berish serveriga bog‘liq emas; bu markaziy yagona nuqta siqilishini hamda tugunlar o‘rtasida vaqt tamg‘asini olish uchun qo‘shimcha bor–yo‘q almashinuvlarni bartaraf etadi.

  Har bir tugun global ravishda monoton o‘sib boruvchi versiya vaqt tamg‘alarini yaratish uchun aralash mantiqiy soat (HLC)dan foydalanadi; barcha ma’lumotlar kalit va vaqt tamg‘asi asosida ko‘p versiyada saqlanadi, o‘qish so‘rovlari tegishli snayp versiyasini bevosita o‘qiydi, shu sababli o‘qish va yozish bir-birini to‘smaydi.

- Lokal yozuv buferlari va yengil saqlash nuqtalari:

  Tranzaksiya bajarilishi davomidagi o‘zgartirishlar avval lokal qoplama qatlamida buferlanadi va tasdiqlanishgacha quyi saqlash qatlamiga ta’sir qilmaydi.

  Ichma-ich `SAVEPOINT` va qisman qaytarish faqat tegishli qismiy tranzaksiya o‘zgartirgan kalitlarni bekor qiladi; xarajat qismiy tranzaksiyada o‘zgartirilgan ma’lumotlar miqdoriga to‘g‘ri proporsional bo‘lib, murakkab biznes logikasi va xatolarni qayta ishlash uchun mos keladi.

- Bitta fragment uchun muvofiqlashtirishsiz tez yo‘l:

  Ko‘pchilik bitta ma’lumotlar ombori yoki bitta fragmentli tranzaksiyalar murakkab ikki bosqichli tasdiqlashni ishga tushirishni talab qilmaydi.

  Tasdiqlash paytida barcha o‘zgartirishlar bitta fragmentga to‘g‘ri kelsa, mexanizm fragment ichida yozuv to‘qnashuvlari va oldingi shartlarni ketma-ket tekshiradi; bitta sinxron guruhli tasdiqlash orqali jurnallarga yozilganda o‘zgarishlar atomik tarzda kuchga kiradi. Bunda qo‘shimcha tranzaksiya holati qaydlari yoki tugunlar o‘rtasidagi muvofiqlashtirish xarajatlari bo‘lmaydi.

- Fragmentlar o‘rtasida ehtiyojga ko‘ra ikki bosqichli tasdiqlash:

  Bir tranzaksiya bir vaqtda bir nechta fragmentni o‘zgartirsa, u avtomatik ravishda asosiy kalitni yagona atomik tasdiqlash nuqtasi sifatida ishlatadigan ikki bosqichli tasdiqlashga o‘tadi:

  Birinchi bosqich (tayyorgarlik): ishtirokchi fragmentlarning barchasiga bir vaqtda doimiy niyat qulflari (asosiy kalit joylashuvi va muddati qayd etiladi) hamda kutilayotgan yozuvlar yoziladi va sinxron tarzda diskka yuboriladi; fragmentlardan biri to‘qnashuvni topsa, jarayon darhol to‘xtatiladi va niyat qulflari tozalanadi.

  Ikkinchi bosqich (asosiy kalitni atomik tasdiqlash): asosiy kalit joylashgan fragmentga tasdiqlangan holat va tasdiqlash vaqt tamg‘asi yoziladi va sinxron tarzda diskka yuboriladi. Bu bosqich muvaffaqiyatli yakunlansa, butun taqsimlangan tranzaksiya atomik tarzda kuchga kirgan hisoblanadi; hatto muvofiqlashtiruvchi tugun aynan shu paytda ishdan chiqsa ham, keyinchalik qoldiq niyat qulflarini o‘qigan so‘rovlar asosiy kalit holatini avtomatik tekshirib, tasdiqlashni davom ettiradi yoki muddati o‘tgan qulflarni tozalaydi.

  Uchinchi bosqich (qolgan fragmentlarda kuchga kiritish): boshqa ishtirokchi fragmentlardagi niyat qulflari bir vaqtda rasmiy ma’lumot versiyalariga aylantiriladi va qulf qaydlari tozalanadi.

- To‘liq izolyatsiya darajasi va pessimistik qator qulflari:

  PostgreSQL standartlaridagi `READ COMMITTED` (standart: har bir buyruq eng yangi tasdiqlangan snaypni o‘qiydi), `REPEATABLE READ` (tranzaksiya darajasidagi snayp izolyatsiyasi) hamda taqsimlangan `SERIALIZABLE` (tasdiqlash paytida o‘qilganlar to‘plami va predikat davri tekshiriladi, yozuv og‘ishining oldi olinadi) izolyatsiya darajalarini bevosita qo‘llab-quvvatlaydi.

  Shuningdek, `SELECT ... FOR UPDATE` va `FOR SHARE` pessimistik qator qulflarini qo‘llab-quvvatlaydi; yuqori raqobatli ommabop qatorlarni yangilash so‘rovlari qatorga turib qulf oladi, bu esa optimistik qayta urinishlar tufayli behuda vaqt yo‘qotilishining oldini oladi.

## Cheksiz ma’lumotlar omborlari va cheksiz jadvallar

Standart PostgreSQLda har bir ma’lumotlar ombori yoki jadval yaratilganda fayl tizimida yangi katalog, bir nechta jismoniy fayl yaratiladi va tizim kataloglari nusxalanadi; bu bir necha MB disk maydoni, sezilarli doimiy xotira hamda fayl deskriptorlarini egallaydi. O‘n minglab ombor va jadval yaratilsa, tugun ishdan chiqadi.

AnyDBda har bir tashkilot, ma’lumotlar ombori va jadval yagona tartiblangan kalit makonidagi yengil raqamli prefiksgina hisoblanadi; barcha qator ma’lumotlari, indekslar va tizim kataloglari yagona kalit–qimmat kodlashda saqlanadi.

Ma’lumotlar ombori yoki jadval yaratishda jismoniy fayllar yaratilmaydi, alohida jarayonlar yoki doimiy xotira to‘plamlari ajratilmaydi: bo‘sh tashkilot yoki ombor yaratilganda diskda atigi taxminan 1 KB metama’lumot paydo bo‘ladi; bo‘sh jadval yaratilganda esa jami bir necha yuz bayt jadval tuzilishi metama’lumotlari qo‘shiladi.

Ish vaqtidagi metama’lumotlar va ma’lumot bloklari ehtiyojga ko‘ra yuklanadi, bo‘sh qolganlari esa avtomatik ravishda keshdan chiqariladi. Klasterda millionlab agentlar yaratib, uzoq vaqt uyqu rejimida qolgan ma’lumotlar omborlari va jadvallar mavjud bo‘lsa ham, so‘rov bo‘lmaganda xotira xarajati deyarli nolga teng; so‘rov kelishi bilan ular darhol javob beradi, biznes hajmi keskin oshsa esa ayni quyi qatlamdagi fragment mexanizmi avtomatik ravishda gorizontal kengayadi.

## Uzoq muddatli rejalashtirish

Keyingi bosqichda ayni quyi platforma asosida Valkey, MariaDB va Oracle protokollarini qo‘llab-quvvatlash imkoniyati kengaytiriladi.

Bu shunchaki bir nechta ma’lumotlar omborini bir jarayon ichiga joylashtirish emas, balki quyi qatlamdagi uzviy ajratilish dizaynidan kelib chiqadi:

- Protokol va saqlash–bajarilishining ajratilishi:

  Obyekt saqlash, taqsimlangan tranzaksiyalar kalit–qimmat mexanizmi, indekslar, to‘liq matnli qidiruv hamda umumiy SQL so‘rov rejalari va bajaruvchi modullarning barchasi muayyan ma’lumotlar ombori liniya protokollaridan ajratilgan.

  Yangi ma’lumotlar ombori protokolini ulash uchun faqat tegishli tarmoq protokolining va sintaksis dialektining moslashuvini amalga oshirish kifoya; ishlashi sinovdan o‘tkazilgan saqlash va bajaruv yadrosidan bevosita foydalanish mumkin.

- Birlashtirilgan ko‘p ijarachilik va kalit makonining izolyatsiyasi:

  Tarmoqni tinglash, tashkilotlarni izolyatsiya qilish, huquqlarni tekshirish va real vaqtda foydalanishni hisobga olish mexanizmlari dastlabki loyihalash bosqichidayoq mexanizm turlariga ko‘ra abstraksiya qilingan; turli protokollar ma’lumotlarni alohida kalit makoni prefikslari ostida saqlaydi va bir-biriga xalaqit bermaydi.

  Kelajakda bir nechta ma’lumotlar ombori protokoli ishga tushirilganda ham har bir ombor uchun alohida joylashtirish va zaxiralashga hojat qolmaydi; faqat yagona saqlash klasteri va operativ-texnik xizmat tizimini saqlab borish kifoya bo‘ladi.

## Keyingi qadam

- [Funksiyalar ish vaqti va kengaytmalar xizmatlari](./runtime.md): bir jarayon ichidagi serversiz funksiyalar, rejalashtirilgan vazifalar va veb-sayt orqa infratuzilmasi haqida bilib oling.
- [PostgreSQLni ishga tushirish va huquqlar](../pg/provision.md): tashkilot, ma’lumotlar ombori va rollar yaratish hamda ichki kengaytmalarni yoqish.
- [Ulanish va kundalik foydalanish](../pg/usage.md): `psql`, tillar uchun drayverlar, vektorli qidiruv, rejalashtirilgan vazifalar va hisob-kitob so‘rovlaridan foydalanish.
- [Onlayn klaster](../deploy/cluster.md): uch tugunli yuqori mavjudlikka ega yoki hisoblash bilan saqlash ajratilgan klasterlarni joylashtirish.
