# Ob'ektlar saqlash qatlami

Ob'ektlar saqlash qatlami butun tizimning doimiy saqlash asosidir. U tengkash tuzilishiga asoslangan bo'lib, tashqi xizmatlarsiz konsensni shakllantiradi, ma'lumotlarni xato tuzatish kodi va qatlamli shaffof siqish orqali saqlaydi, xizmatni to'xtatmasdan onlayn issik kengaytirishni qo'llab-quvvatlaydi.

## S3 protokoli bilan mos

- Standart interfeys tayyor holatda ishlaydi:

  Tashqi tomonga S3 protokoli bilan asl holatda mos keladi: imzo autentifikatsiyasi, bo'laklangan yuklash, versiya nazorati, server tomonida shifrlash, kirish siyosati, kross-domen sozlamalari va hayot davri avtomatik tozalanishini qo'llab-quvvatlaydi.

  Mavjud S3 mijozlari va vositalarini o'zgartirmasdan to'g'ridan-to'gir ulanish mumkin.

- Kichik va katta ob'ektlarni birgalikda optimallashtirish:

  Kichik ob'ektlar yozilishdan oldin avtomatik to'plamlarga birlashtiriladi, bu esa juda ko'plab kichik fayllar indeksni to'ldirib yuborishining oldini oladi; katta ob'ektlar uchun oqim o'qish/yozishdan foydalaniladi va butun fayl xotirada saqlanmaydi.

  Saxtoqlash idoralari va ob'ekt metadatalari taqsimotli kalit-qiymat qatlamidan foydalanadi, haqiqiy ma'lumot bloklari to'g'ridan-to'gir ob'ektlar saqlash qatlamiga tushadi.

## Xato tuzatish kodli saqlash

- Klaster hajriga qarab moslashuvchan sozlash:

  Xato tuzatish kodi bir ma'lumotni `K` ta ma'lumot blokiga bo'ladi, so'ng `M` ta tekshiruv blokini hisoblaydi, jami `K+M` ta parchaga bo'linadi va ular turli tugunlarga yoki qattiq disklarga tarqatiladi.

  Qaysi bloklar — ma'lumot yoki tekshiruv — buzilgani qanday bo'lmasin, bir vaqtda `M` tadan ortiq buzilmasa, qolgan ixtiyoriy `K` ta parchadan asl ma'lumotni to'liq tiklash mumkin.

  Masalan, `2+1` jami 3 ta parcha — istalgan 1 tasi buzilsa, qolgan 2 tasidan tiklash mumkin; `4+2` jami 6 ta parcha — bir vaqtda istalgan 2 tasi buzilsa ham to'liq tiklanadi.

  Yakka stansiya uchun standart to'g'ridan-to'gir yozish (`1+0`), qo'shimcha zaxira yo'q.

  Klasterdagi tugunlar qancha ko'p bo'lsa, tekshiruv bloklari shuncha ko'p ma'lumot bloklariga tarqatiladi va birlik effektiv saqlash xarajati shuncha past bo'ladi.

  3 tugunli kichik klaster uchun `2+1` sozlash mumkin — bu 1.5 barobar joy yetarli bo'ladi, uch nusxaga nisbatan 50% kamroq qattiq disk talab qiladi; 6 ta diskdan ko'p bo'lsa `4+2` sozlash mumkin — xuddi shu 1.5 barobar joyda ikkita diskning bir vaqtda ishdan chiqishiga bardosh qiladi; 10 ta diskdan ko'p bo'lgan katta klaster uchun `8+2` yoki `16+4` sozlash mumkin — faqat 1.25 barobar joy yetarli, uch nusxaga nisbatan 58% dan ortiq qattiq disk tejaydi.

- Se kin disklarni o'tkazib yuborish va parallel o'qish:

  Tizim har bir qattiq diskning sog'lom holatini real vaqtda kuzatadi, sekin yoki nosoz diskka duch kelsa avtomatik tarzda o'tkazib yuboradi.

  O'qishda bir necha diskdan parallel olinadi, `K` ta parcha yig'ilishi bilan to'liq ma'lumot darhol tiklanadi va bitta sekin disk umumiy javobni sekinlashtirmaydi.

- Fon rejimida o'zini tiklash va avtomatik yo'ldan chiqish:

  Fon rejimida muntazam tekshiruvlar o'tkaziladi va buzilgan yoki yo'qolgan ma'lumot parchalari tuzatiladi.

  Onlayn o'qish/yozish yo'li band bo'lishi aniqlanganda, tiklanish vazifalari avtomatik sekinlashib yo'ldan chiqadi va biznes kanalini egallamaydi.

## Qatlamli shaffof siqish

- Issiq-sovuq ma'lumotlar bo'yicha darajaviy siqish:

  Pastki qatlamda toza Rust'da ishlab chiqilgan `mzstd` (Zstandard) va LZ4 integratsiya qilingan.

  Issiq ma'lumotlar uchun tez siqish orqali kechikish kamaytiriladi, iliq va sovuq ma'lumotlar uchun yuqori siqish nisbatiga ega `mzstd` dan foydalaniladi va umumiy lug'atdan foydalanish qo'llab-quvvatlanadi; ma'lumotlar bazasi yozuvlari, JSON, jurnallar va matn kabi oddiy ma'lumotlar uchun odatda yana 50% dan 75% gacha joy tejash mumkin.

- Siqilmaydigan ma'lumotlarni avtomatik o'tkazib yuborish:

  JPEG, PNG, WebP, MP4, GZIP kabi allaqachon siqilgan formatlar va shifrlangan yuqori entropiyali ma'lumotlar avtomatik aniqlanadi; siqib bo'lmasa ma'lumot o'zgarmas holatida diskka yoziladi va CPU sarflamaydi; siqish samaradorligi juda kichik bo'lsa ham asl ma'lumot saqlanadi.

- Ko'p qatlamli xarajatni kamaytirish:

  Xato tuzatish kodi shaffof siqish bilan birga ishlaganda, an'anaviy siqilmagan uch nusxali yechimga nisbatan, oddiy matn va strukturalashtirilgan ma'lumotlar uchun qattiq disk bandi odatda asl hajmning chorakdan sakkizdeklarigacha qisqaradi.

## Onlayn issik kengaytirish va noqulat chiqish

- Yangi hovuz onlayn yangilash (masalan, `2+1` dan `8+2` ga):

  Mavjud saqlash hovuzlarining `K+M` diskka yozilishi qulflangan, kengaytirishda eski disklarni tozalab ma'lumotlarni qayta hisoblash shart emas.

  Klaster kichik hajmdan kattalashtirilgach, yangi mashinalarni kamroq joy egallaydigan keng nisbatda (masalan, `8+2`) yangi hovuz sifatida tuzish kifoya; tizim barcha yangi tugunlar onlaynligini, disk soni mosligini va manzillar to'qnashmasligini oldindan tekshirib, atomar holatda onlayn qiladi, butun jarayon xizmatni to'xtatmasdan o'tadi.

  Har bir tugun fon rejimida klaster topologiyasi o'zgarishlarini uzluksiz kuzatadi; tugun qo'shilishi, olib tashlanishi yoki manzil almashtirilishida aloqa avtomatik issik yangilanadi, xizmatni qayta ishga tushirish talab qilinmaydi.

- Og'irlikka asosan yangi ma'lumotlarni yo'naltirish:

  Har bir hovuz uchun yozish og'irligini mustaqil sozlash mumkin. Yangi hovuz onlayn chiqqanidan so'ng uning og'irligi oshirilganda, yangi ma'lumotlar avtomatik kamroq joy egallaydigan yangi hovuzga oqadi, eski ma'lumotlar esa eski hovuzda odatdagidek o'qiladi.

- Tezlik chegaralangan bo'shatish va eski hovuzlarni xavfsiz nafaqaga chiqarish:

  Eski `2+1` hovuz yoki eski mashinalarni nafaqaga chiqarish kerak bo'lsa, eski hovuz og'irligi 0 ga o'rnatib bo'shatish holatiga keltiriladi.

  Fon rejimda eski ma'lumotlar tezlik chegarasi bilan yangi hovuzga ko'chiriladi; uzilishdan davom ettirish va kontent tekshiruv qo'llab-quvvatlanadi, indeks almashtirilgach eski ma'lumot o'chiriladi; parallel yozuvlar aniqlansa avtomatik chetga siljitiladi, bo'shatilgach eski hovuz xavfsiz nafaqaga chiqariladi yoki eski mashinalar qayta ishlatiladi.

## Konsens protokoli va bir xillik yunlari

- QuePaxa guvoh konsensi:

  O'z ishlab chiqilgan [quepaxa_io](https://atomgit.com/anydb/alg-dist/tree/main/quepaxa_io) asosida klaster a'zolari, parcha tegishliligi va asosiy/zaxira almashinuvi boshqariladi, alohida metadatar klasteriga tayanilmasdan.

  Normal holatda bitta tarmoq borib-qaytish yo'li bilan yuborish tasdiqlanadi; tarmoq tebranishi yoki tugun nosozligi aniqlanganda avtomatik moslashuvga o'tiladi va "ikki boshli" holatning oldi olinadi.

- MementoHash bir xillik yunlari:

  [memento_hash](https://atomgit.com/anydb/alg-dist/tree/main/memento_hash) asosida parchalar turli tugunlarga birdekarta joylashtiriladi, og'ir virtual tugunlar halqasini saqlash shart emas.

  Tugun qo'shilganda yoki olib tashlanganda faqat ta'sirlangan kichik qism ma'lumot ko'chiriladi, kengaytirish tufaili butun tarmoq bo'ylab katta ma'lumot ko'chirishning oldi olinadi.

## Lokal katalog va Linux'da yalpi diskka to'g'ridan-to'gir yozish

Rivojlantirish va yengil joylashtirishda lokal katalogdan to'g'ridan-to'gir o'qish/yozish mumkin, tayyor holatda ishlaydi.

Linux ishlab chiqarish klasterida to'g'ridan-to'gir yalpi qattiq disklarni olib kelish mumkin, fayl tizimi atlanib qo'shimcha xarajatlar kamaytiriladi.

## Keyingi qadam

- [Izchilik ma'lumotlar bazasi qatlami](./db.md): ob'ektlar saqlash ustiga qurilgan taqsimotli kalit-qiymat dvigateli, ikki bosqichli kesh va PostgreSQL bilan moslashuvchan amalga oshirish haqida ma'lumot.
- [Ob'ektlar saqlashni yoqish va joylashtirish](../storage/provision.md): saqlash hovuzi va kirish kalitlarini sozlash.
- [O'qish/yozish va mijoz ulanishi](../storage/usage.md): AWS CLI va SDK orqali ob'ektlarni o'qish va yozish.
- [Onlayn kengaytirish va operatsion faoliyat](../storage/ops.md): oldindan tekshiruv, yangi hovuzni ulash, og'irlikka asosan yo'naltirish va eski hovuzni bo'shatish.
- [Sozlash fayllari qo'llanmasi](../deploy/config.md): `obj.nt` va `s3.nt` ning to'liq sozlash parametrlari haqidagi tushuntirishlar.
