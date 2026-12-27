<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="AnyDB ko‘p protokollu taqsimlangan ma’lumotlar bazasini sinab ko‘rish uchun bosing" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB — bu to‘liq Rust tilida yozilgan ko‘p protokollu ma’lumotlar bazasi, u birlashtirilgan kalit-qimmatlik saqlash interfeysi, yagona yadroli umumiy kilitsiz ish vaqti va mahalliy yuqori zichlikdagi saqlash mexanizmi asosida yaratilgan.

U birlashtirilgan saqlash mexanizmi, ko‘p foydalanuvchilik va foydalanishni hisobga olish asosida bir nechta protokolni integratsiya qiladi, bu esa turli mexanizmlar uchun alohida instansiyalarni saqlash ehtiyojini bartaraf etadi. U millionlab befaol ulanishlarning silliq kengaytirilishi va to‘xtatilishini qo‘llab-quvvatlaydi.

Mustaqil asosiy ma’lumotlar bazasi sifatida ishlashdan tashqari, AnyDB mavjud PostgreSQL (PG) yoki Valkey (Redis) asosiy bazasining replikasi sifatida bevosita ulanadi — masofaviy zaxira, faqat o‘qishga mo‘ljallangan tahlil yukini bo‘shatish va inkremental migratsiya uchun. MariaDB va Oracle uchun ekvivalent imkoniyatlar yo‘l xaritasida qolmoqda.

## Protollarni qo'llab-quvvatlash

PostgreSQL va Valkey serverda standart bo‘yicha yoqilgan va Cargo xususiyat bayroqlari orqali talabga ko‘ra qisqartirilishi mumkin. MariaDB va Oracle standart xususiyatlar to‘plamiga kirmaydi va aniq yoqilishi kerak. Har bir protokol o‘z portida tinglaydi va keyspace prefikslari orqali o‘ziga xos ma’lumotlar diapazonini izolyatsiya qiladi, bu esa bitta instansiyaga bir nechta ish maydonlarini xalaqitlarsiz joylashtirish imkonini beradi.

- PostgreSQL (`pg`, standart bo‘yicha yoqilgan, standart port `5432`): PostgreSQL 19 protokoli va `pgoutput` asosidagi ikki tomonlama mantiqiy replikatsiya.
- Valkey (`valkey`, standart bo‘yicha yoqilgan, standart port `6379`): Valkey 9.2 protokoli (standart bo‘yicha RESP2, `HELLO 3` orqali RESP3 ga yangilanadi), Lua 5.1/funksiyalar (standart bo‘yicha RESP2, `setresp(3)` orqali RESP3 yoqiladi) va `PSYNC2`/AOF replikatsiyasi.
- MariaDB (`mariadb`, standart bo‘yicha o‘chirilgan, yo‘l xaritasida, standart port `3306`): MariaDB 13.2 protokoli va ikki tomonlama Binlog replikatsiyasi.
- Oracle (`oracle`, standart bo‘yicha o‘chirilgan, yo‘l xaritasida, standart port `1521`): [IvorySQL](https://github.com/IvorySQL/IvorySQL) asosidagi semantika, TNS protokoli va mantiqiy o‘zgarish oqimlari.

Ochiq manbali ilovalar va boshqaruv vositalarining asosiy ish jarayonlari bilan moslikni qamrab olgan boshdan oxirgacha regressiya testlari; batafsil ma'lumot uchun [compat](https://atomgit.com/anydb/compat)ga qarang.

## Replikatsiya & Tashqi joyda zaxira nusxa olish

Har bir protokolning asl replikatsiya oqimlarini qabul qilish orqali AnyDB mavjud asosiy ma'lumotlar bazalarini yoki ilova kodini o'zgartirmasdan replika sifatida ma'lumotlarni sinxronlashtira oladi:

- Data markazlari o'rtasida falomdan tiklash zaxira nusxasi: Data markazlar bo'ylab yuqori oqimdagi asosiy ma'lumotlar bazalari o'zgarishlariga obuna bo'ling va ularni birlashtirilgan kalit-qimat saqlagichida doimiy saqlang.
- Faqat o'qish va hisobot yuklamasini ko'chirish: Manba asosiy bazaga tushayotgan yuklamani kamaytirish uchun faqat o'qish biznes so'rovlarini, statistika eksportlarini va zaxira nusxalarni olishni boshqaring.
- Ikki tomonlama siklni oldini olish va bosqichma-bosqich o'tkazish: Replikatsiya sikkllarini oldini olish uchun tranzaksiya manba identifikatorlaridan foydalaning; migratsiya paytida ikki tomonlama yozish taqqoslash va o'tkazish sinovlarini qo'llab-quvvatlang.

## Koʻp ijarachilik va boshqaruv

- Tashkilot va ma'lumotlar bazasi izolatsiyasi: `u64` tashkilot identifikatorlari va `u64` ma'lumotlar bazasi identifikatorlarini qo'llab-quvvatlaydi. Faol bo'lmagan tashkilot taxminan 1 KB metama'lumot sarflaydi va maxsus oqimlar yoki arenalar ajratmaydi.
- Ulanishni rejalashtirish va holatni quritish: Yadro bo'yicha bog'lanish va qulfsiz tarmoq hodisa aylanmalari [hio](https://crates.io/crates/hio) orqali amalga oshiriladi. Faol bo'lmagan ulanish holati quritib va to'xtatish orqali xotira bazaviy darajasini maqbul chegaralarda saqlash mumkin.
- To'rt darajali vaqt chegarasi boshqaruvi: Tashkilot, ma'lumotlar bazasi, foydalanuvchi va sessiya darajalaridagi eng kichik nol bo'lmagan qiymat vaqt chegarasining yuqori chegarasi sifatida xizmat qiladi va sekin so'rovlar hamda uzoq davom etadigan tranzaksiyalarga bir xil cheklov qo'yadi.
- Foydalanishni o'lchash va xarajatlarni taqsimlash: O'qish/yozish, hisoblash va saqlashdan foydalanish har bir tashkilot, ma'lumotlar bazasi va foydalanuvchi bo'yicha real vaqtda kuzatiladi, bu ko'p tashkilotli hisob-kitob tizimlarini osonlashtiradi.

## Ultra-katta konteynerlar & Xitoy tilida so'z ajratish

- Yuz millionlab o'lchamdagi konteyner saqlash: Valkey (Redis) dagi Hash, Set, ZSet, List, Stream va Bitmap konteynerlari versiyalangan sub-kalitlarga ajratiladi va kalit-qimat saqlagichida saqlanadi. Katta konteynerlar versiyani almashtirish va asinxron fon tozalash birgalikda o'chiriladi, to'sib turuvchi navbatlarni uyg'otish esa o'zgarish oqimlari va yadrolararo bildirishnomalar orqali amalga oshiriladi.
- Xitoy tilida so'z ajratish va butun matnli qidiruv: SQL butun matnli qidiruvi hamda Valkey Search xitoy tilida so'z ajratish uchun [mcut](https://crates.io/crates/mcut), lemmatizatsiya uchun esa [lexf](https://crates.io/crates/lexf) dan foydalanib teskari indekslar yaratadi.

## Yo'l xaritasi: MariaDB & Oracle

Bu bosqichda foydalanuvchiga yo‘naltirilgan yetkazib berish doirasi PostgreSQL, Valkey va birgalikdagi infratuzilmani o‘z ichiga oladi. MariaDB va Oracle uchun protokollar, dialektlar, tizim ko‘rinishlari, replikatsiya va muvofiqlik to‘plamlari kod bazasi hamda regressiya testlari darvozalarida saqlanib qoladi, biroq standart taqsimotga kiritilmaydi:

- `app/srv` va `app/embed` uchun standart Cargo xususiyatlari faqat `pg`, `valkey`, `builtin_all` va `pg_abi`ni o‘z ichiga oladi; MariaDB yoki Oracle’ni yig‘ish uchun `mariadb` yoki `oracle` xususiyatini aniq faollashtirish talab etiladi.
- Konteyner va mahalliy ishlab chiqish konfiguratsiyalarida `mariadb.enabled` va `oracle.enabled` standart holatda `false` ga sozlangan; maxsus integratsiya profillari ularni qayta faollashtirishi mumkin.
- Tegishli vazifa kartalari `issue/next/` ostida joylashgan bo‘lib, muvofiqlik to‘plamlari, boshqaruv, replikatsiya, ekotizim ilovalari va samara kabi toifalarga guruhlangan. Joriy asosiy yo‘nalishda ularga parallel ishlab chiqish yo‘nalishlari tayinlanmagan.
- `./test.sh` va `./sh/clippy.sh` hali ham `--all-features` dan foydalanadi, shu sababli har ikkala mexanizm uchun mavjud testlar hozirgi qabul mezonlari o‘rniga regressiya testlari darvozalari sifatida saqlanib qoladi.

Ular qayta faollashtirilishi uchun avval PostgreSQL, Valkey va birgalikdagi infratuzilma uchun P0/P1 backlog elementlari bajarilishi, kamida bitta takrorlanadigan haqiqiy ilova qabul yo‘li taqdim etilishi hamda ularning yana birgalikdagi ijrochilar yoki protokol yo‘llari uchun raqobatlashmasligi tasdiqlanishi kerak.

## Modul tuzilishi

- `core/`: Protokoldan mustaqil elementar turlar, arifmetik kodlash, korrelyatsiya serializatsiyasi, to‘liq matn infratuzilmasi va vektorlangan ifodalar baholash.
- `net/`: Protokollar bo‘ylab birgalikdagi tarmoq elementarlari va tinglovchi yig‘ish.
- `kv/`: Birlashtirilgan saqlash interfeysi (`spi`), kompakt formatlar, mahalliy LSM mexanizmi, MVCC tranzaksiyalari, shard yo‘naltirish, RPC va asinxron siqish.
- `engine/`: Katalog metama’lumotlari, AutoID, indekslar, tranzaksiyaviy saqlash, onlayn DDL, bo‘linish, to‘liq matn qidiruvi, tashkilot katalogi, foydalanishni o‘lchash va o‘zgarishlarni qayd etish.
- `sql/`: SQL dialektlari, oraliq ifodalar, rejalarni optimallashtirish, ijrochi, virtual mashina va triggernlar.
- `db/pg/`: PostgreSQL protokoli, tahlil qilish, bog‘lash, tarmoqqa kirish, mexanizm, tizim ko‘rinishlari va mantiqiy replikatsiya.
- `db/valkey/`: Valkey protokoli, saqlash, server, replikatsiya, navbatlar, Lua, JSON va qidiruv.
- `db/mariadb/`, `db/oracle/`: MariaDB va Oracle protokollari hamda amalga oshirishlari yo‘l xaritasida.
- `plugin/`: Ichki kengaytma plaginlari va PG C ABI-muvofiqlashtirilgan adapterlar.
- `app/`: Ichki ishlatiladigan vaqt, xizmat demonlari, boshqaruv interfeyslari va komanda chizig‘i vositalari.
- `dev/`: Test stublari va ishlab chiqish yordamchi runtime'lari.
- `tests/`: Asosiy moslikni baholash va boshdan oxirigacha tekshirish test holatlari.

## Konteynerlar bilan tezkor boshlash

Mustaqil [AnyDB konteyner joylashtirish repozitoriyasini](https://github.com/anydb-run/docker) klonlab, bitta buyruq bilan mahalliy bir tugunli yoki o‘rnatilgan konsolli ishlab chiqish muhitini ishga tushiring:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Minimal bir tugunli xizmat (ma’lumotlar ./data/anydb ga saqlanadi)
./up.js

# Yoki parolsiz pgAdmin 4, phpMyAdmin va DbGate konsollarini o‘z ichiga olgan bir bosishli mahalliy ishlab chiqish muhitini ishga tushiring
./dev.js
```

Xitoy materigidagi tarmoqlar uchun o‘rniga AtomGit manzili `https://atomgit.com/anydb/docker.git` dan foydalanishingiz mumkin; konfiguratsiya variantlari va parametrlar haqida ko‘proq ma’lumot uchun [docker](https://atomgit.com/anydb/docker) sahifasiga qarang.

## Yig'ish va ishga tushirish

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Testlarni ishga tushirish

Repozitoriy ildizida `./test.sh` ni ishga tushirib, barcha funksiyalarni yoqing, muntazam testlarni bajaring va muvaffaqiyatsizliklarni umumlashtiring. Ishlab chiqishda `-p` bilan paketlarni, `--test` bilan test guruhlarini tanlang, aloqador bo‘lmagan testlarni kompilyatsiya qilishdan saqlaning. Oxiriga test holati nomining bir qismini qo‘shishingiz mumkin.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Valkey’ning ruxsat, buyruq, tarmoq, pipeline va saqlash test holatlari mos ravishda `access`, `command`, `network`, `pipeline` va `storage` ostida joylashgan. Yangi test holatlarini tegishli katalogga joylang va modulni `main.rs` da ro‘yxatdan o‘tkazing. Mustaqil global allokatorni talab qiladigan testlar alohida kompilyatsiya qilinishi kerak.

Boshqaruv interfeysining o‘z ish maydoni bor; mahalliy ruxsatlar va foydalanishning o‘qish/yozishini tekshirish uchun `./app/admin/test.sh` ni ishga tushiring. `--all` qo‘shilishi haqiqiy ma’lumotlar bazasini yaratish, hisoblash guruhlari va o‘lchash ish jarayonlarini ham tekshiradi, lekin avval `anydbd` ni yig‘ishingiz kerak.

### Konfiguratsiya

Konfiguratsiya fayllari [NestedText](https://nestedtext.org/) formatidan foydalanadi va ular [serde_nt](https://crates.io/crates/serde_nt) orqali tahlil qilinadi:

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
```

- `keyspace_prefix`: Barcha motorlar bo‘ylab umumiy keyspace prefiksi.
- `node_id`: Global miqyosda yagona tugun identifikatori.
- `auto_create_keyspace`: Keyspace mavjud bo‘lmasa, uni avtomatik yaratish kerakmi.
- `worker_core_cnt`: Ishchi yadrolar soni. Tizim CDC va GC uchun qo‘shimcha infratuzilma yadrosini avtomatik ajratadi.
- `admin_listen`: Boshqaruv interfeysi va monitoring metrikalari uchun tinglash manzili.
- `default_org_timeout`: Yangi yaratilgan tashkilotlar uchun standart vaqt cheklovi shabloni, millisekundlarda (`0` cheksiz degani).
- `tls_mode`: Transport xavfsizligi rejimi; `disabled`, `allow` va `require` rejimlarini qo‘llab-quvvatlaydi, so‘nggi ikkalasi esa `tls_cert` va `tls_key`ning ikkalasini ham sozlashni talab qiladi.
- `pg`, `mariadb`, `oracle`, `valkey`: Har bir mexanizm uchun mustaqil sozlash bo‘limlari; `enabled` tinglovchining yoqilganligini boshqaradi, `plain_listen` esa oddiy matnli tinglash manzilini sozlaydi.
- `valkey.inline_value_max_byte`: Qiymatlarni ichki joylashtirish uchun maksimal hajm; bu chegaradan oshgan qiymatlar bo‘laklangan yo‘lga o‘tkaziladi.

## Oldindan kompilyatsiya qilingan chiqarishlar va platformalararo yig‘ishlar

`pg-v*` tegi yuborilgan har safar, ish jarayoni Linux konteynerida Linux, macOS va Windows (MSVC) bo‘ylab oltita maqsad uchun chiqarish paketlarini bir vaqtning o‘zida yig‘adi (`anydb.pg-<os>-<arch>.tar.zst` va `SHA256SUMS.txt`) va ularni GitHub Releases’ga joylaydi.

Mahalliy dry-run yig‘ish, tekshirish va bir bosishli chiqarish jarayoni:

```bash
# Docker yordamida barcha maqsadlarni mahalliy ravishda platformalararo kompilyatsiya qilish va tekshirish (standart bo‘yicha ci/env/local.env mirror manbasidan foydalanadi)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Bir bosishli chiqarishni oldindan ko‘rish yoki bajarish (VERSION’ni yangilang, commit qiling, teg qo‘ying va SSH orqali GitHub’ga push qiling)
./dist.js --dry-run
./dist.js
```

Qatlamli muhit o‘zgaruvchilari (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), rejalashtirilgan tasvir yangilanishlari va ish jarayoni skriptlari hujjatlari uchun [Platformalararo chiqarish va uzluksiz integratsiya](https://atomgit.com/anydb/anydb/blob/main/ci/README.md) ga qarang.

Unumdorlik stress sinovi va taqqoslash natijalari uchun [bench](https://atomgit.com/anydb/bench) ga qarang.
