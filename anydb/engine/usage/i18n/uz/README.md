# anydb_usage

Turli tashkilotlarning CPU vaqti va saqlash o'zgarishlarini TiKV'ga to'plam yozish. Old qatordagi so'rovlar faqat oshimni lokal navbatga beradi. PostgreSQL va Valkey xizmatlari `UsageReceiver::into_metered` dan foydalanadi, faqat to'lov tafsilotlari va yuborish holatini yozadi. Kirish rollari, tarmoq trafik, o'qish/yozuv soni kabi diagnostik ko'rsatkichlar boshqaruv tomonidagi xotira ko'rinishida saqlanadi.

## Foydalanuvchilar bo'yicha CPU jamlanishi

Tashkilot, dvigatel, baza mavzusi, UTC soati va ma'lumotlar bazasi foydalanuvchisi raqami bo'yicha haqiqiy trada CPU nanosekuntlari to'planganadi. Bir nechta ulanish, rol va tugsan bitta foydalanuvchi raqamidan foydalanadigan bo'lsa, ular birlashtiriladi. Bitta raqamga ega bo'lgan turli tashkilotlar, turli dvigatellar yoki baza mavzusilari aloqasi bo'lib, mustaqil hisoblanadi. Foydalanuvchi raqamiga bog'lanmagan so'rovlar alohida ko'rsatiladi. Tizim so'rovlari va maxsus boshqaruv bazasi hisob-kitobga kiritilmaydi.

`TiKvUsageStore::cpu_usage` `UsagePeriod` asosida bitta bazaning to'liq soat oralig'ini o'qiydi — boshlanish nuqtasi kiritilgan, tugash nuqtasi kiritilmagan. Bitta kalit orqali to'plam ko'rib chiqishda barcha foydalanuvchilarning to'plangan nanosekuntlari o'qiladi; qaytariladigan qiymatda `None` taqsimlanmagan hajmni bildiradi. Baza bo'yicha umumiy yig'indi barcha tafsilotlarning yig'indisidan olinadi, baza uchun qo'shimcha saqlash yoki hisob-kitob amalga oshirilmaydi. Birliklarni faqat chiqarishda o'zgartiriladi — ikkita 500 nanosekundlik ibora jami 1 mikrosekundga teng bo'ladi.

`cpu_usage`, `storage_usage` va `database_usage` — pastki darajadagi tekshiruv interfeyslari, ular chaqiruvchi tomonidan berilgan oralikdan foydalanadi. Hisob-kitob chiqarishda `confirmed_usage` dan foydalanadi, shunda barqaror yuborish holati ham tekshiriladi.

## Baza bo'yicha hisob-kitob

`TiKvUsageStore::database_usage` CPU va sig'im uchun bitta TiKV snapshotidan foydalanadi. CPU faqat belgilangan oralikni o'qiydi. Sig'im egalari va soatlar bo'yicha sahifalar shaklida o'zgarishlar tarixini o'qiydi, boshlang'ich davrdagi sof o'zgarish bilan balansni qayta tiklaydi. Sahifalar orasida faqat joriy eganing hisob holati va jamlangan foydalanuvchi o'qishlari saqlanadi.

Masalan, o'tgan oyda 24 bayt yozilgan bo'lsa va shu oyning birinchi kunida hech qanday amal bajarilmagan bo'lsa, butun kun 24 bayt·kun bandi saqlanadi. Orqa fon o'qishda shu davr qo'shimcha hisoblanadi, tinch baza uchun soatlab yozuv qoldirish talab qilinmaydi. Tarixiy o'zgarishlar boshlang'ich balansni tiklash uchun ham ishlatiladi va o'tkazish yozuvlariga o'tilgunga qadar to'liq saqlanishi shart.

Qaytariladigan qiymat foydalanuvchi raqami bo'yicha `Share` larni ajratib ko'rsatadi. CPU — ijrochi uchun, sig'im — egasi uchun. Taqsimlanmagan qismlar alohida ko'rsatiladi. O'qish hajmi TiKV'ga yozilmaydi; tarixiy o'zgarishlar qancha ko'p bo'lsa, qayta hisoblash uchun o'qishlar shuncha ko'p bo'ladi.

## Yangilash

- `UsageCollector::flush_in` keyingi yuborishgacha bo'lgan vaqtni qaytaradi. Ro'yxatdan o'tgan yozuvchi bo'sh holatda faqat keyingi UTC to'liq soatni kutadi, har bir tashkilot uchun alohida taymer ishga tushirilmaydi. Bitta to'plashchining barcha tashkilotlari bitta muddat vaqtini umumiy ishlatadi.
- PostgreSQL tafsilotlari va yozish jarayoni `<prefix>_pg` da joylashgan, Valkeyniki `<prefix>_valkey` da. Har bir maqsadli kalit fazodagi o'zgarishlar kalit bo'yicha tartibga kiritiladi va bo'laklab yuboriladi. Yuborilgan partiya qayta urinishda bajarilgan bo'laklar o'tkazib yuboriladi. Qayta urinish oralig'i sozlamalar davri va 5 soniyadan kichigi olinadi, yangi so'rovni kutish shart emas.
- Aralash joylashtirishda PostgreSQL va Valkey har biri barcha ishlovchi yadro hajmini mustaqil hisoblaydi. Ikkalari boshqaruv tomonidagi ko'rinishni umumiy ishlatadi, yuborish holatini mustaqil qayd etadi. Boshqaruv tomonidagi ko'rinish faqat kuzatish uchun, qayta hisob-kitobga kiritilmaydi.

Navbat to'lganda, PostgreSQL keyingi o'lchovgacha qayta urinish qiladi. Qayta urinishda ham to'liq bo'lsa, yangi iboralarni rad etadi, kiraktilgan chaqiruvchi bitta vazifada o'zi navbatni bo'shatishni kutmasligi uchun. Valkey a'loqini yoki bazani almashtirganda eski taqsimotni saqlab qoladi, navbatda bo'sh joy chiqguncha kutadi. Kutish vaqti CPU hisobiga qo'shilmaydi. Saqlash ishtirokida bo'lib, yoziladigan CPU tafsilotlari chekka yetib borganda, to'plashchi navbatdan yangi ma'lumot olishni to'xtatadi va asl partiya bo'yicha qayta yuboradi. PostgreSQL to'xtatilganda `finish_input` orqali navbatdagi qolgan ma'lumot olinadi, so'ng so'nggi partiya yuboriladi. Partiya qayta urinishi faqat qayta tiklansa bo'ladigan yozuvlarni qayta qo'yadi; jarayon aniqlik chiqib ketishidan oldin yuborilmagan xotira ma'lumotlarini qayta olib bo'lmaydi.

## Faqat o'zgargan saqlash hajmini yozish

Har bir jarayon mahalliy sig'im o'zgarishlarini mustaqil to'playdi. CPU default bo'yicha har daqiqada to'plam yuboriladi. Saqlash sof o'zgarishi 128 MB ga yetganda, daqiya chegarasida yuboriladi. Qolgan o'zgarishlar keyingi UTC to'liq soatgacha kutiladi. O'zgarish bo'lmagan baza yozuv hosil qilmaydi. Normal chiqish, ochiq yangilash va sig'im bosimi oldinroq yuborish imkonini beradi.

## Ko'p tugsanda takrorlanishni olib tashlash

Faqat bitta partiya qayta urinishida takrorlanish olinadi. Ikkita tugsan har biri 5 millisekund sarflasa, qiymat bir xil bo'lsa ham jami 10 millisekund hisoblanadi. Ikkita tugsan har biri 80 MB qo'shsa, ular lokal tugsanda saqlanib qoladi va to'liq soatda yuboriladi; 128 MB dan oshganini aniqlash uchun tugalararo so'rov qilinmaydi.

Ikkita tugsan har biri 128 MB qo'shsa, jami 256 MB oshishi kerak. TiKV bitta tranzaktiyada yuborish holati va o'zgargan qatorlarni to'plam o'qiydi, birlashtirilgandan so'ng atomar yozadi. Vaqt o'tishda qayta urinish asl partiya raqamini qayta ishlatadi. Yuborilgan bo'laklar o'tkazib yuboriladi, to'qnashuvdagi bo'laklar qayta o'qiladi. Har bir yozuvchi mustaqil tugsan raqamiga ega bo'lishi kerak; bitta biznes o'zgarishi faqat bitta yozuvchiga beriladi.

- Mahalliy hisoblash sesya yuborilgan sof o'zgarishdan foydalanadi va to'plash vaqti bo'yicha soatga taqsimlanadi. PostgreSQL qator ma'lumotlarini vaqtincha hisoblaydi; indeks o'chirilganda to'liq eski qiymat hajmi mavjud emas. Valkey o'zgaruvchisi berilgan yangilash tranzaksiyasida o'qilgan eski uzunlik asosida sof farqni hisoblaydi; bir nechta bir nomli kalitga yozganda faqat oxirgi qiymat hisobga olinadi. Taqsimoti aniq bo'lmagan sig'im alohida ko'rsatiladi. Sesya yuborilishidan oldin kamitilgan o'zgarishlar qayta tiklanmaydi.
- Har bir o'zgarishni olish mumkin bo'lsa, `StorageBatch::record` orqali egani, yuborish vaqtini va o'zgarishdan oldin/keingi bayt sonini kiritiladi. Manba tasdiqlangan daqiya bo'yicha `advance` chaqiriladi, so'ng to'plashchining `flush` i chaqiriladi. Bitta o'zgarish partiyasi uchun bitta manba tanlanadi.
- `TiKvUsageStore::storage_usage` boshlang'ich sig'im va tasdiqlangan to'liq soat oraliklari asosida yakun sig'imini va to'plangan bayt-millisekundni qaytaradi. So'rov tinch davrlarni o'tkazib yuboradi va to'g'ridan-to'g'ri balans va oralik asosida hisoblaydi. 100 MB qo'shilgandan so'ng yarim soatda tozalansa, ikkala o'zgarish ham yuborilgan bo'lsa, 50 MB·soat hisoblanadi.

## To'liq yuborilganini tekshirish

Har bir dvigatelning har bir tugsan bitta yuborish holati qatorini qayta ishlatadi. Xizmat ishga tushirilganda `register_writer` chaqiriladi va bitta jarayon uchun timestamp TiKV'ga ro'yxatdan o'tadi. Ishlovchi yadro ro'yxatdan o'tgach biznes so'rovlarni qabul qiladi. Partiya tartib raqami maqsadli kalit fazosi bo'yicha alohida oshib boradi; qayta ishlatishda boshqa dvigatellarni qayta ishlash tartibiga bog'liq emas. Aylanma chiqarish davomida har bir bir vaqtda ishlayotgan yozuvchi mustaqil tugsan raqamiga ega bo'lishi kerak.

Har bir to'liq soatda `flush_metered` avval navbatdagi ma'lumotlarni qayta ishlaydi, barcha bo'laklar yuborilgandan keyin holatni yangilanadi. Shu tugsanda hajm bo'lmasa ham, faqat bu qator yangilanadi. To'plashchi yetkazilgan oshim asosida tasdiqlaydi. Muddati to'lgan so'ng yuborilgan CPU hali muddati to'lmagan soatga qo'shiladi; sig'im hisoblashi to'plash vaqtiga ko'ra hisobga qo'yiladi. Yuborilmagan yoki kamitilgan o'zgarishlar qayta tiklanmaydi.

`source_progress` tugsan raqami va holatni qaytaradi. Soat tasdiqlangan oralikka kirmaydigan chegaradagi qiymat.

- `Starting` tugsan raqami ro'yxatdan o'tganini, shu dvigatel tugsalari uchun tasdiq vaqtini tekshirilayotganini bildiradi. Shu vaqtda hajm yozilmaydi. Tekshiruv ishtirokida bo'lsa, o'sha tugsan raqamida qayta urinish mumkin; bo'shliq yuzaga kelmaydi.
- `Active` yozishga ruxsat berilganini bildiradi. Tugsan uzilgandan keyin holat oxirgi tasdiq nuqtasida to'xtaydi.
- `Closed` to'xtatish taqdimoti bajarilganini bildiradi. Yozuv tomoni hali mavjud bo'lsa, yopilgan tuguva kutish shart emas. Barchasi yopilganda eng ko'p oxirgi tasdiqlangan soatni o'qish mumkin.
- `Gap` noqonuniy o'tish, to'xtatish vaqtida bo'shatilmagan holat yoki sig'im yozuvlarining yo'qolishini bildiradi. Keyinchalik yig'ishni davom ettirish mumkin, qayta ishga tushirish bo'shliqni avtomatik yo'qotmaydi.
- `Unknown` ro'yxatga olinmagan yozuvlar mavjudligini bildiradi. Ro'yxatga olish yozuvi umuman bo'lmasa yoki manba noma'lum bo'lsa, tasdiqlash rad etiladi.

`confirmed_usage` bir xil TiKV snapshokida ushbu dvijokning barcha tuguvi va yagona ma'lumotlar bazasi iste'molini o'qiydi. Tasdiqlash vaqti faol va hisobot topshirmagan tuguva minimum qiymati bo'lib olinadi. Ro'yxatda turgan tuguna shu vaqtni cheklovaadi, lekin yagona ishtirokchi sifatida iste'mol noliga teng ekanini mustaqil isbotlay olmaydi. Bitta tugunada bo'shliq bo'lsa, bir xil dvijok ostidagi barcha tashkilotlar uchun keyingi davrlarni o'zlashtirish to'satadi. Tashxislashda avval tuguna raqami, vaqt va asl tafsilotlarni solishtirish, taqdimot progressini saqlab qolish va ta'sir ko'rsatgan davrlar uchun hisob-kitobni to'xtatish kerak. Bo'shliqni tuzatish va qayta tasdiqlash hali o'zaro ulanmagan.

Usbu o'zgarish taqdimot progressining ikkilik formatini tuzatdi. Prototip sinovida bo'sh sinov kalitlar maydoni ishlatilgan. Eski formatni o'qish xatolik qaytaradi; progress qatorini olib tashlab eski partiyani qayta yuborish mumkin emas.

Taqdim qilinmagan xotira ma'lumotlari, bir nechta tuguna bitta hodisani takror yig'ishi hamda qayta ishga tushirishdan so'ng partiya raqamini almashtirib qayta yuborish yuqori oqim kalibrlovchi tomonidan tuzatilishi shart. Hisoblangan ma'lumotlar to'g'ridan-to'g'ri hisob-kitobga kiritilmaydi.

## O'qish namunasi

`examples/read_cpu.rs` ishonchli fon o'qishda tasdiqlangan oralikni qanday o'qishni ko'rsatadi. Namuna faqat mavjud kalitlar maydonidan o'qiydi, yangi resurs yaratmaydi. Past oqim foydalanuvchilari faqat tasdiqlangan faqat-o'qish hisob-kitob interfeysi orqali so'rov berishi kerak; TiKV ishonchnomalarini tarqatish qat'iy taqiqlanadi.

```sh
ANYDB_TEST_PD=127.0.0.1:42379 ANYDB_TEST_PREFIX=demo \
ENGINE=pg ORG_ID=42 DB_ID=7 \
BEGIN_HOUR=490000 END_HOUR=490024 CONFIRMED_UNTIL_HOUR=490024 \
cargo run -p anydb_usage --example read_cpu
```

Chiqish avval `source` bilan boshlanadigan tuguva progresslarini ro'yxatga oladi, so'ngra har bir qatorda ketma-ket ma'lumotlar bazasi foydalanuvchis raqami va CPU nanosekundi ko'rsatiladi. Foydalanuvchi raqami nol egasizlikni bildiradi. Soat raqami Unix erasidan boshlab hisoblanadi; namunadagi tasdiqlash vaqti manba tomonidan haqiqiy yuborilgan tugash vaqtiga almashtirilishi kerak.
