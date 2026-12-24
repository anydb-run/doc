# AnyDB tashkilot katalogi

Tashkilotlar turli dvijoklar orqali baham qilinadi. Tizim katalogi ishonchli manbalar va ular ichidagi bog'lash raqamlarini tashkilot raqamlariga moslashtiradi. Turli manbalar bir xil bog'lash raqamidan foydalanishi mumkin. Biznes tizimlari o'z a'zolari, loyihalari va to'lov munosabatlarini saqlab qoladi.

## Tashkilot holati

`TiKvOrgStore::set_org_suspended` faqat tashkilotning asosiy yozuvini yangilaydi. Kirish, ulanishga ruxsat, foydalanuvchini bog'lash va ma'lumotlar bazasini ochish `OrgMeta::check_engine` dan qayta foydalanadi: avval tashkilot mavjudligi, so'ng dvijok ruxsatlari tekshiriladi. Tashkilot tiklanganda alohida taqiq qilingan dvijoklar va kirishlar saqlanib qoladi. Tashkilot yaratishga qayta urinish holatni nolga qaytarmaydi.

Tashkilotni to'xtatishda faqat bitta yozuv kiriladi; takroran sozlashda yozuv qo'shilmaydi. Ish yadrolari to'xtatish voqejasini oldikdan so'ng, tashkilot raqami va birinchi kirish vaqt belgisiga asosan eski ulanishlarni uzadi. Uxlayotgan ulanish uyg'otilganda shu vaqt belgisi qo'llaniladi. To'xtatish va tiklash xuddi shu xabarlar to'plamida bo'lsa ham alohida qayta ishlanadi; kechikkan to'xtatish xabari tiklangandan keyin qayta tasdiqlangan ulanishni uzmasligi kerak. Oddiy so'rovlarga buning uchun tashkilot katalogini qayta tekshirish shart emas.

Boshqaruv buyrug'i javob qaytargan paytga kelib tashkilot holati allaqachon taqdim etilgan bo'ladi. Tugunlararo ulanish uzilishi hali ham xabarnoma yetib borishiga bog'liq. Mustaqil joylashtirilgan strategiya va iste'molni o'qish hisoblarini alohida bekor qilish kerak.

## Ma'lumotlar bazasini yaratish

`TiKvOrgStore::create_db` manba, tashkilot, atama fazosi va chipta raqami bo'yicha dublikatlarni chiqarib tashlaydi. Ko'rsatiladigan nom tashkilot, fazo va dvijok bo'yicha o'ziga xos bo'ladi. Dvijok `DbEngine` orqali resurslarni idempotent o'rnatadi; tizim katalogi oxirigacha maxsus foydalanuvchi va kirishni e'lon qiladi. Ulanish uzilgandan keyin bir xil parametrlar va tekshiruv zanjiri qayta ishladi. Takroran ijro etish parolni nolga qaytarmaydi yoki bekor qilingan ruksatlarni tiklamaydi.

Fizik ma'lumotlar bazasi nomi va standart kirish nomi `db_<baza_raqami>` shaklida ishlatiladi. Valkey ning mantiqiy baza raqami faqat shu bazaning kalitlar doirasiga ta'sir qiladi; mantiqiy bazani almashtirish tashkilot, baza raqami yoki hisobga olinadigan foydalanuvchini o'zgartirmaydi. Oddiy biznes so'rovlari resurslarni ko'rsatiladigan nom bo'yicha tahlil qilmaydi.

## Ikkita kirishni bir xil foydalanuvchiga bog'lash

Boshqaruv dastuvi avval autentifikatsiyadan o'tadi va ikkala kirish ham joriy tashkilotga tegishli ekanini tasdiqlaydi. Quyidagi misolda ochilgan ulanishdan oldin Valkey kirishi mavjud PostgreSQL kirishiga bog'lanadi. To'liq misol `examples/bind_user.rs` da.

```rust
let pg_login = (pg.engine, pg.role_id);
let vk_login = (vk.engine, vk.role_id);
let (owner, _) = store.bind_user(org, pg_login, None, budget).await?;
let (linked, _) = store.bind_user(org, vk_login, Some(pg_login), budget).await?;
assert_eq!(owner, linked);
```

- `None` uzatilganda, bog'lanmagan kirish yangi foydalanuvchi raqamini oladi. Manba kirishi uzatilganda, manba allaqachon bog'langan bo'lishi shart. Ikkala kirish ham kirishga ruxsat etilgan bo'lishi kerak. Takroran bog'lash avvalgi raqamni qaytaradi; boshqa foydalanuvchiga o'zgartirish muvaffaqiyatsiz tugaydi.
- Boshqaruv bazasiga tashkilot raqami va `owner.get()` uzatiladi. Rol raqami faqat dvijok ichida kuchga ega; nom yoki raqamning bir xilligi ular bir xil foydalanuvchiga tegishli ekanini isbotlamaydi. Eski kirish bog'lanmagan bo'lsa, faqat standart guruh qo'llaniladi.
- `TiKvOrgStore::bind_user` foydalanuvchi raqami va ixtiyoriy taqdim etilgan vaqt belgisini qaytaradi. Yozish amallari bo'lganda kirish keshini jarohsiz qilish kerak. PostgreSQL xostining `EngineCtx::bind_user` amali bajarilganda ro'yxatdan o'tkazilgan kirish keshlariga xabar beriladi. Kirib kelgan sessiyalar yangi shaxsni olish uchun qayta tasdiqlanishi kerak.
- Foydalanuvchi raqami kirish yozuvi bilan birga TiKV da saqlanadi. Joriy bosqichda bog'lash uchun Rust interfeisini chaqirish talab etiladi. Strategiya va iste'mol ma'lumotlariga `hivk` yoki `valkey-cli` orqali kirish mumkin.
