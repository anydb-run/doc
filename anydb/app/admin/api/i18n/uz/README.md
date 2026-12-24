# AnyDB tashkilot boshqaruv interfeysi

Boshqaruv va hisob-kitob maʼlumotlar bazalariga [hivk](https://docs.rs/hivk/) orqali ulanish. Platforma hisoblash guruhlarni sozlaydi; tashkilot administratorlari maʼlumotlar bazasi foydalanuvchilarini guruhlarga taqsimlaydi, moliyaviy dasturlar esa faqat oʻz tashkilotining foydalanish koʻrsatkichlarini oʻqiydi.

Ulanish sozlamalari uchun `hivk::Conf` ni toʻgʻridan-toʻgʻri ishlatish. `io_uring` Linuxda standart holatda yoqilgan. Ilova orqali backend tanlash uchun shu kutubxonaning standart funksiyasini oʻchirib, ilovada kerakli [hio](https://docs.rs/hio/) backendini yoqish lozim.

Bu yerda tashkilot raqami joriy AnyDB manbai dan olinadi. Dastur yetkazib beruvchining pastdagi saytlari mahalliy tashkilot raqamlarini mustaqil qilib tayinlashi mumkin; backend ikkalasini ham aktivatsiya tustaniga mutosil tekshirishi shart. Sayt foydalanuvchilari bir nechta tashkilotga aʼzo boʻlishi mumkin; loyihalar tashkilotga, maʼlumotlar bazalari esa loyihalarga tegishli. Loyiha aʼzolari ixtiyorli loyihalarni base0 orqali soʻrov qiladi va tashkilot darajasidagi eʼtidodnomalarga ega emas.

## Bu tashkilotdagi har bir maʼlumotlar bazasining foydalanish holatini koʻrish

UTC taqvim oyiga koʻra oʻqiladi. Quyidagi misolda faqat oʻqish uchun parol muhit oʻzgaruvchisi orqali beriladi va 2026-yil dekabr oyi uchun 42-tashkilotda qayd qilingan maʼlumotlar bazalari roʻyxati keltiriladi.

```rust
use std::{
  env,
  io::{Write, stdout},
};

use anydb_admin::{
  error::{Error, Result},
  usage::{Reader, Scope},
};
use hivk::Conf;

#[hio::main]
async fn main() -> Result<()> {
  let password = env::var("ANYDB_READER_PASSWORD").map_err(|_| Error::Credential)?;
  let mut conf = Conf::new();
  conf.addr("127.0.0.1", 6379);
  let org = Reader::connect(conf, 42, password.as_bytes()).await?;

  let scope = Scope {
    month: 202612,
    user: None,
  };
  let mut cursor = 0;
  loop {
    let (next, page) = org.usage_page(scope, cursor).await?;
    for (db, usage) in page {
      writeln!(stdout(), "{db} {usage:?}")?;
    }
    if next == 0 {
      break;
    }
    cursor = next;
  }
  Ok(())
}
```

- `usage_page` kursor 0 dan boshlanadi va keyingi kursor bilan joriy maʼlumotlar sahifasini qaytaradi. Maydonlar dvigatel va maʼlumotlar bazasi ID si, masalan, `pg:1` va `valkey:1`. Iteratsiya davomida maydonlar takrorlanishi mumkin; maydon boʻyicha dublikatlarni chiqarish lozim, toʻlovlarni hisob-kitob qilishda sahifalang natijalarni toʻgʻridan-toʻgʻri qoʻshish mumkin emas.
- Dvigatel va maʼlumotlar bazasi raqamini belgilash uchun `let query = scope.query("pg", 1);` dan foydalaning. Yakka maʼlumotlar bazasini soʻrov qilish uchun `org.usage(query).await?` ni qoʻying. 7-foydalanuvchining elon qilingan batafsil maʼlumotlarini koʻrish uchun `Scope.user` ni `Some(7)` qilib sozlang. Agar maʼlumotlar bazasi qayd qilinmagan boʻlsa, `None` qaytariladi; qayd qilingan boʻlsa, lekin sinxronlashtirish kutilmoqda boʻlsa, qaytariladigan `Database.usage` qiymati `None` boʻladi.
- `org.usage_li([query, scope.query("valkey", 1)]).await?` partiyali nuqta so'rovi bajaradi; so'rovlarni beruvchi iteratordan ham foydalanish mumkin. Reader so'rovlarni `BATCH` guruhlarida yuboradi. Natijalar kiritish tartibida qaytariladi, takrorlanuvchilar va ro'yxatga olinmagan ma'lumotlar bazalari uchun bo'sh o'rinlar saqlanadi.
- `as_of_ms` – ma'lumot kesish vaqti, `cpu_ns` – joriy oy uchun to'plam hisoblash nanosoniyalari, `storage_byte` – joriy mantiqiy baytlar, `storage_byte_sec` – joriy oy uchun to'plam bayt-soniyalar. Saqlash vaqt bo'yicha real foydalanish asosida to'planadi; joriy sig'im faqat ko'rsatish uchun. CPU faqat ijro vaqtini qabul qiladi; tarmoq kutishni o'z ichiga olgan uchdan uchgacha kechikishni CPU deb tushunmang.

## Platform Snapshotsni Chiqaradi

Backend `usage::Publisher`ga hisoblash bazada `usage:*` kalitlariga cheklangan maxsus hisob orqali ulanadi. Kerakli buyruqlar: `HGET`, `HSET`, `HSETNX`, `EVAL` va `EVALSHA`. Hisob sozlamalariga ruxsat boshqaruv dasturi uchun alohida beriladi.

`publisher.publish(42, scope.query("pg", 1), &row).await?` bitta ma'lumotlar bazasi uchun to'plam qiymatni qabul qiladi. `Database { name, usage: None }` faqat yo'q ma'lumotlar bazasini ro'yxatga oladi va mavjud foydalanishni o'zgartirmaydi. Keyin o'lchangan qiymatni chiqarish uchun `Some(Usage { ... })` ni o'tkazing.

Bir xil maydon uchun faqat yangi as-of vaqt belgisi qabul qilinadi; eskirgan snapshotlar va bir xil kontentda qayta urinishlar `false` qaytaradi, bir xil vaqt belgisida kontent to'qnashuvi xato beradi. To'plam CPU yoki bayt-soniyalar kamaysa yoki mavjud snapshotni dekodlash bo'lmasa, chiqarish rad etiladi. Joriy sig'im o'chirish orqali kamayishi mumkin. Umumiy ko'rinish va foydalanuvchi tafsilotlari ikki so'rov nuqtasidir va ular uchun ikki marta to'lova olinmaydi.

Backend Rustda butun sonlarni tekshiradi va katta butun sonlarda aniqlik yo'qotishini oldini olish uchun xom kontentni atomar solishtirib almashtirishda Lua'dan foydalanadi. Bu jarayon faqat backendda ishlaydi. Mijoz munosabatlar va narxlar [base0](https://atomgit.com/net3/base0) dagi sayt xizmati tomonidan boshqariladi; biznes so'rovlari hisoblash bazasiga murojaat qilmaydi.

## Xizmatlar Guruh Vaqt Cheklovlarini O'qiydi

Platforma `Admin::set_policy_password` orqali maxsus faqat-o'qish hisobini sozlaydi. Xizmatlar lokal soket orqali ulanish uchun `PolicyReader::local` dan foydalanadi; boshqa dasturlar ulanish sozlamalarini `PolicyReader::connect` ga o'tkaza oladi.

`cpu_ms(Some((42, 7)))` 42-tashkilotning vakolatlari va 7-foydalanuvchining tanlovlari kesishmasini hisoblash uchun bitta faqat o‘qishga mo‘ljallangan skriptdan foydalanadi va ular orasidagi eng katta yagona CPU millisekund qiymatini qaytaradi. Kesishma bo‘sh bo‘lsa yoki `cpu_ms(None)` chaqirilsa, bepul tarifdan foydalaniladi. Konfiguratsiya yetishmasligi, noto‘g‘ri vaqt chegaralari va ulanish xatoliklari xatoliklarga olib keladi. Bu hisob guruhlarni o‘zgartira olmaydi va foydalanish ma’lumotlarini o‘qiy olmaydi.

## Ma’muriy guruhlar

- Ma’muriy ma’lumotlar bazasiga ulanish uchun `Admin::connect` dan foydalaning. `init` dastlabki guruhlarni to‘ldiradi; `set_group` har bir so‘rov uchun millisekund byudjetini o‘zgartiradi. `grant_group` va `revoke_group` tashkilotga tayinlanishi mumkin bo‘lgan guruhlarni yoqadi yoki to‘xtatadi.
- `set_org_password` ma’muriy ma’lumotlar bazasidagi guruh hisobini sozlaydi; `set_reader_password` hisob-kitob ma’lumotlar bazasidagi faqat o‘qish rejimidagi hisobni sozlaydi. Har bir ulanishga mos ravishda `hivk::Conf` va bo‘sh bo‘lmagan parolni uzating. Masofaviy ulanishlar `Conf::tls` ni sozlashi kerak. Kirishni nazorat qilish fayllaridan foydalanadigan joylashtirishlar har qanday hisob o‘zgarishidan keyin imtiyozlarni saqlab qolishi shart.
- `Org::connect` ma’muriy ma’lumotlar bazasiga ulanadi. `group_li` tayinlanishi mumkin bo‘lgan guruhlar ro‘yxatini beradi; `add_user_group` va `remove_user_group` tanlovni o‘zgartiradi. `user_group_li` tanlov va berilgan ruxsatlar kesishmasini qaytaradi. `user_cpu_ms` faol guruhlar bo‘ylab maksimal qiymatni oladi, hech biri faol bo‘lmasa bepul guruhga qaytadi. Faqat tizimga kirish yoki siyosatni yangilash paytida so‘rang.
- Chaqiruvchilar avval tashkilot, foydalanuvchi va ma’lumotlar bazasi identifikatorlarini tekshirishi shart. Ma’muriy hisoblar oddiy tizimga kiruvchi foydalanuvchilarga hech qachon ochilmasligi kerak, quyi bo‘g‘indagi mijozlar esa sotuvchining butun tashkilot bo‘ylab faqat o‘qish uchun mo‘ljallangan paroliga ega bo‘lmasligi kerak.
